# Estrategia de despliegue

Documentos detallados:
- [Manual_de_Despliegue.pdf](Manual_de_Despliegue.pdf) (18-nov-2026).
- Guía paso a paso del repositorio: [docs/INSTALACION_PRODUCCION.md](../../docs/INSTALACION_PRODUCCION.md).

## 1. Entornos
| Entorno | Dónde | Archivo | Datos | Propósito |
|---|---|---|---|---|
| Desarrollo | Equipo de cada integrante | `docker-compose.yml` + `.env` | Demo (`make seed`) | Programar con recarga en caliente; puertos 4000, 8000, 5432, 6333 abiertos en local |
| Producción | DigitalOcean, droplet 2 GB, San Francisco (SFO2), IP 157.230.135.66 | `docker-compose.prod.yml` + `.env.prod` | Reales (hoy: demo `clinica-sonrisa` con contraseñas nuevas) | Clientes; solo 80/443 públicos |

No hay entorno de staging: con un solo servidor, las pruebas previas se hacen levantando `docker-compose.prod.yml` con `DOMAIN=localhost` en el equipo de desarrollo.

## 2. Arquitectura del despliegue
- **Caddy**: HTTPS automático con Let's Encrypt, redirección 80→443, cabeceras de seguridad.
- **web**: compilación de producción de Next.js (`node server.js`, usuario sin privilegios).
- **api**: FastAPI sin `--reload`, con revisión de arranque (`APP_ENV=production`).
- **migrate**: contenedor de un solo uso que aplica las migraciones Prisma antes de arrancar la web.
- **postgres** y **qdrant**: solo en la red interna de Docker.
- Reinicio automático de todos los servicios (`restart: unless-stopped`).

## 3. Primer despliegue (servidor nuevo)
Resumen de la guía; tiempo medido el 18-nov-2026: ~45 minutos.
1. Crear el droplet (Ubuntu 24.04, ≥ 2 GB) con llave SSH.
2. Apuntar el dominio (registro A) o usar `IP.sslip.io`.
3. Firewall `ufw` con 22, 80 y 443; 2 GB de swap; instalar Docker.
4. `git clone` en `/opt/lexi`.
5. Crear `.env.prod` desde `.env.prod.example` con secretos generados en el servidor (`chmod 600`).
6. `docker compose -f docker-compose.prod.yml --env-file .env.prod up -d --build`.
7. Crear la primera organización: `python -m app.tools.create_tenant`.
8. Programar respaldos en cron y correr `restore-test.sh`.

## 4. Actualizaciones (despliegue continuo manual)
```bash
cd /opt/lexi
scripts/backup.sh                       # siempre antes de actualizar
git pull
docker compose -f docker-compose.prod.yml --env-file .env.prod up -d --build
```
- Las migraciones se aplican solas al arrancar.
- Si solo cambió la web: `up -d --build web` (sin tocar API ni base). Así se publicó la landing el 19-nov con ~1 minuto sin servicio de la web.
- Verificación posterior: `/` y `/login` responden 200, el panel carga y el asistente responde.

## 5. Reversión
1. `git log --oneline` y `git checkout <commit anterior>`.
2. Reconstruir con el mismo comando de actualización.
3. Si la versión fallida alteró datos: `scripts/restore.sh <respaldo previo>`.

## 6. Configuración de producción
| Variable | Valor / regla |
|---|---|
| `DOMAIN`, `ACME_EMAIL` | Obligatorias; sin ellas Docker no arranca |
| `POSTGRES_PASSWORD`, `JWT_SECRET` | Generadas con `openssl rand`; ≥ 32 caracteres para JWT |
| `OPENAI_API_KEY` | Solo en `.env.prod`; se cambia con `lexi-set-openai-key` |
| `RAG_COSINE_CUTOFF` | 0.55 (calibrado) |
| `AI_USER_HOURLY_LIMIT` / `AI_TENANT_DAILY_LIMIT` | 30 / 200 |

## 7. Lecciones del despliegue real
- Un error de enum (`role`) y dos tablas sin migración solo aparecieron al instalar en una base nueva: **probar la instalación desde cero antes de cada entrega**.
- La redirección de las server actions de Next.js falla si el puerto interno y el externo difieren: en desarrollo se usa 4000 en ambos lados.
- Redes con inspección TLS (por ejemplo Fortinet) muestran el certificado como no confiable; no es falla del servidor.

# Estrategia de mantenimiento

## 1. Tipos de mantenimiento
| Tipo | Qué incluye | Frecuencia | Responsable sugerido |
|---|---|---|---|
| Correctivo | Atender incidentes P1–P4 según el SLA | Según demanda | Backend (Yubel) / web (Yosvanni) |
| Preventivo | Revisar respaldos, espacio en disco, logs de errores, certificados | Semanal | Operación (Luis) |
| Adaptativo | Actualizar dependencias, imágenes de Docker, precios y modelos de IA, normativa del catálogo | Mensual / cuando cambie la norma | Equipo |
| Perfectivo | Mejoras pedidas por clientes, deuda técnica | Por versión | PM prioriza |

## 2. Rutina semanal (≈ 30 min)
1. Revisar `/var/log/lexi-backup.log`: 7 respaldos y "RESTAURACIÓN PROBADA" del domingo.
2. `docker compose -f docker-compose.prod.yml --env-file .env.prod ps`: todos `Up`, API y PostgreSQL `healthy`.
3. Revisar errores de la API y la web de la semana (`logs --since 168h | grep -i error`).
4. Espacio en disco (< 80%) y RAM (< 90%) en las métricas de DigitalOcean.
5. Uso y gasto de IA en el panel de OpenAI.

## 3. Rutina mensual
- Revisar actualizaciones de Next.js, FastAPI, Caddy, PostgreSQL y Qdrant; aplicar parches en la ventana de mantenimiento (domingo 02:00–04:00).
- Correr la suite de pruebas antes de cada versión: `cd services/api && python -m pytest -q`.
- Revisar precios de OpenAI y el umbral del asistente con un conjunto de preguntas de control.
- Enviar el reporte mensual del SLA al cliente.

## 4. Gestión de cambios
1. Cada cambio en una rama con Pull Request revisado por otro integrante (acuerdo del charter).
2. Pruebas automatizadas en verde antes de integrar.
3. Respaldo antes de desplegar (`scripts/backup.sh`).
4. Despliegue en la ventana de mantenimiento (procedimiento en [Deployment_Strategy.md](Deployment_Strategy.md)).
5. Verificación posterior: login, panel, una evidencia y una pregunta al asistente.
6. Si falla: volver al commit anterior y reconstruir; si se dañaron datos, restaurar el respaldo previo.

## 5. Mantenimiento del contenido normativo
- El catálogo (`services/api/app/data/obligations.json`) tiene 41 obligaciones y 7 temas pendientes de verificar.
- Cada obligación nueva necesita fuente oficial (DOF o sitio .gob.mx), artículo y revisión de un profesional.
- Cuando cambie una norma, actualizar el catálogo y avisar a los clientes del giro afectado.

## 6. Rotación de secretos
| Secreto | Cuándo rotar | Cómo |
|---|---|---|
| Clave de OpenAI | Cada 90 días o si se expone (pendiente: se expuso el 26-nov) | `ssh -t … lexi-set-openai-key` (pide la clave sin mostrarla, reinicia la API y la valida) |
| JWT_SECRET | Cada 6 meses o si se expone (cierra todas las sesiones) | Editar `.env.prod` y recrear `api` y `web` |
| Contraseña de PostgreSQL | Si se expone | Cambiar en la base y en `.env.prod` |
| Llave SSH del servidor | Si cambia el equipo de operación | Agregar la nueva en `~/.ssh/authorized_keys`, quitar la anterior |

## 7. Deuda técnica conocida
Ver [Handover_Document.md](../05_Project_Closure/Handover_Document.md), sección 6.

# Documento de transferencia (Handover)

Para el equipo que continúe el desarrollo, la implementación o la operación de Lexi Compliance. Fecha: 1-dic-2026.

## 1. Estado actual
- **Producción**: https://157-230-135-66.sslip.io — en operación desde el 18-nov-2026 con datos de demostración (`clinica-sonrisa`).
- **Código**: https://github.com/Luiss11/lexi-compliance-platform, rama `main`, commit `edd36a0`.
- **Estado general**: funcional y estable; listo para un piloto con condiciones (sección 8).

## 2. Accesos que se transfieren
| Recurso | Dónde | Quién lo tiene hoy | Cómo transferir |
|---|---|---|---|
| Repositorio | GitHub `Luiss11/lexi-compliance-platform` | Luis (propietario) | Agregar colaboradores o transferir el repositorio |
| Servidor | DigitalOcean, droplet `ubuntu-s-1vcpu-2gb-sfo2`, IP 157.230.135.66, región SFO2 | Cuenta de DigitalOcean de Luis; llave SSH `lexi_deploy` | Agregar la llave pública del nuevo equipo a `/root/.ssh/authorized_keys`; invitar al equipo en DigitalOcean |
| Secretos de producción | `/opt/lexi/.env.prod` en el servidor (`chmod 600`) | Solo en el servidor | Copiar por SSH; **nunca** por chat ni correo |
| Contraseñas de los usuarios demo | `backups/credenciales-servidor.txt` en el equipo de Luis (excluido de Git) | Luis | Entregar en persona o con gestor de contraseñas |
| Clave de OpenAI | Cuenta de OpenAI del equipo | Luis | Crear una clave nueva para el nuevo equipo y cargarla con `lexi-set-openai-key` |
| Documentos | Esta carpeta `Software_Project/` + Drive del equipo | Todos | Ya consolidados aquí |

## 3. Actividades completadas
Ver [Final_Status_Report.md](Final_Status_Report.md), sección 4. Resumen: los 10 hitos del plan, los 6 objetivos del producto, 48 de 55 requisitos verificados, 7 de 12 hallazgos de auditoría cerrados, producción con respaldos.

## 4. Pendientes priorizados
| # | Pendiente | Tipo | Prioridad | Esfuerzo | Referencia |
|---|---|---|---|---|---|
| 1 | Rotar la clave de OpenAI (expuesta el 26-nov) | Operación | **Inmediata** | 10 min | Maintenance_Strategy §6 |
| 2 | Copia de respaldos fuera del servidor (`BACKUP_REMOTE` con rclone) y snapshots del proveedor | Operación | Alta | 1 h | Backup_and_Recovery_Strategy §7 |
| 3 | Monitoreo externo (UptimeRobot a `/login`) | Operación | Alta | 30 min | SLA §11 |
| 4 | Opción por empresa para desactivar la IA + aviso de privacidad (FR-033) | Requisito | Alta | 16 h | Updated_SRS |
| 5 | Piloto con 3 PYMEs: alta, capacitación, entrevistas | Negocio | Alta | 16 h | Feasibility_Study §6 |
| 6 | Revisión legal del catálogo y 7 temas pendientes | Contenido | Alta | 16 h + abogado | `services/api/app/data/obligations.json` |
| 7 | Pruebas de integración con PostgreSQL (H-06) | Calidad | Media | 24 h | Risk_Register |
| 8 | Recuperación de contraseña por correo | Requisito | Media | 16 h | Acta v1, limitaciones |
| 9 | OCR y extracción de tablas en PDFs (TR-01, TR-06) | Requisito | Media | 24 h | AI_Integration_Design §5 |
| 10 | Métricas de la auditoría LLM y conjunto de 20 preguntas | Calidad | Media | 4 h | SRS_Audit §1 |
| 11 | Restricción única (taskId, sha256) en evidencias (H-07) | Calidad | Baja | 2 h | Risk_Register |
| 12 | Negar por defecto rutas web no listadas (H-11) | Seguridad | Baja | 2 h | Risk_Register |

## 5. Decisiones técnicas vigentes
ADR-0001 (monorepo), ADR-0002 (Prisma dueño del esquema) y AD-03 a AD-10 en [Architecture_Document.md](../03_Architecture_Design/Architecture_Document.md#2-decisiones-técnicas). Decisiones abiertas:
- ¿Mantener OpenAI o permitir Ollama local para clientes que no acepten IA externa?
- ¿Cuándo pasar a alta disponibilidad? Recomendación: al superar 11 clientes que paguen.
- ¿Dominio propio? Recomendado antes del primer cliente que pague.

## 6. Deuda técnica y limitaciones conocidas
| Deuda | Dónde | Efecto | Sugerencia |
|---|---|---|---|
| El valor por defecto del umbral en el código sigue en 0.75 | `services/api/app/core/config.py` | Una instalación sin `.env.prod` actualizado se abstiene de más | Cambiar el valor por defecto a 0.55 y actualizar `test_guard.py` |
| La herramienta de calibración usa preguntas del SDD, no normativa | `services/api/app/tools/calibrate.py` | No sirve para recalibrar con normas | Reescribir con preguntas sobre las NOM cargadas |
| Lint del CI: `ruff` marca B008 en los routers de FastAPI (patrón `Depends`) y algunas líneas largas | `.github/workflows`, `services/api/app` | El job de CI de la API puede fallar | Ignorar B008 en `pyproject.toml` (es el patrón oficial de FastAPI) y corregir E501 |
| 4 pruebas dependen de que no haya `JWT_SECRET` ni `OPENAI_API_KEY` en el entorno | `test_config_security.py`, `test_audit_review.py` | Fallan si se corren dentro del contenedor con `.env` | Aislar con `monkeypatch.delenv` |
| Límites de uso en memoria | `services/api/app/core/limits.py` | Se reinician con la API; no sirven con varias réplicas | Redis al escalar |
| Next.js 14.2.14 desactualizado | `apps/web/package.json` | Parches de seguridad pendientes | Actualizar a la última 14.x y probar las server actions |
| Mensajes "failed to forward action response" en la web | Logs de `web` | Pestañas abiertas de una versión anterior; sin impacto funcional | Documentado |
| Script `reset_password.py` suelto en la raíz, sin versionar | Equipo de Luis | Útil para soporte, pero fuera del repositorio | Moverlo a `services/api/app/tools/` con pruebas |
| Correo de contacto fijo en la landing | `apps/web/src/app/page.tsx` | Hay que editar el código para cambiarlo | Variable de entorno |
| Parser de PDF no extrae tablas | `services/api/app/rag/parser.py` | Preguntas cuya respuesta está en tablas se abstienen | Extracción de tablas con PyMuPDF |

## 7. Riesgos y problemas abiertos
PR-01 (sin validación de mercado), PR-04 (trabajo concentrado en una cuenta), TR-06 (formatos de cláusulas), AI-04 (datos a un tercero), H-06, H-07, H-11, OP-01 (respaldos en el mismo servidor), OP-02 (clave expuesta), OP-04 (sin monitoreo externo). Detalle en [Risk_Register.md](../01_Project_Management/Risk_Register.md).

## 8. Recomendaciones para el desarrollo futuro
1. **Semana 1**: pendientes 1–3 (operación segura) — 2 horas.
2. **Mes 1**: FR-033 y aviso de privacidad, revisión legal del catálogo, dominio propio.
3. **Meses 2–4**: piloto gratuito con 3 PYMEs (una clínica dental, un consultorio y un comercio); medir uso, valor percibido y disposición a pagar con la guía de entrevista del Planning Package.
4. **Después del piloto**: decidir precio y plan para despachos (varias organizaciones), alta disponibilidad y OCR según la demanda.
5. Trabajo en equipo: ramas + Pull Request con revisión, CI en verde y actualización de la RTM en cada cambio de requisito.

## 9. Consideraciones de operación
- Rutinas semanal y mensual: [Maintenance_Strategy.md](../04_Service_Management/Maintenance_Strategy.md).
- Actualizar y revertir: [Deployment_Strategy.md](../04_Service_Management/Deployment_Strategy.md).
- Recuperación ante desastres: [Backup_and_Recovery_Strategy.md](../04_Service_Management/Backup_and_Recovery_Strategy.md).
- Compromisos con el cliente: [SLA.md](../04_Service_Management/SLA.md).
- **Costo**: el servidor cobra ~0.018 USD por hora mientras exista. Si el proyecto no continúa, sacar un respaldo y **destruir** el droplet en DigitalOcean (apagarlo no detiene el cobro).

## 10. Constancia de entrega
| Entrega | Recibe | Firma | Fecha |
|---|---|---|---|
| Luis Angel Simental Gutiérrez (PM) | | | |

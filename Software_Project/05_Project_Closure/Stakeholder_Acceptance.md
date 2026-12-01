# Acta de aceptación de stakeholders — versión 2 (cierre)

La versión 1 del 11-nov-2026 ([Acta_de_Aceptacion_v1_2026-11-11.pdf](Acta_de_Aceptacion_v1_2026-11-11.pdf)) dejó 12 de 13 criterios en "Pendiente". Esta versión registra los resultados verificados por el equipo al 1-dic-2026 para que el comité los confirme.

## 1. Datos generales
| Concepto | Dato |
|---|---|
| Proyecto | Lexi Compliance Platform |
| Materia | Gestión de Proyectos de Software, grupo 9B — Universidad Politécnica de Durango |
| Comité de stakeholders | José Luis Bautista (profesor) |
| Versión entregada | Commit `edd36a0` de https://github.com/Luiss11/lexi-compliance-platform |
| Dirección del sistema | https://157-230-135-66.sslip.io |
| Fecha de entrega | 1 de diciembre de 2026 |

## 2. Criterios de aceptación y resultados
| # | Criterio | Cómo se comprobó | Resultado del equipo | Confirmación del comité |
|---|---|---|---|---|
| 1 | Las pruebas automatizadas de la API pasan | `python -m pytest -q` en `services/api` (sin variables de entorno de producción) | Cumple: 239 de 239 casos (218 funciones) pasan, corrida del 1-dic-2026 | ☐ |
| 2 | Cada rol entra y ve solo lo que le corresponde | Login con Admin, Compliance y Operator; rutas restringidas redirigen | Cumple | ☐ |
| 3 | Se cargan obligaciones del catálogo como tareas, sin duplicar | Pantalla Obligaciones; `test_obligations_load.py` | Cumple | ☐ |
| 4 | Una tarea recorre los 4 estados con las reglas por rol | Tablero + `test_tasks.py` | Cumple | ☐ |
| 5 | Una evidencia se sube, se sella con SHA-256 y se verifica | Evidencia en producción y verificación por API: `ok: true, tampered: false` | Cumple | ☐ |
| 6 | El asistente responde con cita y declara cuando no tiene soporte | 4 NOM cargadas; 3/4 preguntas con cita correcta, 2/2 abstenciones correctas | Cumple con observaciones (tablas en PDF) | ☐ |
| 7 | La búsqueda de vacíos propone tareas con cita literal | `test_gaps.py` (23 pruebas) | Cumple | ☐ |
| 8 | El panel y el expediente muestran el estado real; el sello se verifica | `test_reports.py` (sello y alteración del JSON); el comité puede correr `python -m app.tools.verify_dossier` sobre un expediente descargado | Cumple (por pruebas automatizadas) | ☐ |
| 9 | El administrador gestiona usuarios y las acciones quedan en la bitácora | Pantalla Usuarios y Auditoría | Cumple | ☐ |
| 10 | El bloqueo por intentos fallidos funciona | `test_limits.py` (5 intentos, 15 min) | Cumple | ☐ |
| 11 | El sitio abre por HTTPS y los puertos internos están cerrados | Certificado Let's Encrypt válido; 5432, 6333, 8000, 3000 cerrados desde fuera | Cumple | ☐ |
| 12 | El respaldo se restaura correctamente | `restore-test.sh --latest` → "RESTAURACIÓN PROBADA" (2/2 pruebas semanales) | Cumple | ☐ |
| 13 | La documentación está completa y es entendible | Manuales + carpeta `Software_Project/` | Cumple | ☐ |

## 3. Limitaciones conocidas
Se mantienen las de la versión 1 (no sustituye a un abogado; catálogo no exhaustivo con 7 temas pendientes; sin recuperación de contraseña por correo; límites en memoria; sin OCR; sin pruebas de integración con PostgreSQL ni pruebas de la web; IA externa) y se agregan:
- Un solo servidor, sin alta disponibilidad (SLA propuesto de 99.0%).
- Respaldos en el mismo servidor hasta activar la copia externa.
- El asistente no responde preguntas cuya respuesta solo está en tablas del PDF.

## 4. Declaración
☐ **Aceptación total.** El sistema cumple los criterios y se recibe a satisfacción.
☐ **Aceptación con observaciones.** Se recibe; el equipo atenderá las observaciones antes de: __________
☐ **No aceptación.** Motivos: __________

Observaciones del comité:

&nbsp;

## 5. Firmas
| Nombre | Rol | Firma | Fecha |
|---|---|---|---|
| José Luis Bautista | Profesor / comité de stakeholders | | |
| Luis Angel Simental Gutiérrez | Project Manager | | |
| Jonathan Martin García Coronel | Análisis de negocio y QA | | |
| Yubel Mitzu Regalado Bailón | IA y API | | |
| Yosvanni Bañuelos Flores | Full-stack y seguridad | | |

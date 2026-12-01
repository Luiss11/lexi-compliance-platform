# Acuerdo de Nivel de Servicio (SLA) propuesto — Lexi Compliance

| Campo | Valor |
|---|---|
| Versión | 1.0 propuesta, 1-dic-2026 |
| Proveedor | Equipo Lexi Compliance (Grupo 9B, UPD) |
| Cliente | Organización suscrita (PYME) |
| Vigencia | 12 meses desde la firma; revisión trimestral de metas |
| Aplica a | Servicio web https://157-230-135-66.sslip.io (o el dominio propio que lo sustituya) |

## 1. Descripción y alcance del servicio
Lexi Compliance es un servicio web (SaaS) para organizar el cumplimiento normativo de una PYME. Incluye:
- Acceso por navegador para los usuarios de la organización con 3 roles.
- Carga e indexación de documentos normativos (PDF con texto), asistente legal con citas, catálogo de obligaciones, tablero de tareas, evidencias selladas con SHA-256, agente de vacíos normativos, panel, expediente de auditoría y bitácora.
- Hospedaje, respaldos, actualizaciones y soporte técnico.

**No incluye**: asesoría legal (el sistema orienta, no sustituye a un abogado), carga de documentos por el proveedor más allá del arranque del piloto, integración con sistemas de autoridades, app móvil nativa, OCR de PDFs escaneados.

## 2. Indicadores de nivel de servicio (SLI) y metas (SLO)
| # | Indicador (SLI) | Cómo se mide | Meta (SLO) | Valor medido al 1-dic-2026 |
|---|---|---|---|---|
| 1 | Disponibilidad mensual | % de chequeos HTTPS exitosos a `/login` cada 5 min (UptimeRobot) | **≥ 99.0%** (≤ 7 h 18 min fuera de servicio al mes) | 0 reinicios no programados de contenedores en 12 días; monitoreo externo por activar |
| 2 | Tiempo de carga de páginas | Tiempo total de respuesta HTTPS del servidor, p95 | **≤ 1 s** | Mediana 0.13 s, máx. 0.17 s (`/`); 0.05 s (`/login`) |
| 3 | Tiempo de respuesta del asistente | Tiempo de búsqueda + redacción, p90 | **≤ 4 s** | Mediana 1.95 s, p90 3.43 s, máx. 3.86 s |
| 4 | Procesamiento de evidencia | Desde que el archivo llega al servidor hasta que queda sellado, p95, archivos ≤ 10 MB | **≤ 3 s** (sin contar la subida, que depende de la red del cliente) | Por medir con monitoreo |
| 5 | Indexación de un PDF normativo | Desde la carga hasta "Indexado", PDF ≤ 50 páginas | **≤ 5 min** | 4 PDFs de 23–33 páginas indexados el 26-nov |
| 6 | Éxito de respaldos | Respaldos nocturnos completos / días del mes | **100%** | 13 de 13 respaldos nocturnos sin error (19-nov a 1-dic), más 3 manuales |
| 7 | Restauración verificada | Pruebas semanales con "RESTAURACIÓN PROBADA" | **100%** | 2 de 2 pruebas semanales (22 y 29-nov) pasaron |
| 8 | Respuesta a incidentes | Tiempo hasta el primer contacto, por prioridad | Ver sección 6 | — |
| 9 | Exactitud del asistente | % de respuestas con cita correcta en el conjunto de evaluación | ≥ 80% (informativo, no penalizable) | 75% (3/4); abstenciones correctas 100% |

### Justificación de las metas
- **99.0% y no 99.9%**: la arquitectura es **un solo servidor** sin réplica (decisión AD-08 por costo). Las fuentes de indisponibilidad previstas son reinicios, actualizaciones y fallas del servidor; un 99.9% (≤ 44 min/mes) exige un segundo servidor y base administrada (+$486 MXN/mes, hoja *Sensibilidad*), que no se justifica antes de tener ~11 clientes que paguen.
- **Páginas ≤ 1 s**: el valor medido es 8 veces menor; la meta deja margen para crecer a ~25 organizaciones en el servidor actual (780 MB de RAM usados de 2 GB).
- **Asistente ≤ 4 s**: requisito NFR-001 del SRS; el p90 medido (3.43 s) lo cumple, y la mayor parte del tiempo es la llamada a OpenAI, que el proveedor no controla.
- **Respaldos y restauración al 100%**: son automáticos y verificables (cron + `restore-test.sh`); fallar uno es un incidente P2.

## 3. Disponibilidad y ventanas de mantenimiento
- Servicio disponible 24×7.
- **Mantenimiento programado**: domingos de 02:00 a 04:00 (hora del centro de México), avisado con 48 horas. No cuenta como indisponibilidad.
- El respaldo nocturno (03:00) detiene el buscador del asistente ~5 segundos; el resto del servicio sigue operando.
- Si el proveedor de IA (OpenAI) no está disponible, el asistente, la revisión de evidencias y el agente de vacíos muestran un error claro; **todas las demás funciones siguen disponibles**. Esto no cuenta como indisponibilidad del servicio.

## 4. Canales y horario de soporte
| Canal | Uso | Horario |
|---|---|---|
| Correo: luis.simental.isw@unipolidgo.edu.mx (asunto "Soporte Lexi") | Todo tipo de solicitud; deja registro | Lunes a viernes 9:00–18:00 |
| WhatsApp del equipo de soporte | Incidentes P1 y P2 | Lunes a viernes 9:00–18:00; P1 también fines de semana con mejor esfuerzo |
| Manual de usuario | Autoservicio | Siempre |

Cada solicitud recibe un folio y se registra con fecha, prioridad, responsable y solución.

## 5. Clasificación de incidentes
| Prioridad | Definición | Ejemplos |
|---|---|---|
| **P1 Crítica** | Servicio caído para todos, riesgo de pérdida o exposición de datos, evidencias corruptas | El sitio no carga; una empresa ve datos de otra; falla la verificación SHA-256 de evidencias sin causa del cliente |
| **P2 Alta** | Una función principal no sirve y no hay alternativa | No se puede iniciar sesión con un rol; no se pueden subir evidencias; falló el respaldo nocturno |
| **P3 Media** | Función secundaria con falla o con alternativa disponible | El asistente se abstiene con un documento que sí tiene la respuesta; error al imprimir el expediente |
| **P4 Baja** | Duda, ajuste o mejora | Cómo cargar el catálogo; cambiar un texto; nueva obligación |

## 6. Tiempos de respuesta y resolución
Tiempos en horario de soporte, salvo P1.
| Prioridad | Primera respuesta | Restablecimiento (solución o rodeo) | Solución definitiva | Comunicación |
|---|---|---|---|---|
| P1 | ≤ 1 hora (24×7, mejor esfuerzo fuera de horario) | ≤ 4 horas (= RTO) | ≤ 3 días hábiles | Aviso cada 2 horas hasta restablecer |
| P2 | ≤ 4 horas hábiles | ≤ 1 día hábil | ≤ 5 días hábiles | Aviso diario |
| P3 | ≤ 1 día hábil | ≤ 5 días hábiles | Siguiente versión | Al cerrar |
| P4 | ≤ 2 días hábiles | — | Según plan de versiones | Al cerrar |

**Justificación**: equipo pequeño sin guardia 24×7; el restablecimiento de P1 en 4 horas es alcanzable porque la restauración completa toma ~20 segundos y la reinstalación en un servidor nuevo ~45 minutos siguiendo el manual de despliegue.

## 7. Mantenimiento y actualizaciones
- **Parches de seguridad**: críticos en ≤ 72 horas; el resto en la siguiente ventana de mantenimiento. El sistema operativo aplica actualizaciones de seguridad automáticas (Ubuntu `unattended-upgrades`).
- **Versiones de la aplicación**: como máximo una por semana, en la ventana de mantenimiento; antes de cada una se hace un respaldo (procedimiento del Manual de despliegue, "Actualizar a una versión nueva").
- **Revisión de dependencias**: mensual (Next.js, FastAPI, imágenes de Docker).
- **Notas de versión**: se envían al cliente con cada actualización que cambie la forma de uso.
- Detalle: [Maintenance_Strategy.md](Maintenance_Strategy.md).

## 8. Seguridad y protección de datos
| Responsabilidad | Proveedor | Cliente |
|---|---|---|
| Cifrado en tránsito (HTTPS, HSTS) | ✅ | |
| Aislamiento de datos entre organizaciones | ✅ | |
| Contraseñas con hash (bcrypt) y bloqueo por intentos | ✅ | |
| Puertos internos cerrados, secretos fuera del repositorio | ✅ | |
| Bitácora de acciones | ✅ | |
| Notificar una brecha de datos | ✅ en ≤ 72 h | |
| Dar de alta y baja a su personal; asignar roles | | ✅ |
| Usar contraseñas seguras y no compartir cuentas | | ✅ |
| Contar con aviso de privacidad que mencione el uso de IA externa (OpenAI) y el hospedaje en EE. UU. | | ✅ |
| Decidir qué documentos y evidencias sube (datos de pacientes, empleados) | | ✅ |
| Validar con un profesional las decisiones legales | | ✅ |

El proveedor actúa como **encargado** del tratamiento y el cliente como **responsable**, en términos de la LFPDPPP. Al terminar el contrato, el proveedor entrega un respaldo completo (base de datos en formato estándar + archivos) y borra los datos en ≤ 30 días.

## 9. Respaldos y recuperación
| Política | Valor |
|---|---|
| Qué se respalda | Base de datos, evidencias y PDFs, índice del asistente |
| Frecuencia | Diaria, 03:00 |
| Retención | 14 días en el servidor |
| Verificación | Prueba automática de restauración cada domingo (verifica el SHA-256 de cada evidencia) |
| Copia fuera del servidor | Comprometida antes del primer cliente que pague (rclone a almacenamiento externo) |

Detalle: [Backup_and_Recovery_Strategy.md](Backup_and_Recovery_Strategy.md).

## 10. RTO y RPO
| Objetivo | Meta | Justificación |
|---|---|---|
| **RPO** (datos que se pueden perder) | **≤ 24 horas** | El respaldo es diario. Bajarlo a ~1 hora requiere archivado continuo de PostgreSQL (fase futura). |
| **RTO** (tiempo para volver a operar) | **≤ 4 horas** | Restauración medida: ~20 s en el mismo servidor; servidor nuevo desde cero ~45 min con el manual. Las 4 h cubren diagnóstico, aprovisionamiento y DNS. |

## 11. Monitoreo y reportes
| Qué | Herramienta | Frecuencia |
|---|---|---|
| Disponibilidad de `/login` | UptimeRobot (gratuito) | Cada 5 minutos, alerta por correo |
| CPU, RAM, disco del servidor | Métricas de DigitalOcean (activadas al crear el droplet) | Continuo; alerta si disco > 80% o RAM > 90% |
| Salud de la API | Healthcheck de Docker (`/api/v1/health`) | Cada 10 segundos; reinicio automático |
| Respaldos | `/var/log/lexi-backup.log` | Diario |
| Uso de IA | Bitácora y panel del proveedor | Mensual |

**Reporte mensual al cliente**: disponibilidad del mes, incidentes por prioridad y tiempos de respuesta, resultado de respaldos y pruebas de restauración, versiones instaladas y uso de IA.

## 12. Créditos, limitaciones y exclusiones
**Créditos por incumplimiento** (solo clientes que pagan): disponibilidad mensual < 99.0% → 10% de la mensualidad; < 95% → 25%. Durante el piloto gratuito no hay créditos.

**Exclusiones** (no cuentan para el SLA):
- Fallas de internet, red o dispositivo del cliente, incluidas redes que inspeccionan el tráfico HTTPS.
- Indisponibilidad del proveedor de IA o de DigitalOcean fuera del control del proveedor.
- Mantenimiento programado y avisado.
- Mal uso, cuentas compartidas o credenciales filtradas por el cliente.
- Contenido de los documentos cargados por el cliente y exactitud legal de las respuestas.
- PDFs escaneados sin texto (no indexables) y documentos con tablas complejas.
- Caso fortuito o fuerza mayor.

**Limitaciones conocidas**: un solo servidor; los límites de uso se reinician si se reinicia la API; no hay recuperación de contraseña por correo (la hace el administrador).

## 13. Firmas
| Parte | Nombre | Firma | Fecha |
|---|---|---|---|
| Proveedor | Luis Angel Simental Gutiérrez, Project Manager | | |
| Cliente | | | |

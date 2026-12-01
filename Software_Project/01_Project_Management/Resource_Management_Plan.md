# Plan de gestión de recursos

Versión de cierre. Fuentes: Project Team Charter v1.0 (15-oct), Team Alignment Update (26-oct) y ejecución real.

## 1. Recursos humanos
| Integrante | Rol | Fortalezas declaradas | Dedicación estimada |
|---|---|---|---|
| Luis Angel Simental Gutiérrez | PM y Scrum Master; integración e infraestructura | Coordinación, planeación, web, Docker | 8 h/semana |
| Jonathan Martin García Coronel | Analista de negocio y QA; líder desde el 27-oct | Requisitos, casos de prueba, criterios de aceptación | 8 h/semana |
| Yubel Mitzu Regalado Bailón | IA / RAG y backend | Recuperación de información, integración de LLM | 8 h/semana |
| Yosvanni Bañuelos Flores | Full-stack y seguridad | Interfaz web, autenticación, control de acceso | 8 h/semana |

Capacidad del trimestre: 4 personas × 8 h × 13 semanas = **416 h**. Esfuerzo estimado consumido: **488 h** (ver hoja *Desarrollo* de `Cost_Projection.xlsx`), es decir, ~17% por encima de la capacidad nominal, absorbido en las semanas de entrega.

## 2. Matriz RACI
R = Responsable · A = Aprueba · C = Consultado · I = Informado

| Actividad | Luis | Jonathan | Yubel | Yosvanni |
|---|---|---|---|---|
| Plan, cronograma y riesgos | R/A | C | I | I |
| Requisitos, SRS y trazabilidad | C | R/A | C | C |
| Auditoría de requisitos con LLM | I | R/A | C | I |
| Diseño (SDD) | R | C | R | C |
| Backend y base de datos | C | I | R/A | C |
| IA: asistente, agente de vacíos, revisión de evidencias | I | C | R/A | I |
| Frontend y experiencia de usuario | C | I | I | R/A |
| Seguridad (auth, roles, aislamiento, secretos) | C | I | C | R/A |
| Infraestructura, despliegue y respaldos | R/A | I | C | R |
| Pruebas y calidad | C | R/A | R | R |
| Documentación y manuales | R | R/A | C | C |
| Coordinación del equipo (desde el 27-oct) | C | R/A | I | I |

## 3. Suplencias
| Área | Titular | Suplente |
|---|---|---|
| Gestión | Luis → Jonathan (desde 27-oct) | Luis |
| Requisitos y QA | Jonathan | Luis |
| Backend e IA | Yubel | Yosvanni |
| Frontend y seguridad | Yosvanni | Yubel |
| Infraestructura | Luis | Yosvanni |

La suplencia se probó del 2 al 6 de noviembre (ausencia simulada de Yubel): Yosvanni cubrió el backend con la guía de operación que Yubel dejó el 28-oct.

## 4. Recursos materiales y servicios
| Recurso | Uso | Costo durante el curso |
|---|---|---|
| Computadoras personales | Desarrollo | Propias |
| GitHub (repositorio público) | Código, historial, CI | Gratis |
| Google Drive | Documentos del equipo | Gratis (cuenta institucional) |
| WhatsApp / Discord, Google Meet | Comunicación y ceremonias | Gratis |
| OpenAI API | Asistente, embeddings, revisión de evidencias | ≈ 5 USD/mes (CON-02) |
| DigitalOcean (droplet 2 GB) | Producción desde el 18-nov | 12 USD/mes, cubierto por el crédito de registro de 5 USD + ~$0.018/h |
| Dominio | Se usa `157-230-135-66.sslip.io` | Gratis |

## 5. Distribución real de la carga
- El historial de Git registra los 29 commits con la cuenta de Luis (`Luiss11`). Parte del trabajo de los demás integrantes se integró a través de archivos comprimidos (`lexi-*.zip`) y del trabajo documental en Drive, lo que hace difícil demostrar la contribución individual desde el repositorio.
- Recomendación para la siguiente fase: cada integrante trabaja en su rama y abre un Pull Request revisado por otro (el acuerdo de calidad del charter ya lo pedía).

## 6. Comunicación
| Mecanismo | Frecuencia | Responsable |
|---|---|---|
| Grupo de mensajería | Diario | Todos |
| Reunión de seguimiento (avance, bloqueos, siguientes pasos) | Semanal, 30 min | Líder en turno |
| Reunión de entrega | Antes de cada entrega | Líder en turno |
| Reporte de estado | Semanal desde el 30-oct | Jonathan |
| Registro de decisiones | ADR en `docs/adr/` | Quien toma la decisión |

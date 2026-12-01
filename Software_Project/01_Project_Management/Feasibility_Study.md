# Estudio de factibilidad — actualización de cierre

Versión 2.0 (1-dic-2026). Actualiza la sección 6 del Project Planning & Requirements Package (15-oct-2026) con datos medidos durante el proyecto. El estudio original del equipo ("Lexi Compliance Platform – Estudio de Factibilidad", 11-sep-2026) está en la carpeta compartida de Google Drive del equipo.

## 1. Resumen
El proyecto **es factible** técnica, operativa y económicamente para un piloto con PYMEs. Las condiciones que en octubre quedaron abiertas (calibrar la IA con normativa real y cotizar el hospedaje) ya se resolvieron con datos. La condición que sigue abierta es la **validación con usuarios reales**.

## 2. Evaluación por dimensión
| Dimensión | Oct-2026 | Dic-2026 | Evidencia |
|---|---|---|---|
| Técnica | Viable | **Viable (comprobada)** | Sistema completo en producción desde el 18-nov; 218 funciones de prueba en la API; páginas en ~0.13 s; asistente con mediana 1.95 s y máximo 3.86 s (medido el 1-dic) |
| Operativa | Viable con condición | **Viable con condición** | Manual de usuario y flujo de 4 estados; la condición (probar con negocios reales) sigue pendiente |
| Económica | Viable; hospedaje "por cotizar" | **Viable si hay ≥ 11 clientes que pagan** | Servidor 12 USD/mes; IA ≈ 2.81 MXN por organización al mes; ver `Cost_Projection.xlsx` |
| Calendario | Viable | **Cumplido** | Todos los hitos entregados antes del cierre, H8 con retraso (26-nov) |
| Legal y organizacional | Viable con controles | **Viable con controles** | Aviso "no sustituye a un abogado"; pendiente: opción de desactivar la IA por empresa y revisión legal del catálogo |
| IA | Viable con condición (umbral 0.30 provisional) | **Viable** | Umbral calibrado a 0.55 con NOM reales: preguntas con respuesta 0.63–0.78, ajenas ≤ 0.38 |

## 3. Factibilidad técnica
- **Stack probado**: Next.js 14, FastAPI, PostgreSQL 16 con pgvector, Qdrant 1.11, OpenAI (gpt-4o-mini y text-embedding-3-small), Docker Compose y Caddy.
- **Capacidad medida** (servidor de 1 vCPU y 2 GB): la pila completa usa ~780 MB de RAM y 11 GB de 48 GB de disco con un cliente.
- **Riesgo técnico residual**: un solo servidor (sin alta disponibilidad) y límites de uso guardados en memoria (válidos con una sola instancia).

## 4. Factibilidad económica
Resumen de `Cost_Projection.xlsx`:
| Concepto | Valor |
|---|---|
| Inversión inicial para operar con clientes | $39,790 MXN |
| Costo operativo mensual (1 a 15 clientes) | $4,147 a $6,607 MXN |
| Costo del primer año (inversión + operación) | $100,800 MXN |
| Punto de equilibrio operativo | 11 clientes que pagan a $490 MXN/mes |
| Gasto en efectivo de infraestructura e IA con 1 cliente | ≈ $460 MXN/mes |

El costo dominante es el **soporte humano** (~76% del costo mensual). Mientras el propio equipo dé el soporte, el desembolso real es solo infraestructura e IA.

## 5. Factibilidad legal
- Datos personales: aplica la LFPDPPP. Las preguntas, fragmentos y evidencias revisadas con IA se envían a OpenAI; el aviso de privacidad del cliente debe declararlo.
- Responsabilidad: el sistema orienta y documenta; las citas se generan del documento cargado y deben contrastarse con el DOF.
- Servidor en EE. UU. (DigitalOcean SFO2): se debe informar en el aviso de privacidad (transferencia internacional).

## 6. Conclusión y condiciones
Se recomienda continuar a una fase de **piloto con 3 PYMEs** bajo estas condiciones:
1. Completar la opción de desactivar la IA por empresa y el aviso de privacidad.
2. Revisión legal del catálogo de obligaciones (≈ $10,000 MXN).
3. Activar monitoreo externo y copia de respaldos fuera del servidor.
4. Medir disposición a pagar en el piloto antes de invertir en alta disponibilidad.

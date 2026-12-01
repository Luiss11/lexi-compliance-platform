# Proyección de costos y sostenibilidad financiera

Documento que acompaña a **[Cost_Projection.xlsx](Cost_Projection.xlsx)**. Todas las cifras salen de fórmulas del libro; si se cambia un supuesto (hoja *Supuestos*, celdas en azul), todo se recalcula. Montos en pesos mexicanos (MXN) salvo que se indique USD.

## 1. Metodología
1. **Desarrollo**: horas por paquete de trabajo × tarifa por hora. Las horas del curso vienen de las estimaciones del Project Planning Package (H3–H10) y del PM para los paquetes no estimados. Es un **costo hundido con valor académico**: nadie cobró, pero se valora para conocer cuánto costaría reproducir el sistema.
2. **Inversión inicial**: trabajo pendiente para operar con clientes reales (pruebas, recuperación de contraseña, privacidad, OCR, monitoreo, piloto) + revisión legal + dominio + 15% de contingencia.
3. **Operación mensual**: infraestructura con precios reales del proveedor + IA calculada por tokens + soporte en horas + 15% de contingencia.
4. **IA**: tokens por acción × precio por millón de tokens; uso típico por organización y peor caso acotado por el tope configurado.
5. **Proyección a 12 meses**: rampa de clientes de 1 a 15, cada uno con 3 meses de piloto gratuito antes de pagar $490 MXN/mes.

## 2. Supuestos principales
| Supuesto | Valor | Justificación |
|---|---|---|
| Tipo de cambio | 18 MXN/USD | Supuesto de planeación |
| Tarifa de desarrollo | $150 MXN/h | Desarrollador junior en México |
| Servidor | 12 USD/mes (2 GB); 24 USD con más de 25 clientes | Precio del droplet contratado; medido: 780 MB en uso |
| Respaldos | 20% del servidor (snapshots) + 1 USD externo | Política del proveedor; respaldos de ~3 MB/día |
| Precios de IA | gpt-4o-mini 0.15/0.60 USD por 1M tokens; embeddings 0.02 | Lista de precios de OpenAI (verificar al cotizar) |
| Uso típico de IA por organización | 200 preguntas, 50 revisiones de evidencia, 4 análisis de vacíos, 5 PDFs al mes | Estimación del equipo |
| Soporte | 20 h base + 1 h por cliente al mes | Estimación del equipo |
| Licencias | $0 | Todo el software es open source |
| Contingencia | 15% | Imprevistos |

## 3. Resultados
### 3.1 Inversión inicial de implementación: **$39,790 MXN**
| Concepto | MXN |
|---|---|
| 160 h de trabajo pendiente (9 paquetes) | 24,000 |
| Revisión legal del catálogo | 10,000 |
| Dominio propio (primer año) | 600 |
| Contingencia 15% | 5,190 |

El desarrollo ya realizado durante el curso (488 h) equivale a **$73,200 MXN** de valor académico.

### 3.2 Costo operativo mensual
| Concepto | Mes 1 (1 cliente) | Mes 12 (15 clientes) |
|---|---|---|
| Servidor + snapshots + copia externa | 277 | 277 |
| Dominio y correo de soporte | 176 | 176 |
| IA (OpenAI) | 3 | 42 |
| Mantenimiento y soporte | 3,150 | 5,250 |
| Contingencia 15% | 541 | 862 |
| **Total** | **$4,147** | **$6,607** |

Promedio del año: **$5,084 MXN/mes**.

### 3.3 Primer año
| Indicador | Valor |
|---|---|
| Costo total (inversión + 12 meses) | **$100,800 MXN** |
| Ingresos con la rampa supuesta | $19,110 MXN |
| Resultado acumulado al mes 12 | –$81,690 MXN |
| Punto de equilibrio operativo | **11 clientes que pagan** |
| Clientes que pagan para recuperar la inversión en 12 meses | 21 |

### 3.4 Costo de IA
| | USD | MXN |
|---|---|---|
| Una pregunta al asistente | 0.00063 | 0.011 |
| Uso típico por organización al mes | 0.156 | 2.81 |
| **Máximo** por organización al mes (tope de 200 llamadas/día) | 3.78 | 68.10 |

El tope de uso (hallazgo H-04 de la auditoría) convierte el gasto de IA en una cantidad máxima conocida.

## 4. ¿Es financieramente sostenible?
**Sí, con condiciones.**
- **El costo técnico es mínimo**: servidor, respaldos e IA suman ≈ $460 MXN/mes con un cliente. Una sola clínica que pague $490 cubre la infraestructura.
- **El costo real es el soporte humano** (~76% del total). Con el soporte valorado a $150/h, se necesitan **11 clientes que paguen** para cubrir la operación.
- **Con la rampa supuesta (15 clientes al mes 12, con piloto de 3 meses), el primer año cierra con pérdida** de ~$81,700 MXN, casi toda por la inversión inicial y las horas de soporte. Es un resultado normal en el primer año de un SaaS con piloto gratuito.
- **Mientras el propio equipo dé el soporte**, el desembolso en efectivo es pequeño y el proyecto se puede sostener desde el primer cliente.

## 5. Factores que pueden aumentar el costo
Detalle en la hoja *Sensibilidad*:
| Factor | Costo adicional mensual |
|---|---|
| El soporte requiere el doble de horas base | +$3,000 |
| Todas las organizaciones llegan al tope de IA (15 clientes) | +$979 |
| Alta disponibilidad para un SLA de 99.9% | +$486 |
| Tarifa de desarrollo sube a $250/h | +$3,500 |
| Depreciación del peso del 20% | +$89 |
| Servidor de 4 GB desde el inicio | +$259 |

Riesgos de costo no cuantificados: cambios de precio de OpenAI, honorarios legales recurrentes si cambia la normativa y costo de adquisición de clientes (marketing y ventas, fuera de esta proyección).

## 6. Recomendaciones
1. Mantener el piloto en 3 meses y medir disposición a pagar antes de invertir en alta disponibilidad.
2. Reducir horas de soporte con autoservicio: catálogo por giro ya cargado, manual de usuario y página pública.
3. Revisar precios de OpenAI cada trimestre; el tope de uso protege el margen.
4. Ofrecer el plan para despachos (varias organizaciones por cuenta) para bajar el costo de adquisición por cliente.

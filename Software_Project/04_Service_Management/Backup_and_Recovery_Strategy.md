# Estrategia de respaldo y recuperación

## 1. Qué se respalda
| Componente | Archivo del respaldo | Por qué importa |
|---|---|---|
| Base de datos PostgreSQL | `db.dump` (`pg_dump` formato custom) | Organizaciones, usuarios, tareas, huellas SHA-256, bitácora |
| Evidencias y PDFs (`/data/storage`) | `storage.tar.gz` | Las evidencias son el corazón del producto: sin ellas no se demuestra el cumplimiento |
| Índice del asistente (Qdrant) | `qdrant.tar.gz` | Sin él, el asistente no encuentra la normativa (reindexar se salta documentos ya listos) |
| Integridad del respaldo | `SHA256SUMS` | Detecta un respaldo dañado antes de restaurarlo |

## 2. Política
| Elemento | Valor |
|---|---|
| Frecuencia | Diaria a las 03:00 (cron) |
| Retención | 14 días en `/var/backups/lexi` |
| Consistencia | Qdrant se detiene ~5 s durante la copia; PostgreSQL con `pg_dump` en caliente |
| Copias parciales | Se escriben en `*.parcial` y se renombran solo al terminar |
| Prueba de restauración | Cada domingo 04:30, automática |
| Copia fuera del servidor | Soportada (`BACKUP_REMOTE` con rclone); **pendiente de activar** |
| Snapshots del proveedor | Recomendado (20% del costo del droplet) |

## 3. Scripts
| Script | Qué hace |
|---|---|
| `scripts/backup.sh` | Respaldo completo + sumas SHA-256 + retención + copia remota opcional |
| `scripts/restore-test.sh --latest` | Restaura en un PostgreSQL **temporal**, verifica que **cada evidencia y cada PDF** registrados existan con su SHA-256 sellado, y que el índice se pueda leer. No toca producción |
| `scripts/restore.sh <respaldo>` | Restauración real: detiene web y API, reemplaza base, archivos e índice, y vuelve a levantar todo |

## 4. Objetivos
| | Meta | Medido |
|---|---|---|
| RPO | ≤ 24 h | Respaldo diario |
| RTO | ≤ 4 h | Restauración en el mismo servidor: ~20 s (18-nov). Servidor nuevo: ~45 min |

## 5. Pruebas realizadas
| Fecha | Prueba | Resultado |
|---|---|---|
| 6-nov | Respaldo y prueba de restauración en local | RESTAURACIÓN PROBADA |
| 6-nov | Respaldo con archivo dañado | Detectado por sumas SHA-256 |
| 6-nov | Evidencia alterada dentro del respaldo | Detectada: "ALTERADO … 1 archivo no coincide con su SHA-256" |
| 6-nov | Restauración real: tarea creada después del respaldo | Desapareció al restaurar (3 → 2 tareas); evidencias verificadas por la API |
| 18-nov | Restauración del demo en el servidor nuevo | 6 evidencias y 1 documento íntegros |
| 22 y 29-nov | Pruebas semanales automáticas | 2 de 2 RESTAURACIÓN PROBADA |

## 6. Procedimientos de recuperación
### 6.1 Se borró o dañó información (servidor sano)
1. Elegir el respaldo anterior al problema en `/var/backups/lexi`.
2. `scripts/restore-test.sh <respaldo>` (debe decir RESTAURACIÓN PROBADA).
3. `scripts/restore.sh <respaldo>` y escribir `RESTAURAR`.
4. Verificar panel, una evidencia y el asistente. Avisar al cliente qué periodo se perdió (≤ 24 h).

### 6.2 Se perdió el servidor
1. Crear un servidor nuevo con la [Deployment_Strategy.md](Deployment_Strategy.md) usando el **mismo `.env.prod`** (guardado fuera del servidor).
2. Copiar el último respaldo desde el almacenamiento externo (`rclone copy`).
3. `scripts/restore.sh <respaldo> --yes`. No crear la organización: viene en el respaldo.
4. Actualizar el DNS si cambió la IP.

## 7. Riesgo abierto
Hoy los respaldos viven **en el mismo servidor**. Si el servidor se pierde, se pierden también. Antes del primer cliente que pague: activar `BACKUP_REMOTE` (≈ 1 USD/mes) y los snapshots semanales del proveedor.

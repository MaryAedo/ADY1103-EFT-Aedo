# Justificación de la arquitectura y costos

**Nombre del estudiante:** Marysabel Aedo Moreno  
**Empresa y rubro (EP1):** Banco Fortis Latam — Rubro: Banco (`--rubro 1`, `sector: "1"`)

**Región de AWS:** `us-east-1`

---

## 1. Problema que la arquitectura debe resolver

En el incidente de Nivel 1 del post-mortem de referencia, la resolución DNS hacia el proveedor externo de autorizaciones subió de 1–15 ms a 150–400 ms desde el minuto 3, provocando reintentos sin límite, fuga de descriptores de archivo y aumento de hilos hasta el minuto 5. Esto superó el SLO de errores 5xx (≤ 1 %/min, llegando a 35 % en el peak) y el SLO de latencia p95 (≤ 1 s, llegando a 2–5 s) dentro de un SLA de disponibilidad mensual del 99 %, generando una pérdida de **$90.440 USD** por incidente (**$271.320 USD/año** en 3 incidentes).

---

## 2. Herramienta por función

| Función | Herramienta | Indicador de la pauta | Por qué esta herramienta |
|---|---|---|---|
| Métricas de infraestructura y aplicación | CloudWatch Agent (`SRELab/EC2` para memoria y disco), métrica nativa `AWS/EC2` (`CPUUtilization`) y Prometheus (`localhost:5000`) | 1, 3, 4 | Separa las métricas de la instancia EC2 de las métricas de aplicación comprobadas en las capturas, recolectadas cada 15 s por Prometheus con retención de 15 días. Las capturas muestran hilos, conexiones de base de datos, lag de Kafka, solicitudes, latencia y transacciones; no demuestran métricas de DNS ni descriptores de archivo. |
| Visualización técnica y de negocio | Grafana (`v10.0.3` en `:3000`) | 13 | Presenta dashboards de infraestructura, negocio y costos/pérdidas. Las capturas disponibles son PNG y no acreditan un dashboard Grafana conectado a CloudWatch ni reglas de alerta de Grafana. |
| Logs de la aplicación | CloudWatch Agent (`file_amazon-cloudwatch-agent.json`) y CloudWatch Logs (`/sre-lab/transacciones`) | 6, 14 | La configuración apunta a `/home/ubuntu/curso-ady1103/transactions.log` y fija 7 días de retención. La captura [03_cloudwatch_dashboard_logs.png](evidencias/trazabilidad/03_cloudwatch_dashboard_logs.png) muestra eventos en el grupo de CloudWatch Logs; no hay captura de un filtro métrico. |
| Métrica personalizada desde logs | No verificada en el repositorio | 6, 7, 14 | No hay captura ni configuración que demuestre un filtro métrico de CloudWatch; no se afirma que `EventosIncidente` esté desplegada. |
| Alarma y notificación | CloudWatch Alarm `Alarma-Critica-SEV1-Banco-Fortis` (`AWS/EC2`, `CPUUtilization`) y Amazon SNS (`alerta-sev1-banco-fortis`) | 7, 10 | El detalle de consola muestra `> 70` durante 5 minutos. El `0.1` del correo SNS fue el umbral temporal de una prueba controlada para gatillar y verificar la notificación; no corresponde al umbral de producción ni a una alerta de errores 5xx. |
| Costos | Dashboard de costos/pérdidas con datos de negocio simulados; plantilla de estimación con precios públicos | 9, 15, 16 | Las capturas no muestran facturación AWS real ni serie `UnblendedCost`. En AWS Learner Lab, el rol `labrole` no permite Billing ni Cost Explorer; los costos del inyector, si se ejecuta fuera de este repositorio, son simulados. |
| Atribución de gastos | Etiquetas de AWS (`Project=ADY1103-EFT`, `Rubro=Banco`, `Environment=Produccion`, `Owner=Marysabel-Aedo`) | 8 | La captura de etiquetas de EC2 muestra los tags en `us-east-1`; no acredita activación de etiquetas de asignación de costos en Billing. |
| Control de presupuesto de costos | No verificado en el repositorio | 9, 16 | No hay evidencia de alarma presupuestaria ni de una alarma sobre `UnblendedCost`; el costo mensual queda como estimación teórica documentada en la sección 4. |

---

## 3. Umbrales de alerta

| Indicador | SLO o SLA de la EP1 | Umbral / objetivo | Justificación y evidencia | Dónde se alerta |
|---|---|---|---|---|
| Disponibilidad del servicio | SLA `≥ 99 %` mensual | Objetivo mensual; no hay métrica de disponibilidad/alarma directa verificada en las capturas | El presupuesto de error debe calcularse sobre el periodo mensual acordado; una alarma de CPU no representa por sí sola disponibilidad del servicio. | Objetivo documentado; alerta directa no verificada |
| Tasa de respuestas 5xx | SLO `≤ 1 %` por minuto | La consulta PromQL calcula el ratio por ventana de 1 minuto; no hay umbral de alerta automático verificado | El dashboard permite comparar la tasa observada con el SLO. No se afirma que haya una regla de Grafana o CloudWatch para 5xx. | Dashboard Prometheus/Grafana; alarma no verificada |
| Latencia p95 | SLO `≤ 1 s` | La consulta PromQL calcula p95 por endpoint; no hay umbral de alerta automático verificado | La latencia p95 medida se contrasta con 1 s como objetivo del caso; no hay evidencia de regla de alerta para este indicador. | Dashboard Prometheus/Grafana; alarma no verificada |
| CPU de EC2 | Señal operacional complementaria a los SLO/SLA | `CPUUtilization > 70` durante 1 datapoint en 5 minutos, según detalle de consola | El correo que muestra `0.1` correspondió a una prueba controlada con umbral temporalmente bajo para gatillar la notificación; no es el umbral de producción ni un SLO del caso. | CloudWatch Alarm `Alarma-Critica-SEV1-Banco-Fortis` → SNS |
| Presupuesto mensual | Control OpEx | `C_obs` en sección 4; no hay alarma presupuestaria verificada | Se estima con precios de lista públicos y supuestos; no hay serie `UnblendedCost` ni alarma de presupuesto acreditada. | Propuesta documentada; alarma no verificada |

---

## 4. Costos y relación costo-beneficio

### Plantilla de cálculo teórico mensual en `us-east-1`

Estimación teórica de referencia en `us-east-1`, con precios públicos consultados el **08-12-2026** y supuestos explícitos para el volumen de logs y notificaciones. No representa facturación observada: el rol `labrole` de AWS Learner Lab no permite consultar Billing ni Cost Explorer.

| Componente | Cantidad / supuesto mensual | Precio unitario público en `us-east-1` | Cálculo del subtotal mensual (USD) |
|---|---:|---:|---:|
| EC2 `t3.small` (Linux, On-Demand) | 730 horas | $0.0209 / hora | 730 × $0.0209 = $15.257 |
| EBS gp3 | 20 GiB-mes | $0.08 / GiB-mes | 20 × $0.08 = $1.60 |
| CloudWatch Logs: ingestión | 1 GiB/mes (supuesto) | $0.50 / GiB | 1 × $0.50 = $0.50 |
| CloudWatch Logs: almacenamiento (retención 7 días) | 0.233 GiB-mes (1 GiB × 7/30) | $0.03 / GiB-mes | 0.233 × $0.03 = $0.007 |
| CloudWatch métricas personalizadas | 2 métricas activas (`mem_used_percent`, `disk_used_percent` en `SRELab/EC2`) | $0.30 / métrica-mes | 2 × $0.30 = $0.60 |
| CloudWatch alarmas | 1 alarma estándar de CPU de EC2 | $0.10 / alarma-mes | 1 × $0.10 = $0.10 |
| Amazon SNS (notificaciones) | 10 publicaciones y 10 entregas por email/mes (supuesto) | $0.50 / millón de solicitudes; $2 / 100,000 emails | (10 × $0.50 / 1,000,000) + (10 × $2 / 100,000) = $0.000205 |
| **Total mensual teórico (`C_obs`)** |  |  | **$18.064205 ≈ $18.06 USD/mes** |

- **Fuentes públicas consultadas el 08-12-2026:** [EC2 T3 (Linux, us-east-1)](https://aws.amazon.com/ec2/instance-types/t3/), [EBS gp3](https://aws.amazon.com/ebs/pricing/), [CloudWatch](https://aws.amazon.com/cloudwatch/pricing/) y [SNS](https://aws.amazon.com/sns/pricing/). Precios de referencia: `t3.small` $0.0209/h; gp3 $0.08/GiB-mes; Logs $0.50/GiB ingerido y $0.03/GiB-mes almacenado; métrica personalizada $0.30/métrica-mes; alarma estándar $0.10/alarma-mes.
- **Supuestos y alcance:** instancia EC2 `t3.small` por 730 h/mes, 20 GiB gp3, 1 GiB de logs ingeridos al mes, retención de 7 días en régimen estable (0.233 GiB-mes), 2 métricas activas, 1 alarma estándar y 10 publicaciones/entregas de SNS por email. El subtotal SNS incluye solicitudes API y entregas de email según tarifas públicas. Estimación bruta antes de free tier, créditos, descuentos e impuestos; excluye IPv4 pública, transferencia de datos, snapshots, uso adicional de CPU T3 Unlimited y costos de Grafana/Prometheus más allá de la instancia ya calculada.
- **Limitación de facturación:** el rol `labrole` no permite acceder a Billing ni Cost Explorer; `C_obs` es una estimación teórica, no una factura real. Cualquier costo emitido por un inyector de telemetría es simulado y el inyector no está incluido en este repositorio.
- **Pérdida del post-mortem (Banco):** **$90.440 USD por incidente** y **$271.320 USD/año** para 3 incidentes. La pérdida anual promedio equivale a `$271.320 ÷ 12 = $22.610 USD/mes`.
- **Contraste:** costo anual teórico `C_obs × 12 = $216.77 USD/año`; frente a la pérdida promedio mensualizada de `$271.320 ÷ 12 = $22.610 USD/mes`, la relación `C_obs ÷ $22.610 = 0.0799 %`. El costo anual equivale a `0.0799 %` de `$271.320 USD/año`; el costo mensual es `0.0200 %` de `$90.440 USD` por incidente. Esta comparación no implica que la arquitectura evite por sí sola todas las pérdidas.
- **Dimensiones y relación con el desempeño:** el dashboard de caso muestra indicadores de negocio y pérdida simulada; no se afirma que mida el gasto de AWS, dimensiones `UnblendedCost` ni una anomalía real de costos. Como hipótesis operativa, mayor latencia/errores pueden incrementar reintentos y consumo de recursos; esa correlación no está demostrada por las capturas actuales.
- **Medida de optimización propuesta:** evaluar el apagado o la reducción de recursos de cómputo en `Desarrollo` fuera del horario laboral y ajustar la retención/tamaño según uso medido. No se fijan horarios ni factores de ahorro sin datos que los respalden, y no se afirma que esta automatización esté desplegada en el laboratorio.

### Evidencias disponibles

- Prometheus — [targets UP](evidencias/prometheus/01_targets_up.png), [tasa por endpoint](evidencias/prometheus/02_promql_rate_endpoints_graph.png), [tabla de tasas](evidencias/prometheus/03_promql_rate_endpoints_table.png), [errores 5xx](evidencias/prometheus/04_promql_errores_5xx_graph.png), [ratio 5xx](evidencias/prometheus/04b_promql_ratio_5xx_graph.png), [latencia p95](evidencias/prometheus/05_promql_latencia_p95.png), [hilos activos](evidencias/prometheus/06_promql_hilos_activos.png), [transacciones](evidencias/prometheus/07_promql_transacciones_negocio.png).
- Dashboards — [infraestructura](evidencias/dashboards/01a_dashboard_infraestructura_top.png), [negocio](evidencias/dashboards/02a_dashboard_negocio_top.png), [costos/pérdidas](evidencias/dashboards/03_dashboard_costos_perdidas.png) y capturas de incidente `04a`, `04b`, `04c` en `evidencias/dashboards/`.
- Alertas — [tópico SNS](evidencias/alertas/01_sns_topic_suscripcion.png), [configuración](evidencias/alertas/02_alarma_configurada.png), [alarma disparada](evidencias/alertas/02b_alarma_disparada.png), [notificación](evidencias/alertas/03_notificacion_email_sns.png).
- Trazabilidad — [simulación SEV-1](evidencias/trazabilidad/01_simulacion_sev1_terminal.png), [recuperación](evidencias/trazabilidad/02_recuperacion_sev1_terminal.png) y [dashboard de CloudWatch Logs](evidencias/trazabilidad/03_cloudwatch_dashboard_logs.png).
- Costos — [etiquetas EC2](evidencias/costos/01_tags_instancia_ec2.png); dashboard de negocio/pérdidas enlazado desde `evidencias/dashboards/`. No hay evidencia de gasto `UnblendedCost`.

---

## 5. Limitaciones y riesgos

| Limitación o riesgo | Impacto en el monitoreo | Probabilidad (baja, media, alta) | Mitigación o declaración |
|---|---|---|---|
| Sin acceso a Billing ni Cost Explorer (rol `labrole`) | No se puede consultar facturación real de la cuenta ni activar etiquetas de asignación de costos en Billing o AWS Budgets. | Alta | Se declara explícitamente en el informe; el costo mensual se estima con precios públicos y supuestos. No se afirma que haya alarmas sobre `UnblendedCost`. |
| Costos simulados en el dashboard del caso | Los montos del dashboard representan métricas simuladas de negocio, no dinero real facturado ni pérdidas reales. | Alta | Se distingue el impacto económico de referencia ($90.440 USD por incidente) de la factura AWS, que no está disponible en este entorno. |
| Evidencia incompleta de métricas derivadas de logs | La captura confirma eventos visibles en CloudWatch Logs, pero no hay evidencia de un filtro métrico. | Media | Se documenta la recepción visible de logs y se deja el filtro métrico como paso no verificado. |

---

## 6. Conclusión

Las evidencias actuales muestran métricas de aplicación en Prometheus/Grafana y una alarma de CPU de EC2 notificada mediante SNS. La arquitectura propuesta puede ampliarse para alertar sobre errores y latencia, pero no se presentan esos mecanismos como desplegados sin evidencia verificable. La estimación teórica de costos se contrasta con **$90.440 USD** por incidente (**$271.320 USD/año** para tres incidentes); no se dispone de facturación real por las limitaciones de `labrole`. Para producción se requerirían acceso a Billing/Cost Explorer, alertas presupuestarias y alta disponibilidad según objetivos de servicio.

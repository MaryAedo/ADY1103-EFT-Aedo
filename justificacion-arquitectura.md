# Justificación de la arquitectura y costos

**Nombre del estudiante:** Marysabel Aedo Moreno  
**Empresa y rubro (EP1):** Banco Fortis Latam — Rubro: Banco (`--rubro 1`)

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
| Logs de la aplicación | CloudWatch Agent (`file_amazon-cloudwatch-agent.json`) y CloudWatch Logs (`/sre-lab/transacciones`) | 6, 14 | La configuración apunta a `/home/ubuntu/curso-ady1103/transactions.log` y fija 7 días de retención. Las capturas muestran logs JSON del simulador, pero no una vista de CloudWatch Logs que confirme su recepción. |
| Métrica personalizada desde logs | No verificada en el repositorio | 6, 7, 14 | No hay captura ni configuración que demuestre un filtro métrico de CloudWatch; no se afirma que `EventosIncidente` esté desplegada. |
| Alarma y notificación | CloudWatch Alarm `Alarma-Critica-SEV1-Banco-Fortis` (`AWS/EC2`, `CPUUtilization`) y Amazon SNS (`alerta-sev1-banco-fortis`) | 7, 10 | El detalle de la alarma muestra `> 70` durante 5 minutos, pero el correo de SNS informa un umbral de `0.1`. La configuración activa debe verificarse para resolver esta discrepancia; no se afirma que la alarma evalúe la tasa de errores 5xx. |
| Costos | Dashboard de costos/pérdidas con datos de negocio simulados; plantilla de estimación con precios públicos | 9, 15, 16 | Las capturas no muestran facturación AWS real ni serie `UnblendedCost`. En AWS Learner Lab, el rol `labrole` no permite Billing ni Cost Explorer; los costos del inyector, si se ejecuta fuera de este repositorio, son simulados. |
| Atribución de gastos | Etiquetas de AWS (`Project=ADY1103-EFT`, `Rubro=Banco`, `Environment=Produccion`, `Owner=Marysabel-Aedo`) | 8 | La captura de etiquetas de EC2 muestra los tags en `us-east-1`; no acredita activación de etiquetas de asignación de costos en Billing. |
| Control de presupuesto de costos | No verificado en el repositorio | 9, 16 | No hay evidencia de alarma presupuestaria ni de una alarma sobre `UnblendedCost`; el costo mensual queda como estimación teórica documentada en la sección 4. |

---

## 3. Umbrales de alerta

| Indicador | SLO o SLA de la EP1 | Umbral elegido | Justificación | Dónde se alerta (Grafana / CloudWatch) |
|---|---|---|---|---|
| CPU de EC2 | Disponibilidad mensual objetivo del 99 % | El detalle de consola muestra `CPUUtilization > 70` en 5 minutos; el email asociado informa `> 0.1` | La evidencia tiene umbrales incompatibles; confirmar la alarma activa antes de entregar. No equivale por sí sola a una alarma del SLO de 5xx. | CloudWatch Alarm `Alarma-Critica-SEV1-Banco-Fortis` → SNS |
| Tasa de respuestas 5xx | SLO de referencia `≤ 1 %/min` | La consulta PromQL calcula el ratio; no hay umbral de alerta desplegado verificado | El dashboard permite observar la tasa contra el SLO de negocio, pero no hay evidencia de una regla de alerta de Grafana o CloudWatch basada en 5xx. | Dashboard Prometheus/Grafana; alarma no verificada |
| Presupuesto mensual | Control OpEx | Plantilla `C_obs` en sección 4; umbral aún por completar | La estimación debe basarse en precios públicos y consumos/supuestos documentados. No hay serie `UnblendedCost` ni alarma de presupuesto acreditada. | Propuesta documentada; alarma no verificada |

---

## 4. Costos y relación costo-beneficio

### Plantilla de cálculo teórico mensual en `us-east-1`

Completar con precios públicos vigentes en la región `us-east-1` y cantidades medidas o supuestos documentados. El cálculo es teórico y debe indicar si considera free tier, descuentos, créditos e impuestos.

| Componente | Cantidad / supuesto mensual | Precio unitario público en `us-east-1` | Cálculo del subtotal mensual (USD) |
|---|---:|---:|---:|
| EC2 `t3.small` (Linux, On-Demand) | 730 horas | $______ / hora | 730 × precio = $______ |
| EBS gp3 | 20 GiB-mes | $______ / GiB-mes | 20 × precio = $______ |
| CloudWatch Logs: ingestión | ______ GiB/mes | $______ / GiB | GiB ingestados × precio = $______ |
| CloudWatch Logs: almacenamiento (retención 7 días) | ______ GiB-mes | $______ / GiB-mes | GiB almacenados × precio = $______ |
| CloudWatch métricas personalizadas | 2 métricas activas (`mem_used_percent`, `disk_used_percent` en `SRELab/EC2`) | $______ / métrica-mes | 2 × precio = $______ |
| CloudWatch alarmas | 1 alarma estándar de CPU de EC2 | $______ / alarma-mes | 1 × precio = $______ |
| Amazon SNS (notificaciones) | ______ notificaciones/mes | $______ / unidad o millón | Volumen × precio = $______ |
| **Total mensual teórico (`C_obs`)** |  |  | **$______ USD/mes** |

- **Supuestos:** instancia EC2 `t3.small`, 20 GiB gp3, 730 horas al mes, CloudWatch Logs `/sre-lab/transacciones` con retención de 7 días, 2 métricas personalizadas de agente, 1 alarma estándar de CPU y notificaciones SNS. Completar la ingestión/almacenamiento de logs, cantidad de notificaciones, precios unitarios y fecha de consulta: ______.
- **Limitación de facturación:** el rol `labrole` no permite acceder a Billing ni Cost Explorer; el total es una estimación teórica y no una factura real. Cualquier costo emitido por un inyector de telemetría es simulado y el inyector no está incluido en este repositorio.
- **Pérdida del post-mortem (Banco):** **$90.440 USD por incidente** y **$271.320 USD/año** para 3 incidentes. La pérdida anual promedio equivale a `$271.320 ÷ 12 = $22.610 USD/mes`.
- **Contraste:** costo anual teórico del stack = `C_obs × 12 = $______ USD/año`; relación entre costo mensual de observabilidad e impacto promedio = `C_obs ÷ $22.610 = ______`. Comparar ambos valores como análisis costo-beneficio; no afirmar que la arquitectura por sí sola evita la totalidad de las pérdidas.
- **Dimensiones y relación con el desempeño:** el dashboard de caso muestra indicadores de negocio y pérdida simulada; no se afirma que mida el gasto de AWS, dimensiones `UnblendedCost` ni una anomalía real de costos. Como hipótesis operativa, mayor latencia/errores pueden incrementar reintentos y consumo de recursos; esa correlación no está demostrada por las capturas actuales.
- **Medida de optimización propuesta:** apagar/reducir recursos de cómputo en `Desarrollo` fuera del horario laboral (lunes a viernes 08:00–19:00 hora de Chile, donde el modelo aplica un factor `0.35` fuera de jornada) y ajustar retención/tamaño según uso real. No se afirma que esta automatización esté desplegada en el laboratorio.

### Evidencias disponibles

- Prometheus — [targets UP](evidencias/prometheus/01_targets_up.png), [tasa por endpoint](evidencias/prometheus/02_promql_rate_endpoints_graph.png), [tabla de tasas](evidencias/prometheus/03_promql_rate_endpoints_table.png), [errores 5xx](evidencias/prometheus/04_promql_errores_5xx_graph.png), [ratio 5xx](evidencias/prometheus/04b_promql_ratio_5xx_graph.png), [latencia p95](evidencias/prometheus/05_promql_latencia_p95.png), [hilos activos](evidencias/prometheus/06_promql_hilos_activos.png), [transacciones](evidencias/prometheus/07_promql_transacciones_negocio.png).
- Dashboards — [infraestructura](evidencias/dashboards/01a_dashboard_infraestructura_top.png), [negocio](evidencias/dashboards/02a_dashboard_negocio_top.png), [costos/pérdidas](evidencias/dashboards/03_dashboard_costos_perdidas.png) y capturas de incidente `04a`, `04b`, `04c` en `evidencias/dashboards/`.
- Alertas — [tópico SNS](evidencias/alertas/01_sns_topic_suscripcion.png), [configuración](evidencias/alertas/02_alarma_configurada.png), [alarma disparada](evidencias/alertas/02b_alarma_disparada.png), [notificación](evidencias/alertas/03_notificacion_email_sns.png).
- Trazabilidad — [simulación SEV-1](evidencias/trazabilidad/01_simulacion_sev1_terminal.png) y [recuperación](evidencias/trazabilidad/02_recuperacion_sev1_terminal.png).
- Costos — [etiquetas EC2](evidencias/costos/01_tags_instancia_ec2.png); dashboard de negocio/pérdidas enlazado desde `evidencias/dashboards/`. No hay evidencia de gasto `UnblendedCost`.

---

## 5. Limitaciones y riesgos

| Limitación o riesgo | Impacto en el monitoreo | Probabilidad (baja, media, alta) | Mitigación o declaración |
|---|---|---|---|
| Sin acceso a Billing ni Cost Explorer (rol `labrole`) | No se puede consultar facturación real de la cuenta ni activar etiquetas de asignación de costos en Billing o AWS Budgets. | Alta | Se declara explícitamente en el informe; el costo mensual se estima con precios públicos y supuestos. No se afirma que haya alarmas sobre `UnblendedCost`. |
| Costos simulados en el dashboard del caso | Los montos del dashboard representan métricas simuladas de negocio, no dinero real facturado ni pérdidas reales. | Alta | Se distingue el impacto económico de referencia ($90.440 USD por incidente) de la factura AWS, que no está disponible en este entorno. |
| Evidencia incompleta de CloudWatch Logs y métricas | La configuración del agente está en el repositorio, pero no hay captura que confirme ingestión de logs ni filtro métrico. | Media | Se documenta lo configurado y se señalan explícitamente los pasos que requieren evidencia adicional. |

---

## 6. Conclusión

Las evidencias actuales muestran métricas de aplicación en Prometheus/Grafana y una alarma de CPU de EC2 notificada mediante SNS. La arquitectura propuesta puede ampliarse para alertar sobre errores y latencia, pero no se presentan esos mecanismos como desplegados sin evidencia verificable. La estimación teórica de costos se contrasta con **$90.440 USD** por incidente (**$271.320 USD/año** para tres incidentes); no se dispone de facturación real por las limitaciones de `labrole`. Para producción se requerirían acceso a Billing/Cost Explorer, alertas presupuestarias y alta disponibilidad según objetivos de servicio.

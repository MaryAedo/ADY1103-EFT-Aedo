# Justificación de la arquitectura y costos

**Nombre del estudiante:** Marysabel Aedo Moreno  
**Empresa y rubro (EP1):** Banco Fortis Latam — Rubro: Banco (`--rubro 1`)

---

## 1. Problema que la arquitectura debe resolver

En el incidente de Nivel 1 del post-mortem de referencia, la resolución DNS hacia el proveedor externo de autorizaciones subió de 1–15 ms a 150–400 ms desde el minuto 3, provocando reintentos sin límite, fuga de descriptores de archivo y aumento de hilos hasta el minuto 5. Esto superó el SLO de errores 5xx (≤ 1 %/min, llegando a 35 % en el peak) y el SLO de latencia p95 (≤ 1 s, llegando a 2–5 s) dentro de un SLA de disponibilidad mensual del 99 %, generando una pérdida de **$90.440 USD** por incidente (**$271.320 USD/año** en 3 incidentes).

---

## 2. Herramienta por función

| Función | Herramienta | Indicador de la pauta | Por qué esta herramienta |
|---|---|---|---|
| Métricas de infraestructura | CloudWatch Agent (`SRELab/EC2` para memoria y disco), métrica nativa `AWS/EC2` (`CPUUtilization`) y Prometheus (`localhost:8000`) con consultas PromQL para métricas del proceso | 1, 3, 4 | Separa la telemetría de la instancia EC2 (capturada en CloudWatch) de las métricas internas del proceso/simulador (recolectadas cada 15 s por Prometheus con retención de 15 días), permitiendo detectar fugas de descriptores, hilos y latencia DNS antes de que colapse la API. |
| Visualización técnica y de negocio | Grafana (`v10.0.3` en `:3000`) | 13 | Centraliza en un mismo motor visual Prometheus y CloudWatch, permitiendo adaptar el lenguaje (técnico en Infraestructura; ejecutivo en Negocio y Costos/Pérdidas) y aplicar semaforización por umbral según el SLO. |
| Logs de la aplicación | CloudWatch Agent (`agente.json`) y CloudWatch Logs (`/sre-lab/transacciones`) | 6, 14 | Envía de forma continua los eventos JSON de `sre_transactions.log` (con `level`, `endpoint`, `status_code` y `duration_ms`) hacia un grupo de logs centralizado con retención de 7 días y consulta mediante Logs Insights. |
| Métrica personalizada desde logs | Filtro métrico de CloudWatch (`errores-5xx-eft` -> `EventosIncidente` en `SRELab/Incidente`) | 6, 7, 14 | Transforma eventos con `"level": "ERROR"` en una serie numérica por minuto (`Sum`, periodo 60 s) sin modificar el código del simulador, habilitando alertas automatizadas y trazabilidad desde el log hasta la notificación. |
| Alarma y notificación | CloudWatch Alarms (`alarma-errores-incidente-eft`) y Amazon SNS (`Alertas-Criticas-SRE`) | 7, 10 | Evalúa por minuto si los errores superan el umbral del SLO y despacha una notificación inmediata por correo al equipo de soporte, reduciendo el tiempo de detección (hoy en el minuto 7 tras reclamos de clientes). |
| Costos | Telemetría simulada (`inyector_telemetria_finops.py`) publicada en CloudWatch (`FinOpsLab/Costos`, `UnblendedCost`) | 9, 15, 16 | Permite analizar el gasto por hora (`USD/h`) y acumulados en 13 días por `Rubro`, `Environment`, `Service` y `Region`, compensando la ausencia de acceso a Billing/Cost Explorer en el entorno de laboratorio (`labrole`). |
| Atribución de gastos | Etiquetas (tags) de AWS (`Project=ADY1103-EFT`, `Rubro=Banco`, `Environment=Produccion`, `Owner=Marysabel-Aedo`) | 8 | Estandariza la categorización de recursos desplegados en AWS para auditoría y control operativo; se declara que el rol `labrole` no permite activar etiquetas de asignación de costos en Billing ni etiquetar filtros métricos. |
| Control de presupuesto de costos | Alarma de CloudWatch sobre `UnblendedCost` (`alarma-costo-eft`, periodo `86400` s) | 9, 16 | Vigila el gasto diario simulado frente al presupuesto diario (`presupuesto mensual ÷ 30`) y dispara notificación SNS si se excede el margen definido. |

---

## 3. Umbrales de alerta

| Indicador | SLO o SLA de la EP1 | Umbral elegido | Justificación | Dónde se alerta (Grafana / CloudWatch) |
|---|---|---|---|---|
| Errores 5xx (alarma de CloudWatch, paso 8) | SLA 99 % mensual; SLO 5xx ≤ 1 %/min | `>= 12` eventos `ERROR` por minuto (`Sum`, periodo `60` s, 1 de 1 punto) | Con 20 RPS (1.200 req/min), el régimen normal de 0,5 % genera ~6 `ERROR`/min; el 1 % del SLO equivale a 12 `ERROR`/min (y durante el incidente llega cerca del 35 %). Queda por encima de la línea base y protege el SLO de 1 %. | CloudWatch Alarm (`alarma-errores-incidente-eft` -> SNS) |
| Errores 5xx (alerta de Grafana, paso 12) | SLO 5xx ≤ 1 %/min | `> 0.01` (1 % de tasa de errores 5xx, `Last`, intervalo `1m`, pendiente `2m`) | La línea base normal es ~0,5 % (`0.005`), por lo que 1 % (`0.01`) respeta el SLO sin dispararse en operación sana, y el periodo pendiente de `2m` evita falsos positivos por picos aislados. | Grafana Alerting (regla en estado `Firing` durante el incidente) |
| Presupuesto diario de costo (alarma, paso 15) | Sostenibilidad financiera / control OpEx (SLA 99 % sin sobreconsumo) | `Presupuesto mensual ÷ 30` USD/día (`Sum`, periodo `86400` s, `> threshold`) | Acota el gasto diario del servicio seleccionado en `FinOpsLab/Costos` (`Produccion`) a partir del costo mensual proyectado y sus supuestos, alertando desviaciones diarias antes de comprometer el presupuesto mensual. | CloudWatch Alarm (`alarma-costo-eft` -> SNS) |

---

## 4. Costos y relación costo-beneficio

- **Costo mensual estimado del entorno de observabilidad:** *[Completar con el cálculo de `t3.small` + CloudWatch Logs/métricas/alarmas + SNS según región y supuestos del Paso 15.4; p. ej., ~15–25 USD/mes según horas encendidas y volumen de logs/métricas]*
- **Supuestos del cálculo:** Instancia EC2 `t3.small` (20 GiB gp3), CloudWatch Logs (`/sre-lab/transacciones`, retención 7 días), métricas personalizadas (`SRELab/EC2`, `SRELab/BusinessAPI`, `SRELab/Incidente`, `FinOpsLab/Costos`), alarmas CloudWatch y notificaciones SNS; precios públicos de AWS consultados a la fecha de entrega (los datos de `FinOpsLab/Costos` son simulados por el inyector).
- **Dimensiones de costo (tiempo, producto y región) y su relación con el desempeño:** La telemetría agrupa registros por marca de tiempo (hora), `Service` (producto) y `Region`, además de `Rubro` y `Environment`. Como mecanismo (no correlación medida en los datos históricos), si la latencia DNS o los errores aumentan y obligan a escalar instancias o reintentar peticiones, sube el consumo de cómputo/red/API; la anomalía del inyector (factor `4.0` en `Desarrollo` / `EC2` durante 5 horas) se identifica graficando cada serie de `UnblendedCost` a periodo de 1 hora en un rango de 2 semanas.
- **Pérdidas registradas en el post-mortem (Banco):** **$90.440 USD** por incidente ($81.000 USD por 1.800 transacciones no completadas × $45 USD de ticket promedio + $8.000 USD de penalidades SLA + $1.440 USD por 6 horas de recuperación con 4 personas a $60 USD/h).
- **Proyección para el mismo período:** Con **3 incidentes al año** (sección 6 del post-mortem), la pérdida anual estimada es **$271.320 USD/año** ($90.440 USD × 3), equivalentes a **$22.610 USD/mes** promedio anualizado.
- **Medida de optimización propuesta y ahorro mensual estimado:** **Propuesta** de apagar/reducir recursos de cómputo en `Desarrollo` fuera del horario laboral (lunes a viernes 08:00–19:00 hora de Chile, donde el modelo de costos aplica un factor `0.35` fuera de jornada) y ajustar retención/tamaño según uso real; se estima un ahorro mensual sobre el gasto de desarrollo/observabilidad no productivo (sin afirmar que esté automatizado en el lab).
- **Conclusión del análisis costo-beneficio:** Frente a una pérdida de **$90.440 USD** por evento (**$271.320 USD/año** en 3 incidentes), el costo mensual de mantener el stack de observabilidad es marginal; detectar el incidente en el minuto 3–5 en vez de esperar reclamos de clientes en el minuto 7 permite acelerar la contención y proteger un alto porcentaje de esa pérdida anual evitable (supuesto principal: detección temprana efectiva y acción oportuna del equipo).

---

## 5. Limitaciones y riesgos

| Limitación o riesgo | Impacto en el monitoreo | Probabilidad (baja, media, alta) | Mitigación o declaración |
|---|---|---|---|
| Sin acceso a Billing ni Cost Explorer (rol `labrole`) | No se puede consultar facturación real de la cuenta ni activar etiquetas de asignación de costos en Billing o AWS Budgets. | Alta | Se declara explícitamente en el informe y justificación; se usa `inyector_telemetria_finops.py` (`FinOpsLab/Costos`), precios públicos AWS y alarmas CloudWatch sobre `UnblendedCost`. |
| Costos simulados por el inyector, no facturación real | Los montos de `FinOpsLab/Costos` y las mermas del simulador no representan dinero real facturado ni pérdidas reales. | Alta | Se fundamentan los cálculos de impacto en la tabla de la sección 5 del post-mortem ($90.440 USD) y se declara el carácter simulado del inyector. |
| Residuo de ventanas `rate[5m]` al reiniciar el simulador | Reiniciar antes de 5 minutos tras el fin del incidente anterior puede mezclar tasas previas en Prometheus. | Media | Respetar la regla de los 5 minutos tras el minuto 13 antes de reiniciar el simulador para mediciones limpias. |

---

## 6. Conclusión

La arquitectura detecta de forma temprana las señales de degradación de infraestructura (aumento de tiempo de resolución DNS, descriptores de archivo abiertos e hilos activos) y el cruce de errores 5xx y latencia en tiempo real antes de que el impacto se agrave. Esto permite a la gerencia decidir inversiones preventivas en resiliencia y control de reintentos respaldadas por una relación costo-beneficio favorable frente a los **$90.440 USD** por incidente (**$271.320 USD/año**). Cambiaría este diseño si el entorno pasara a producción real con múltiples clústeres/cuentas AWS y acceso completo a Billing/Cost Explorer, momento en que se incorporaría AWS Budgets, retención centralizada de mayor plazo y alta disponibilidad multi-nodo para Prometheus y Grafana.

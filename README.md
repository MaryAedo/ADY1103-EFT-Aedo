# Informe Técnico Ejecutivo — Observabilidad y FinOps · Banco Fortis Latam

**Estudiante:** Marysabel Aedo Moreno  
**Asignatura:** Monitoreo y Observabilidad (`ADY1103`) — Evaluación Final Transversal (EFT)  
**Empresa / Rubro:** Banco Fortis Latam (`--rubro 1` · `Banco`)

**Región de AWS:** `us-east-1`

---

## 1. Declaración de uso de IA

- **Herramienta utilizada:** Gemini (asistente de IA).
- **Propósito específico:** Apoyo en la revisión de la pauta y guía de la EFT, estructuración del informe técnico, comentarios línea por línea de configuraciones, diseño del diagrama en XML para `draw.io`, validación de cálculos y preparación del guion/estructura del video ejecutivo.
- **Prompts utilizados:**
  1. *"Ayúdame a estructurar el informe técnico y la justificación de arquitectura de la EFT para Banco Fortis Latam (rubro Banco) según la pauta y el post-mortem."*
  2. *"Comenta línea por línea `docker-compose.yml` y `prometheus.yml` explicando la lógica técnica de cada parámetro y cómo documentar `file_amazon-cloudwatch-agent.json`."*
  3. *"Genera el XML para `draw.io` de la arquitectura integral de observabilidad y FinOps y revisa los cálculos de SLA/SLO, umbrales y pérdidas del post-mortem."*

---

## 2. Introducción

**Banco Fortis Latam** opera servicios transaccionales críticos del rubro bancario (`Banco`, `--rubro 1`), incluyendo endpoints como `/api/login` y `/api/transfer`, donde la continuidad operativa y la baja latencia son esenciales para evitar fallos en operaciones financieras y reclamos de clientes. La solución integra telemetría de infraestructura del host y del proceso, logs estructurados de transacciones, métricas de negocio y análisis financiero FinOps.

---

## 3. Planteamiento del problema

Según los antecedentes del post-mortem y la simulación del caso EFT, el incidente de Nivel 1 ocurrió en una ventana de 8 minutos (con rampa de subida de 2 minutos desde el minuto 3 hasta el peak en el minuto 5, y recuperación desde el minuto 11 al 13):

- **Causa raíz:** Resolución DNS hacia el proveedor externo de autorizaciones elevada de `1–15 ms` a `150–400 ms` desde el minuto 3, provocando reintentos sin límite, acumulación de descriptores de archivo y aumento de hilos hasta agotar recursos del proceso.
- **SLA y SLO afectados:**
  - **SLA de disponibilidad mensual (99 %):** el incidente consumió presupuesto de error mensual.
  - **SLO de respuestas 5xx (≤ 1 % por minuto):** superado desde el minuto 3 al 13, alcanzando cerca del **35 %** de respuestas 5xx en el peak.
  - **SLO de latencia p95 (≤ 1 s):** superado; la mitad de las peticiones lentas se ubicó entre `2` y `5 s` en el peak.
- **Impacto económico (rubro Banco):** **$90.440 USD** por incidente (`1.800` transacciones no completadas × `$45 USD` de ticket promedio = `$81.000 USD` + `$8.000 USD` en penalidades SLA + `6 horas × 4 personas × $60 USD/h` = `$1.440 USD` de recuperación), lo que equivale a **$271.320 USD/año** proyectando **3 incidentes anuales**.

---

## 4. Objetivos de la observabilidad

1. Detectar señales de infraestructura y aplicación, como uso de CPU, hilos activos, conexiones de base de datos y latencia, antes de que degraden el negocio.
2. Monitorear en tiempo real los indicadores de errores 5xx y latencia mediante dashboards; la alarma y notificación automatizada evidenciada corresponde a CPU de EC2 mediante CloudWatch + SNS.
3. Documentar la trazabilidad disponible desde la simulación del incidente hasta la alarma de CPU y la notificación SNS, distinguiéndola de los pasos que no están evidenciados.
4. Evaluar costos y justificar la relación costo-beneficio de la observabilidad frente a las pérdidas del post-mortem, proponiendo optimizaciones FinOps.

---

## 5. Desarrollo de la solución

### Arquitectura integral

![Arquitectura Integral](evidencias/Arqui_ET_Monitoreo.drawio.png)

La API Python ejecutada en la instancia EC2 (`t3.small`, Ubuntu 24.04, `LabInstanceProfile`) de `us-east-1` expone métricas en `http://127.0.0.1:5000/metrics`. Prometheus (`v2.45.0` en `:9090`, `network_mode: host`, retención `15d`) las recolecta junto con sus propias métricas. La configuración de CloudWatch Agent en [file_amazon-cloudwatch-agent.json](file_amazon-cloudwatch-agent.json) especifica métricas de memoria/disco y el log `transactions.log` para el grupo `/sre-lab/transacciones`; su recepción efectiva no está acreditada por las capturas disponibles. Grafana (`10.0.3` en `:3000`) presenta los dashboards de infraestructura, negocio y costos/pérdidas. El código de la API/simulador y un inyector de costos no están incluidos en este repositorio; las capturas de costos son evidencia del dashboard del caso, no de una factura de AWS.

### 6.1 Métricas de infraestructura

- **Instancia EC2:** CPU nativa desde `AWS/EC2` (`CPUUtilization`, dimensión `InstanceId`) y memoria (`mem_used_percent`) y disco raíz (`disk_used_percent`, `path="/"`) desde `SRELab/EC2` vía CloudWatch Agent (`intervalo: 60s`).
- **Proceso / API:** Las capturas muestran `api_active_threads`, `db_connection_pool_active`, `kafka_consumer_group_lag`, `api_system_state`, `http_requests_total`, `http_request_duration_seconds_bucket`, `business_transactions_total` y `business_kpi_value` en `localhost:5000/metrics`.
- **Consultas PromQL visibles en las capturas:**
  1. Tasa de solicitudes por endpoint: `sum by (endpoint) (rate(http_requests_total[1m]))`
  2. Proporción de respuestas 5xx: `sum(rate(http_requests_total{status_code=~"5.."}[1m])) / sum(rate(http_requests_total[1m]))`
  3. Latencia p95 por endpoint: `histogram_quantile(0.95, sum by (le, endpoint) (rate(http_request_duration_seconds_bucket[1m])))`

**Evidencias Prometheus existentes:** [targets UP](evidencias/prometheus/01_targets_up.png), [tasa por endpoint (gráfico)](evidencias/prometheus/02_promql_rate_endpoints_graph.png), [tasa por endpoint (tabla)](evidencias/prometheus/03_promql_rate_endpoints_table.png), [errores 5xx](evidencias/prometheus/04_promql_errores_5xx_graph.png), [ratio 5xx](evidencias/prometheus/04b_promql_ratio_5xx_graph.png), [latencia p95](evidencias/prometheus/05_promql_latencia_p95.png), [hilos activos](evidencias/prometheus/06_promql_hilos_activos.png) y [transacciones de negocio](evidencias/prometheus/07_promql_transacciones_negocio.png).

### 6.2 Instrumentación y logs

La API ejecutada en EC2 registra transacciones como JSON en `transactions.log`; las capturas muestran campos como `timestamp`, `client_id`, `transaction_id`, `endpoint`, `business_data`, `status_code`, `message`, `latency_ms` y `stacktrace`. La ruta configurada para el CloudWatch Agent es `/home/ubuntu/curso-ady1103/transactions.log`; el destino es `/sre-lab/transacciones` con retención de 7 días. La carpeta actual solo contiene capturas de simulación/recuperación en terminal, no capturas de CloudWatch Logs ni de un filtro métrico; por eso no se declara ese filtro como implementado.

**Tabla de claves de `file_amazon-cloudwatch-agent.json`:**

| Clave | Valor configurado | Función / lógica |
|---|---|---|
| `agent.metrics_collection_interval` | `60` | Recolecta métricas del agente cada 60 segundos. |
| `agent.run_as_user` | `"root"` | Permite leer logs y métricas del sistema sin restricciones de permisos. |
| `metrics.namespace` | `"SRELab/EC2"` | Agrupa las métricas de la instancia EC2 en CloudWatch. |
| `metrics.append_dimensions.InstanceId` | `"${aws:InstanceId}"` | Agrega automáticamente el ID de la instancia a cada métrica. |
| `metrics.metrics_collected.mem.measurement` | `["mem_used_percent"]` | Mide el porcentaje de memoria utilizada. |
| `metrics.metrics_collected.disk.measurement` | `["used_percent"]` | Mide el porcentaje de uso de disco en `resources: ["/"]`. |
| `logs.logs_collected.files.collect_list[0].file_path` | `/home/ubuntu/curso-ady1103/transactions.log` | Archivo JSON generado por la API en EC2. |
| `logs.logs_collected.files.collect_list[0].log_group_name` | `"/sre-lab/transacciones"` | Grupo de destino en CloudWatch Logs. |
| `logs.logs_collected.files.collect_list[0].log_stream_name` | `"{instance_id}"` | Identifica el stream por instancia EC2. |
| `logs.logs_collected.files.collect_list[0].retention_in_days` | `7` | Retiene los logs 7 días para equilibrar auditoría y costo. |

### 6.3 Alarmas, notificaciones y umbrales

- **Alarma mostrada en la consola:** `Alarma-Critica-SEV1-Banco-Fortis`, namespace `AWS/EC2`, métrica `CPUUtilization`, detalle de condición `> 70` durante 1 datapoint en 5 minutos (1 de 1). La captura del correo de SNS informa un umbral de `0.1`, por lo que existe una discrepancia entre las evidencias y debe verificarse la configuración activa antes de considerar el umbral confirmado. Las capturas muestran estados `Insufficient data` e `In alarm` en momentos distintos.
- **Notificación:** la alarma está asociada al tópico SNS `alerta-sev1-banco-fortis`; hay una captura del tópico/suscripción y otra del correo de notificación. La dirección del suscriptor se ocultó en la imagen por privacidad.
- **SLO de negocio:** el tablero Prometheus permite observar la tasa de errores 5xx frente al objetivo de `≤ 1 %/min`; no hay en el repositorio una captura que demuestre una regla de alerta de Grafana ni una alarma CloudWatch basada en errores 5xx. No se declaran configuradas.

**Evidencias de alertas existentes:** [tópico y suscripción SNS](evidencias/alertas/01_sns_topic_suscripcion.png), [configuración de alarma](evidencias/alertas/02_alarma_configurada.png), [alarma en estado ALARM](evidencias/alertas/02b_alarma_disparada.png) y [correo de SNS](evidencias/alertas/03_notificacion_email_sns.png).

### 6.4 Estrategia FinOps

- **Etiquetado:** la captura de EC2 muestra las etiquetas `Project=ADY1103-EFT`, `Rubro=Banco`, `Environment=Produccion` y `Owner=Marysabel-Aedo` en la región `us-east-1`.
- **Costos y limitaciones:** el dashboard existente muestra exposición a pérdidas por transacciones fallidas y montos de negocio en CLP; no muestra una serie `UnblendedCost`. El repositorio no incluye el inyector FinOps ni evidencia de alarmas de presupuesto. En AWS Learner Lab, el rol `labrole` no permite consultar Billing ni Cost Explorer; por tanto, no se presenta la telemetría del caso como facturación real.
- **Plantilla de costo teórico mensual en `us-east-1`:** completar la plantilla de la sección 4 de [justificacion-arquitectura.md](justificacion-arquitectura.md) usando precios públicos, 730 horas EC2 `t3.small`, 20 GiB gp3, volumen/retención de logs, métricas activas, alarma y notificaciones SNS. Los resultados son estimaciones, no cargos observados.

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

- **Cálculo y contraste con el impacto:** Pérdida del post-mortem del rubro Banco: **$90.440 USD por incidente** y **$271.320 USD/año** para 3 incidentes. La pérdida promedio proyectada equivale a `$271.320 ÷ 12 = $22.610 USD/mes`; el costo anual estimado del stack es `C_obs × 12 = $______ USD/año`. Completar la razón `C_obs ÷ $22.610` y contrastarla con el impacto; esta comparación no implica que la arquitectura evite por sí sola todas las pérdidas.
- **Limitación de datos:** el rol `labrole` no permite acceder a Billing ni Cost Explorer; por ello, `C_obs` es una estimación teórica basada en precios públicos y supuestos. El inyector de costos no está incluido en el repositorio y cualquier dato producido por él es simulado, no facturación real.
- **Optimización propuesta:** apagar/reducir recursos de cómputo en `Desarrollo` fuera del horario laboral y ajustar retención/tamaño según el uso. No se afirma que la automatización esté desplegada en el laboratorio.

**Evidencias de costos existentes:** [dashboard de costos y pérdidas](evidencias/dashboards/03_dashboard_costos_perdidas.png), [impacto durante el incidente](evidencias/dashboards/04c_incidente_sev1_costos_perdidas.png) y [etiquetas de la instancia EC2](evidencias/costos/01_tags_instancia_ec2.png). No hay capturas de un dashboard `UnblendedCost` o de una anomalía FinOps.

### 6.5 Evidencias dinámicas

- **Grafana — Infraestructura:** [captura superior](evidencias/dashboards/01a_dashboard_infraestructura_top.png), [captura inferior](evidencias/dashboards/01b_dashboard_infraestructura_bottom.png) e [incidente SEV-1](evidencias/dashboards/04a_incidente_sev1_infraestructura.png).
- **Grafana — Negocio:** [captura superior](evidencias/dashboards/02a_dashboard_negocio_top.png), [captura inferior](evidencias/dashboards/02b_dashboard_negocio_bottom.png) e [incidente SEV-1](evidencias/dashboards/04b_incidente_sev1_negocio.png).
- **Grafana — Costos y Pérdidas:** [dashboard](evidencias/dashboards/03_dashboard_costos_perdidas.png) e [incidente SEV-1](evidencias/dashboards/04c_incidente_sev1_costos_perdidas.png).
- **GIFs:** no hay GIFs en `evidencias/dashboards/`; las evidencias disponibles son PNG.

### 6.6 Requisitos mínimos de los dashboards

Cada dashboard incluye al menos 3 paneles con visualizaciones variadas, títulos, ejes etiquetados, unidades y colores por umbral según el SLO (jerga técnica en Infraestructura; lenguaje ejecutivo en Negocio y Costos/Pérdidas).

### 6.7 Justificación de la arquitectura

Ver detalle completo en [justificacion-arquitectura.md](justificacion-arquitectura.md). Las evidencias permiten relacionar señales de aplicación (hilos activos, solicitudes, latencia y respuestas 5xx) con los dashboards del caso. No demuestran una correlación temporal con el costo AWS ni una serie `UnblendedCost`; el impacto del post-mortem es **$90.440 USD por incidente** y **$271.320 USD/año** para tres incidentes.

### Trazabilidad de la simulación

Las evidencias actuales cubren la activación del incidente y su recuperación en terminal: [simulación SEV-1](evidencias/trazabilidad/01_simulacion_sev1_terminal.png) y [recuperación SEV-1](evidencias/trazabilidad/02_recuperacion_sev1_terminal.png). No hay capturas de los pasos intermedios de CloudWatch Logs o filtros métricos en `evidencias/trazabilidad/`.

---

## 7. Conclusiones

Prometheus y Grafana aportan visibilidad de las métricas de aplicación y los dashboards del caso; CloudWatch Agent configura recolección de memoria/disco y logs, y CloudWatch Alarm con SNS aporta notificación de CPU elevada. Las evidencias disponibles no acreditan la recepción de logs en CloudWatch, reglas de alerta de Grafana ni métricas/alarmas de costos. Frente al impacto de **$90.440 USD** por incidente (**$271.320 USD/año** en tres incidentes), la plantilla de costos permite comparar el costo teórico del monitoreo con la pérdida, sin presentar estimaciones como cargos reales.

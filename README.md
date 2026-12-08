# Informe Técnico Ejecutivo — Observabilidad y FinOps · Banco Fortis Latam

**Estudiante:** Marysabel Aedo Moreno  
**Asignatura:** Monitoreo y Observabilidad (`ADY1103`) — Evaluación Final Transversal (EFT)  
**Empresa / Rubro:** Banco Fortis Latam (`--rubro 1` · `Banco`)

---

## 1. Declaración de uso de IA

- **Herramienta utilizada:** Gemini (asistente de IA).
- **Propósito específico:** Apoyo en la revisión de la pauta y guía de la EFT, estructuración del informe técnico, comentarios línea por línea de configuraciones, diseño del diagrama en XML para `draw.io`, validación de cálculos y preparación del guion/estructura del video ejecutivo.
- **Prompts utilizados:**
  1. *"Ayúdame a estructurar el informe técnico y la justificación de arquitectura de la EFT para Banco Fortis Latam (rubro Banco) según la pauta y el post-mortem."*
  2. *"Comenta línea por línea `docker-compose.yml` y `prometheus.yml` explicando la lógica técnica de cada parámetro y cómo documentar `agente.json`."*
  3. *"Genera el XML para `draw.io` de la arquitectura integral de observabilidad y FinOps y revisa los cálculos de SLA/SLO, umbrales y pérdidas del post-mortem."*

---

## 2. Introducción

**Banco Fortis Latam** opera servicios transaccionales críticos del rubro bancario (`Banco`, `--rubro 1`), incluyendo endpoints como `/api/login` y `/api/transfer`, donde la continuidad operativa y la baja latencia son esenciales para evitar fallos en operaciones financieras y reclamos de clientes. La solución integra telemetría de infraestructura del host y del proceso, logs estructurados de transacciones, métricas de negocio y análisis financiero FinOps.

---

## 3. Planteamiento del problema

Según el post-mortem de referencia (`post-mortem-eft.md`) y el escenario simulado (`escenario_eft.json`), el incidente de Nivel 1 ocurrió en una ventana de 8 minutos (con rampa de subida de 2 minutos desde el minuto 3 hasta el peak en el minuto 5, y recuperación desde el minuto 11 al 13):

- **Causa raíz:** Resolución DNS hacia el proveedor externo de autorizaciones elevada de `1–15 ms` a `150–400 ms` desde el minuto 3, provocando reintentos sin límite, acumulación de descriptores de archivo y aumento de hilos hasta agotar recursos del proceso.
- **SLA y SLO afectados:**
  - **SLA de disponibilidad mensual (99 %):** el incidente consumió presupuesto de error mensual.
  - **SLO de respuestas 5xx (≤ 1 % por minuto):** superado desde el minuto 3 al 13, alcanzando cerca del **35 %** de respuestas 5xx en el peak.
  - **SLO de latencia p95 (≤ 1 s):** superado; la mitad de las peticiones lentas se ubicó entre `2` y `5 s` en el peak.
- **Impacto económico (rubro Banco):** **$90.440 USD** por incidente (`1.800` transacciones no completadas × `$45 USD` de ticket promedio = `$81.000 USD` + `$8.000 USD` en penalidades SLA + `6 horas × 4 personas × $60 USD/h` = `$1.440 USD` de recuperación), lo que equivale a **$271.320 USD/año** proyectando **3 incidentes anuales**.

---

## 4. Objetivos de la observabilidad

1. Detectar de forma temprana las señales de infraestructura del proceso (descriptores de archivo, hilos, DNS y CPU) antes de que degraden el negocio.
2. Monitorear en tiempo real el cumplimiento del SLO de errores 5xx y latencia mediante dashboards con semaforización y alertas automatizadas (CloudWatch + SNS y Grafana).
3. Establecer trazabilidad completa desde el log transaccional (`sre_transactions.log`) hasta la alarma y notificación.
4. Evaluar costos y justificar la relación costo-beneficio de la observabilidad frente a las pérdidas del post-mortem, proponiendo optimizaciones FinOps.

---

## 5. Desarrollo de la solución

### Arquitectura integral

![Arquitectura Integral](evidencias/Arqui_ET_Monitoreo.drawio.png)

El simulador (`simulador_incidente_eft.py` con `escenario_eft.json`) corre en la instancia EC2 (`t3.small`, Ubuntu 24.04, `LabInstanceProfile`) y genera en un solo proceso: (1) métricas en `http://127.0.0.1:8000/metrics` recolectadas cada `15s` por Prometheus (`v2.45.0` en `:9090`, con `network_mode: host` y retención `15d`); (2) logs JSON en `sre_transactions.log` enviados cada `60s` por CloudWatch Agent (`agente.json`) al grupo `/sre-lab/transacciones`; y (3) métricas por minuto en `SRELab/BusinessAPI` con `--cloudwatch`. En paralelo, `inyector_telemetria_finops.py` publica 13 días de telemetría histórica de costos (`UnblendedCost`) en `FinOpsLab/Costos`. Grafana (`10.0.3` en `:3000`) consume Prometheus y CloudWatch para visualizar los tres dashboards y evaluar la alerta visual.

### 6.1 Métricas de infraestructura

- **Instancia EC2:** CPU nativa desde `AWS/EC2` (`CPUUtilization`, dimensión `InstanceId`) y memoria (`mem_used_percent`) y disco raíz (`disk_used_percent`, `path="/"`) desde `SRELab/EC2` vía CloudWatch Agent (`intervalo: 60s`).
- **Proceso / Simulador:** Prometheus extrae `process_fds_open`, `process_threads`, `network_dns_resolution_ms`, `process_cpu_usage_percent`, `http_request_duration_seconds_bucket` y `http_requests_total` desde `localhost:8000/metrics`.
- **Consultas PromQL (con agregaciones y ventanas `>= 1m`):**
  1. Descriptores de archivo abiertos: `max by (rubro) (max_over_time(process_fds_open[5m]))`
  2. Latencia p95 por endpoint: `histogram_quantile(0.95, sum by (le, endpoint) (rate(http_request_duration_seconds_bucket[5m])))`
  3. Tasa de errores 5xx por rubro: `sum by (rubro) (rate(http_requests_total{status_code=~"5.."}[5m])) / sum by (rubro) (rate(http_requests_total[5m]))`

*(Evidencias en `evidencias/prometheus/`)*

### 6.2 Instrumentación y logs

El simulador escribe en `sre_transactions.log` un JSON por transacción (`timestamp`, `level`, `message`, `trx_id`, `client_id`, `rubro`, `endpoint`, `status_code`, `duration_ms`, `business_data`) y expone métricas de negocio (`business_transactions_total` en Prometheus y `TransaccionesIntentadas`, `TransaccionesExitosas`, `Mermas`, `ApiLatency`, `ApiErrors`, `ApiAvailability` en `SRELab/BusinessAPI`). El CloudWatch Agent envía el log a `/sre-lab/transacciones` (retención 7 días). El filtro métrico `errores-5xx-eft` (`{ $.level = "ERROR" }`) genera la métrica `EventosIncidente` en `SRELab/Incidente`.

**Tabla de claves de `agente.json`:**

| Clave | Valor configurado | Función / lógica |
|---|---|---|
| `agent.metrics_collection_interval` | `60` | Recolecta métricas del agente cada 60 segundos. |
| `agent.run_as_user` | `"root"` | Permite leer logs y métricas del sistema sin restricciones de permisos. |
| `metrics.namespace` | `"SRELab/EC2"` | Agrupa las métricas de la instancia EC2 en CloudWatch. |
| `metrics.append_dimensions.InstanceId` | `"${aws:InstanceId}"` | Agrega automáticamente el ID de la instancia a cada métrica. |
| `metrics.metrics_collected.mem.measurement` | `["mem_used_percent"]` | Mide el porcentaje de memoria utilizada. |
| `metrics.metrics_collected.disk.measurement` | `["used_percent"]` | Mide el porcentaje de uso de disco en `resources: ["/"]`. |
| `logs.logs_collected.files.collect_list[0].file_path` | Ruta absoluta a `sre_transactions.log` | Archivo de logs JSON generado por el simulador. |
| `logs.logs_collected.files.collect_list[0].log_group_name` | `"/sre-lab/transacciones"` | Grupo de destino en CloudWatch Logs. |
| `logs.logs_collected.files.collect_list[0].log_stream_name` | `"{instance_id}"` | Identifica el stream por instancia EC2. |
| `logs.logs_collected.files.collect_list[0].retention_in_days` | `7` | Retiene los logs 7 días para equilibrar auditoría y costo. |

### 6.3 Alarmas, notificaciones y umbrales

- **Diferencia entre métrica, umbral y SLO:** La *métrica* es la medición continua (p. ej., `EventosIncidente` o tasa de 5xx); el *SLO* es el objetivo de servicio (≤ 1 % de errores 5xx/min dentro de un SLA mensual del 99 %); el *umbral* es el valor límite que dispara la alerta para proteger el SLO antes de que se agote el error budget.
- **Alarma de CloudWatch (`alarma-errores-incidente-eft`):** Sobre `SRELab/Incidente` -> `EventosIncidente`, `Sum`, periodo `60` s, evaluación `1`, umbral `>= 12` eventos/min (1 % de 1.200 req/min a 20 RPS, por encima de la línea base de ~6 eventos/min al 0,5 %), `notBreaching`, notificando al tópico SNS `Alertas-Criticas-SRE`.
- **Alerta visual de Grafana:** Sobre la consulta de tasa 5xx, función `Last`, umbral `> 0.01` (1 %), intervalo `1m` y periodo pendiente `2m` para evitar falsos disparos por un solo pico.

*(Capturas en `evidencias/alertas/`)*

### 6.4 Estrategia FinOps

- **Etiquetado:** Se aplican las etiquetas `Project=ADY1103-EFT`, `Rubro=Banco`, `Environment=Produccion` y `Owner=Marysabel-Aedo` a los recursos AWS desplegados. El rol `labrole` no permite consultar Billing, Cost Explorer ni AWS Budgets ni activar etiquetas de asignación de costos en Billing, y los filtros métricos no admiten etiquetas; se declara y se utiliza `inyector_telemetria_finops.py` (`FinOpsLab/Costos`) y precios públicos de AWS.
- **Dimensiones y anomalía:** Agrupa por marca horaria (hora), `Service` (producto), `Region`, `Rubro` y `Environment`. En `Banco`, la telemetría histórica incluye una anomalía de factor `4.0` durante `5` horas en `Desarrollo` / `EC2`, detectable graficando cada serie de `UnblendedCost` a periodo de 1 hora en un rango de 2 semanas. Como mecanismo, el aumento de latencia DNS o errores puede obligar a escalar o reintentar y elevar el costo, sin afirmarse como correlación medida en la serie histórica.
- **Alarma de costo (`alarma-costo-eft`):** Sobre `FinOpsLab/Costos` -> `UnblendedCost`, `Sum`, periodo `86400` s (1 día), umbral diario igual a `presupuesto mensual ÷ 30` en USD.
- **Costo teórico, proyección y optimización:** Frente a **$90.440 USD** por incidente (**$271.320 USD/año** en 3 incidentes), el costo mensual estimado del entorno (`t3.small` + CloudWatch + SNS, según precios públicos consultados y supuestos de uso) es bajo en comparación; se **propone** apagar o reducir servicios de cómputo en `Desarrollo` fuera del horario laboral (coherente con el factor `0.35` fuera de jornada del modelo) para estimar ahorro mensual.

*(Capturas en `evidencias/costos/`)*

### 6.5 Evidencias dinámicas

- **Grafana — Infraestructura:** `[COMPLETAR: enlace/nombre de GIF/video en evidencias/dashboards/]`
- **Grafana — Negocio:** `[COMPLETAR: enlace/nombre de GIF/video en evidencias/dashboards/]`
- **Grafana — Costos y Pérdidas:** `[COMPLETAR: enlace/nombre de GIF/video en evidencias/dashboards/]`
- **CloudWatch — Dashboard unificado:** `[COMPLETAR: enlace/nombre de GIF/video en evidencias/dashboards/]`

### 6.6 Requisitos mínimos de los dashboards

Cada dashboard incluye al menos 3 paneles con visualizaciones variadas, títulos, ejes etiquetados, unidades y colores por umbral según el SLO (jerga técnica en Infraestructura; lenguaje ejecutivo en Negocio y Costos/Pérdidas).

### 6.7 Justificación de la arquitectura

Ver detalle completo en `justificacion-arquitectura.md`. En correlación entre capas, los indicadores de infraestructura del proceso (DNS, descriptores, hilos, CPU) cambian primero, impactan la aplicación (latencia p95 y errores 5xx) y se vinculan con los costos operativos (`UnblendedCost`) y el impacto económico del post-mortem ($90.440 USD/incidente), permitiendo priorizar remediación preventiva y control presupuestario.

### Trazabilidad de la métrica personalizada (6 capturas en `evidencias/trazabilidad/`)

1. **`01`:** Evento `ERROR` en `sre_transactions.log` visible en CloudWatch Logs — `[COMPLETAR: explicación de qué ocurre y por qué]`.
2. **`02`:** Grupo `/sre-lab/transacciones` recibiendo eventos desde CloudWatch Agent — `[COMPLETAR: explicación]`.
3. **`03`:** Filtro métrico `errores-5xx-eft` con su patrón — `[COMPLETAR: explicación]`.
4. **`04`:** Métrica personalizada `EventosIncidente` graficada durante el incidente — `[COMPLETAR: explicación]`.
5. **`05`:** Alarma `alarma-errores-incidente-eft` en estado `ALARM` — `[COMPLETAR: explicación]`.
6. **`06`:** Correo de notificación SNS recibido — `[COMPLETAR: explicación]`.

---

## 6. Conclusiones

La integración de Prometheus, Grafana, CloudWatch Logs/Agent, alarmas SNS y métricas FinOps permite pasar de una detección reactiva por reclamos de clientes (minuto 7) a una observabilidad temprana de infraestructura, aplicación y costos. Frente a **$90.440 USD** por incidente (**$271.320 USD/año**), el modelo entrega visibilidad accionable y respaldo ejecutivo para invertir en resiliencia y control de costos.

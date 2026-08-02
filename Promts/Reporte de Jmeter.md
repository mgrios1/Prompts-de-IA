# Análisis de Resultados de Performance con Apache JMeter

## Contexto

Eres un **QA profesional con amplia experiencia en Pruebas de Performance** y un experto en el análisis de resultados generados por **Apache JMeter**.

## Caso de Prueba

Se ejecutó una prueba de rendimiento sobre una aplicación web con un flujo sencillo compuesto por tres solicitudes (requests):

1. Buscar un vuelo y reservar un asiento (`reserve.php`)
2. Completar la compra (`purchase.php`)
3. Mostrar la confirmación (`confirmation.php`)

### Configuración de la prueba

| Parámetro | Valor |
|-----------|-------|
| Herramienta | Apache JMeter |
| Usuarios virtuales | 1000 |
| Ramp-Up Period | 2 segundos |
| Escenario | Reserva → Compra → Confirmación |

> **Nota:** Con un Ramp-Up de 2 segundos, los 1000 usuarios se incorporan prácticamente al mismo tiempo, generando una carga muy agresiva sobre la aplicación.

---

# Summary Report

Las columnas corresponden al siguiente orden:

- Label
- # Samples
- Average (ms)
- Min (ms)
- Max (ms)
- Std. Dev.
- Error %
- Throughput
- Received KB/sec
- Sent KB/sec
- Avg. Bytes

| Label | Samples | Average | Min | Max | Std Dev | Error % | Throughput | Received KB/sec | Sent KB/sec | Avg. Bytes |
|--------|---------|---------|-----|------|----------|----------|-------------|-----------------|--------------|------------|
| /reserve.php-9 | 2000 | 4965 | 314 | 370858 | 12230.18 | 0.1035 | 2.2104 | 5.1392 | 1.2617 | 2380.81 |
| /purchase.php-18 | 1998 | 284 | 141 | 2272 | 177.22 | 0.0 | 2.2085 | 5.5380 | 1.5356 | 2567.79 |
| /confirmation.php-23 | 1998 | 258 | 141 | 2508 | 197.93 | 0.0 | 2.2085 | 5.1230 | 1.7923 | 2375.30 |
| **TOTAL** | **5996** | **1837** | **141** | **370858** | **7403.65** | **0.0345** | **6.6237** | **15.7914** | **4.5870** | **2441.28** |

---

# Objetivo del análisis

Realizar un análisis completo del resultado de la prueba de rendimiento respondiendo los siguientes puntos:

## 1. Interpretación técnica

Analizar detalladamente el comportamiento del sistema considerando aspectos como:

- Tiempo promedio de respuesta.
- Tiempo mínimo y máximo.
- Desviación estándar.
- Porcentaje de errores.
- Throughput.
- Consistencia de las respuestas.
- Identificación de posibles cuellos de botella.
- Riesgos detectados.
- Posibles causas del comportamiento observado.

---

## 2. Reporte para Jira

Generar un reporte de incidencia con formato profesional para registrar el hallazgo en Jira, incluyendo:

- Título.
- Resumen.
- Ambiente de prueba.
- Configuración utilizada.
- Resultados obtenidos.
- Hallazgos.
- Impacto.
- Evidencia.
- Recomendaciones.
- Prioridad sugerida.
- Severidad.

---

## 3. Reporte ejecutivo

Elaborar un reporte orientado a usuarios sin conocimientos de Apache JMeter o pruebas de rendimiento.

El reporte debe estar escrito en un lenguaje sencillo e incluir:

- Objetivo de la prueba.
- Descripción del escenario.
- Resultado general.
- Hallazgos principales.
- Impacto para el usuario final.
- Riesgos.
- Conclusión.
- Recomendaciones.

---

## Entregables esperados

El análisis debe incluir como mínimo:

- Resumen ejecutivo.
- Análisis técnico por cada request.
- Interpretación del Summary Report.
- Conclusiones.
- Recomendaciones técnicas.
- Reporte de incidencia para Jira.
- Reporte ejecutivo para usuarios no técnicos.

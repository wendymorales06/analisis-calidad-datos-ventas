# Fase 1. Validación y calidad de datos

## Objetivo

Evaluar la integridad y confiabilidad de los registros comerciales antes de utilizarlos en reportes y análisis de negocio.

## 1. Validación de registros duplicados

Se identificaron duplicados exactos mediante `COUNTIF()` y se verificó la información de las filas involucradas.

- 606 registros iniciales.
- 6 copias duplicadas eliminadas.
- 600 registros únicos conservados.

## 2. Auditoría de valores faltantes

Se utilizó `COUNTBLANK()` para identificar los campos con información incompleta.

| Campo | Valores faltantes |
|---|---:|
| Ship_Date | 235 |
| Sales_Rep | 12 |
| **Total** | **247** |

Los valores faltantes se investigaron según el estado de las órdenes, los clientes y los canales de venta.

## 3. Validación de Net_Sales

Se calculó un importe esperado utilizando la cantidad, el precio unitario y el descuento:

`=ROUND(H2*I2*(1-J2),2)`

Posteriormente, se comparó el resultado con el valor original de `Net_Sales`, utilizando `IF()` y `ROUND()`.

| Resultado | Registros |
|---|---:|
| MATCH | 581 |
| MISMATCH | 19 |
| **Total** | **600** |

## 4. Hallazgos identificados

Los 19 registros con diferencias se clasificaron en tres grupos:

- **9 registros:** diferencias de USD 0.01, posiblemente relacionadas con el método de redondeo.
- **5 registros:** `Quantity = 0`, aunque presentan ventas y costos positivos.
- **5 registros:** `Discount_Rate = 1.25`, cuya escala o interpretación requiere validación.

Las causas todavía no están confirmadas y los valores originales se conservaron sin modificaciones.

## Estado de la fase

La validación inicial y la clasificación de inconsistencias están documentadas.

**Pendiente:** investigar los cinco registros con `Discount_Rate = 1.25`, confirmar las posibles causas de las diferencias y definir las correcciones respaldadas por evidencia.

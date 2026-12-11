# Revisión semanal de la salud de la cuenta Amazon: priorizar con evidencias

Para vendedores y agencias que usan Vendooly con una cuenta de vendedor Amazon autorizada. Revisión de solo lectura, no certificación de cumplimiento ni predicción de suspensión. Los datos dependen del plan, marketplace, permisos y API de Amazon.

## 1. Definir el alcance

> Selecciona mi cuenta de vendedor y marketplace autorizados. Consulta las métricas de salud de la cuenta y los problemas de listings disponibles. Separa indicadores de cuenta de problemas de cada oferta. Indica fuente, fecha, estado y datos ausentes. No modifiques listings, no presentes recursos ni subas documentos.

Usa `get_account_health` y `get_listing_issues` si están disponibles. Contrasta los hallazgos críticos en Seller Central. Un dato ausente no equivale a cero.

## 2. Priorizar tareas

Ejemplos ilustrativos, no resultados de clientes:

| Hallazgo | Evidencia que verificar | Siguiente paso |
| --- | --- | --- |
| Tasa de cancelación señalada | Periodo, denominador y marketplace | Operaciones: investigar causas |
| Problema de política del listing | Código Amazon y SKU/ASIN | Catálogo: revisar el requisito |
| Atributos de cumplimiento ausentes | Tipo de producto, país y requisito | Cumplimiento: verificar documentos |
| Métrica no accesible | Permiso o campo API ausente | Responsable: verificar en Seller Central |

Usa `audit_compliance` o `audit_title_compliance` si están disponibles. Auditar atributos no certifica el cumplimiento legal ni la aceptación de documentos.

## 3. Repetir semanalmente

Registra fecha, alcance, fuente, responsable y evidencia de resolución. No cierres una alerta solo porque desaparezca del informe. Remite inmediatamente los avisos críticos al responsable. Cualquier modificación de listings requiere propuesta separada y aprobación explícita.

Mide problemas confirmados y priorizados, tiempo de revisión y resoluciones verificadas. La lectura sola también puede aportar valor.

[Primera semana](first-week.es.md) · [Precios actuales](https://vendooly.com/pricing.html) · [Wiki](https://vendooly.com/wiki/es/).

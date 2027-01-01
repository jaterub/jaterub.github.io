# EP-X · Cierre de noviembre de 2026

Lúmina Dermofarma es una distribuidora ficticia de productos farmacéuticos y cosméticos. Este cierre permite seguir una devolución hasta el importe mensual y distinguir un gasto operativo de una inversión. Todas las operaciones y referencias se han creado para EP-X. Los importes se expresan en euros sin IVA.

## Qué abrir

| Archivo | Qué comprobar |
|---|---|
| [Ventas](ventas.csv) | La factura V-104 registra 100 unidades. El abono C-104 devuelve cinco al mismo precio unitario. |
| [Contabilidad](contabilidad.csv) | Dos gastos, un alta de inmovilizado y un ajuste con su apunte de origen. Los gastos se reciben con signo positivo. |
| [Cierre esperado](cierre_esperado.csv) | Cinco filas de control para el último día del mes. Cada combinación de fecha, categoría y escenario es única. |
| [Ventas incompletas](ventas_incompletas.csv) | Variante que sustituye a ventas.csv para probar una carga fallida. En la línea 3 faltan las unidades de C-104. |

Las dos entradas usan punto y coma como separador y coma decimal. Las fechas comerciales siguen día/mes/año y las contables usan año-mes-día. La salida financiera usa coma como separador, punto decimal y fecha de cierre en formato año-mes-día.

## Fuentes de referencia

| Fuente | Aportación y límites |
|---|---|
| [Daqing Chen, Online Retail II, UCI](https://doi.org/10.24432/C5CG6D) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | Patrones de facturación por unidades y precio, cancelaciones con prefijo C y presencia de valores ausentes en comercio de artículos de regalo. Las filas de EP-X son independientes. |
| [Office for National Statistics, Pharmaceutical, medical, cosmetic retail time series](https://www.ons.gov.uk/businessindustryandtrade/business/activitysizeandlocation/adhocs/14235pharmaceuticalmedicalcosmeticretailtimeseries) | Referencia sectorial británica con facturación anual en miles de libras entre 2012 y 2021. Se usa solo para contextualizar la actividad. [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/), con las [excepciones de ONS](https://www.ons.gov.uk/help/terms-conditions). |

## Diccionario y conciliación

| Categoría | Cálculo para noviembre | Escenario y resultado |
|---|---|---|
| cifra_negocios_neta | Suma de unidades con signo por precio después de descuentos. V-104 y C-104 suman (100 − 5) × 12. El abono ya lleva el signo. | actual_reportado · 1.140,00 € |
| capex | Suma de altas de inmovilizado capitalizadas en el mes. I-03 entra por su coste positivo. | actual_reportado · 250,00 € |
| oibda | Resultado operativo antes de depreciaciones y amortizaciones. Ventas netas menos coste de ventas y gastos operativos del mes, 1.140 − 600 − 180. La inversión se registra en capex. | actual_reportado · 360,00 € |
| oibda | A-04 revierte para el análisis subyacente 30 € de traslado ya incluidos en G-22. Un ajuste positivo aumenta el indicador. | ajuste · +30,00 € |
| oibda | Reportado más ajustes aplicables, 360 + 30. | actual_subyacente · 390,00 € |

El escenario identifica la base de lectura. Para consultar el OIBDA de noviembre se elige el reportado o el subyacente. El ajuste explica su diferencia. Cada ajuste conserva su motivo y su apunte de origen.

## Criterio de aceptación para la carga

Con ventas.csv y contabilidad.csv se esperan exactamente las cinco filas del cierre de referencia. Al sustituir ventas.csv por ventas_incompletas.csv, el proceso deberá señalar el archivo, la línea 3, C-104 y el campo unidades, detener esa entrega y conservar el último cierre válido. Un valor ausente representa información pendiente y convertirlo en cero elevaría la cifra neta a 1.200,00 €.

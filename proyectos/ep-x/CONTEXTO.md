# EP-X · Check canónico

**Objetivo.** Seguir un cierre mensual de Lúmina Dermofarma, distribuidora ficticia de productos farmacéuticos y cosméticos, desde una petición de actualización hasta una cifra conciliada en Power BI Desktop.

**Destino propuesto en el portfolio:** `proyectos/ep-x/CONTEXTO.md`.

## Check (27-dic-2026)

0. ✅ Validar este check y su destino en GitHub.
1. ⏳ Elegir la fuente, acordar el diccionario financiero y validar entradas con incidencias.
2. ☐ Tramitar una petición y leer EP-X mediante el conector SAP EPM emulado.
3. ☐ Limpiar, conciliar y conservar la última entrega válida si falla un control.
4. ☐ Publicar los datos aprobados en GitHub Pages y comprobar su lectura por URL.
5. ☐ Actualizar Power BI Desktop y conciliar una cifra con su origen.
6. ☐ Entregar la ficha del portfolio y verificar qué puede abrir un visitante sin licencia Pro.

## Qué se revisa en cada bloque

| Bloque | Resultado que verá Javi |
|---|---|
| 0 | El archivo revisado. Tras su aprobación y subida, enlace al archivo y al commit. |
| 1 | Comparativa breve de fuentes con licencia y cobertura, fragmento de entrada con incidencias y resultado esperado. Javi valida la fuente, las categorías y los escenarios antes de construir el conector. |
| 2 | Una petición y su recorrido por el login emulado, la selección de una plantilla de carga y la lectura de EP-X. El conector lee valores ficticios desde un archivo de entorno local excluido de Git. La ejecución y las pruebas utilizan exclusivamente EP-X. |
| 3 | Una carga correcta y una fallida. Una fecha ambigua o un duplicado con importes distintos queda identificado con su fila de origen. Un fallo de refresco EPM detiene esa entrega y conserva la anterior. |
| 4 | Enlaces estables a los archivos aprobados. Se verifica por URL la versión que se acaba de publicar. |
| 5 | La misma cifra, con igual fecha, categoría, escenario y unidad, en el origen conciliado y en el informe. |
| 6 | Enlace del portfolio comprobado como visitante. Informe interactivo si la cuenta permite publicarlo, o grabación y archivo de Power BI descargable. |

## Contrato de datos

Las tablas financieras de salida tienen cuatro columnas, en este orden: `fecha`, `categoria`, `importe`, `escenario`. Los errores y el rastro de transformación se guardan aparte. La entrada conserva las irregularidades que se hayan seleccionado para la carga.

En el bloque 1 se buscará primero una fuente existente cuya licencia permita el uso previsto. Se documentará qué aporta, qué necesita limpieza y cómo obtener registros ficticios independientes con esas características. Las cifras se atribuirán únicamente a la empresa ficticia. Si la fuente carece de una partida o de cifras ajustadas, se señalará el hueco antes de proponer cómo cubrirlo.

El diccionario fijará para cada categoría su significado, moneda, unidad y signo. Candidatas: importe neto de la cifra de negocios, CAPEX y OIBDA. Para cada escenario se acordará si representa una cifra completa o un ajuste que explica la diferencia entre dos cifras. La conciliación usará una sola base por comparación para evitar sumar el dato reportado y el subyacente como si fueran operaciones distintas.

## Cierre y revisión independiente

Antes de presentar o subir cualquier entrega, un subagente distinto del autor revisa la versión exacta: texto, código, rutas, nombres, hojas visibles y ocultas, metadatos, consultas, conexiones y material visual, según proceda. Los criterios privados de exclusión y los archivos de entorno quedan fuera del material compartido. Un hallazgo mantiene el bloque abierto hasta una nueva revisión.

Cada cierre indica qué se hizo, qué enlace abrir, qué resultado comprobar y qué decisión corresponde a Javi. El siguiente bloque comienza tras su visto bueno.

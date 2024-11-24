# Estrategia de Pruebas: Creación de Datos

## Aspectos Clave:
Esta semana, la estrategia de pruebas fue ajustada para incluir el patrón **Page Objects**, centralizando y reutilizando las interacciones con las páginas bajo prueba. También se adoptó el enfoque **Given-When-Then**, que separa claramente la definición de los escenarios de prueba de la lógica implementada con Cypress. Esto no solo mejora la claridad y mantenimiento de las pruebas, sino que también simplifica la interpretación de los pasos individuales y permite una implementación más modular y organizada de las estrategias descritas a continuación.

- **Limitación en Ghost**: Durante la ejecución de las pruebas, es posible encontrar una restricción en Ghost que impide realizar más de 100 inicios de sesión por hora. Para mitigar este inconveniente, se reutiliza la sesión del primer inicio de sesión en las pruebas subsecuentes.

---

## Enfoques para la Creación de Datos

### Pool de Datos Predefinidos (A-Priori):
En la semana 7, al probar la aplicación Ghost, se utilizó un enfoque basado en **pool de datos predefinidos (A-Priori)**, en el cual se creó un conjunto de datos estático que incluye:

- Archivos `.json`.
- Datos generados manualmente directamente en el código.

Estos datos fueron organizados en:

- **Listas**.
- **Estructuras de objetos**.
- **Textos**.
- **Números**.

Este método tiene como característica principal su constancia, ya que las pruebas siempre utilizan los mismos datos. Los archivos `.json` fueron importados desde la carpeta "Fixture", donde se iteraron para cubrir diferentes casos de prueba. Asimismo, los datos definidos directamente en el código fueron manipulados de forma similar, utilizando listas para ejecutar múltiples iteraciones del mismo escenario de prueba.

---

### Datos Pseudo Aleatorios:
El enfoque de **datos pseudo aleatorios** combina la estructura predefinida con ligeras variaciones en los datos, lo que permite simular una mayor diversidad de casos y comportamientos. En este enfoque:

- Se utilizó **Mockaroo** para generar datos pseudo aleatorios a través de su API, creando un esquema personalizado con los campos necesarios para las pruebas. 
- Los datos fueron generados dinámicamente utilizando el esquema definido en Mockaroo y posteriormente recuperados mediante peticiones a su API para ser utilizados en las pruebas.

Esta estrategia permite probar el comportamiento de la aplicación con datos que aparentan ser aleatorios pero que se generan dentro de un conjunto controlado, manteniendo un balance entre variabilidad y consistencia.

---

### Datos Aleatorios:
Por último, se utilizó una estrategia basada en **datos aleatorios**, en la que los valores son generados dinámicamente utilizando la biblioteca **faker**. Este enfoque permite la creación de:

- **Números aleatorios**.
- **Cadenas de texto únicas**.
- **Estructuras de objetos complejas**.
- **Listas dinámicas**.

La generación de datos aleatorios introduce un elemento de variabilidad completo, permitiendo evaluar cómo responde la aplicación frente a entradas completamente impredecibles.

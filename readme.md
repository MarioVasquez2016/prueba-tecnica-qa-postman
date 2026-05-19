# QA Automation Challenge - CatFact.ninja API

Este repositorio contiene la solución a la prueba técnica para la posición de QA Automation Engineer. Consiste en el diseño, parametrización y automatización de pruebas para la API pública de hechos y razas de gatos (catfact.ninja).

## Estructura del Repositorio

```text
/postman
   ├── collection.json  # Colección de Postman exportada
   └── reporte.png      # Evidencia de ejecución (Collection Runner)
README.md               # Documentación del proyecto

Como Importar y Ejecutar las Pruebas
Importar en Postman:

Abre Postman.
Selecciona la opción Import.
Elige el archivo /postman/collection.json de este repositorio.

Variables de Colección:
La colección incluye una variable preconfigurada llamada max_length con el valor 50 para las pruebas de longitud.

Ejecución de los Tests:
Haz clic derecho sobre la colección importada y selecciona Run collection.
Presiona el botón Run PRUEBA TECNICA QA ESTRATEGIAS para ejecutar el bloque completo de pruebas.

Validaciones Implementadas
En cada una de las solicitudes se agregaron aserciones automatizadas utilizando JavaScript en Postman, cubriendo los siguientes puntos:
Codigos de Estado: Verificación de respuestas 200 OK en todos los endpoints.
Tiempos de Respuesta: Validación de rendimiento para asegurar que las peticiones respondan en menos de 2000ms.
Integridad y Estructura de Datos: Verificación de tipos de datos (string, number, array) y la presencia de las propiedades obligatorias dentro del JSON (como fact, length, current_page y data).
Logica de Negocio: Uso de variables de colección para validar dinámicamente que el texto devuelto cumpla con el parámetro max_length, y control de consistencia interna (que el entero del campo length coincida exactamente con la longitud del string).

## Posibles Mejoras al Proyecto

Si bien la solución actual cumple con todos los requerimientos solicitados para la entrega, en un entorno de producción se contemplaría la implementación de:

1. **Validación de Esquema JSON:** Incorporar la librería `tv4` para asegurar que la estructura de las respuestas no sufra mutaciones.
2. **Integración Continua (CI/CD):** Configurar **Newman** junto con **GitHub Actions** para ejecutar la suite de pruebas de forma automática en cada commit.
3. **Casos de Prueba Negativos:** Ampliar la cobertura incluyendo parámetros fuera de rango o inválidos para validar el manejo de excepciones del backend.

Tiempo Estimado de Desarrollo
Diseño y parametrizacion de requests: 30 minutos.
Desarrollo de scripts de asercion (JS): 45 minutos.
Documentacion y armado de repositorio: 30 minutos.
Tiempo total aproximado: 1 hora y 45 minutos.
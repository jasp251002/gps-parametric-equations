# Ecuaciones paramétricas aplicadas a sistemas de posicionamiento global (GPS)

Simulador académico de rutas geográficas desarrollado en Python mediante Google Colab. El proyecto explora la representación de trayectorias a partir de coordenadas geográficas, redes viales y cálculos de distancia y tiempo.

## Contexto académico

- **Institución:** Universidad Bicentenaria de Aragua (UBA).
- **Carrera:** Ingeniería en Sistemas.
- **Desarrollo original:** marzo de 2025.
- **Restauración funcional:** noviembre de 2026 (versión 1.2).

## Objetivo

Explorar la aplicación de modelos matemáticos y herramientas computacionales a la representación de trayectorias geográficas, mediante una simulación que calcula rutas, estima distancias y tiempos de desplazamiento y representa los resultados en un mapa interactivo.

## Tecnologías utilizadas

| Tecnología | Aplicación |
| --- | --- |
| Python | Lógica del simulador y cálculos matemáticos |
| Google Colab | Entorno de ejecución del notebook |
| OSMnx y OpenStreetMap | Obtención y construcción de la red vial |
| NetworkX | Búsqueda de la ruta más corta según la longitud de las aristas |
| Math | Cálculo de distancias mediante la fórmula de Haversine |
| Pandas | Tabla de puntos, distancias y tiempos estimados |
| Folium y CARTO Positron | Visualización cartográfica interactiva |
| Colab Secrets | Recuperación de la clave API de CARTO |

## Funcionalidades

- Introducción de latitud y longitud de origen y destino.
- Selección de cuatro medios de transporte.
- Construcción de un grafo de la red vial y cálculo de una ruta ponderada por longitud.
- Estimación de distancias y tiempos mediante ritmos constantes.
- Selección de puntos intermedios y generación de una tabla de resultados.
- Visualización de la trayectoria, marcadores y ventanas emergentes en un mapa interactivo.

## Instalación y ejecución

### 1. Abrir el notebook

Abre el archivo `.ipynb` de este repositorio en [Google Colab](https://colab.research.google.com/). Puedes hacerlo mediante **Archivo → Abrir notebook → GitHub**. Si el repositorio es privado, habilita el acceso a repositorios privados y autoriza la conexión cuando corresponda. También puedes descargar el notebook y subirlo a Colab.

Se requiere conexión a internet para instalar dependencias, consultar la red vial y cargar el mapa base.

### 2. Obtener y configurar la clave API de CARTO

La clave utilizada durante la restauración del proyecto se solicitó en la página oficial [CARTO Basemaps API Key](https://carto.com/basemaps/apikey/). Consulta las condiciones de uso del proveedor y solicita tu propia clave.

En Google Colab:

1. Abre el panel **Secretos (Secrets)** mediante el icono de la llave de la barra lateral izquierda.
2. Añade un secreto cuyo nombre sea exactamente `CARTO_API_KEY`.
3. Pega tu clave API en el campo de valor.
4. Activa **Acceso desde el notebook**.

La celda 6 recupera automáticamente la clave. Si no encuentra el secreto o no dispone de permiso, solicita la clave mediante una entrada oculta. No escribas la clave directamente en el código ni publiques las salidas HTML del mapa: estas pueden contener la credencial.

### 3. Ejecutar las siete secciones

Ejecuta las **siete celdas de código en orden ascendente**, esperando que cada una termine antes de continuar. En una sesión nueva comienza desde la celda 1.

| Sección | Descripción |
| --- | --- |
| 1 | Instalación de dependencias (`osmnx`, `networkx`, `folium`, `pandas`). |
| 2 | Importaciones y funciones de entrada y Haversine. |
| 3 | Introducción de coordenadas, transporte y cantidad de intervalos solicitada. |
| 4 | Descarga de la red vial, cálculo de la ruta y estimaciones totales. |
| 5 | Selección de puntos intermedios y generación de la tabla. |
| 6 | Recuperación de la credencial cartográfica de CARTO. |
| 7 | Generación del mapa interactivo. |

### 4. Introducir los datos en la sección 3

Introduce los siguientes valores en el orden solicitado:

1. Latitud del punto A (origen).
2. Longitud del punto A (origen).
3. Latitud del punto B (destino).
4. Longitud del punto B (destino).
5. Número correspondiente al medio de transporte.
6. Número de intervalos solicitado por el programa (utiliza un entero mayor o igual a 2).

Las coordenadas se expresan en grados decimales, con punto como separador decimal. Utiliza latitudes entre -90 y 90 y longitudes entre -180 y 180; el código actual no verifica esos rangos automáticamente. Para obtener una ruta, selecciona puntos accesibles en la red vial del transporte elegido. No se requiere altitud.

| Opción | Transporte | Ritmo supuesto |
| --- | --- | --- |
| 1 | Caminando | 14 min/km |
| 2 | Corriendo | 5 min/km |
| 3 | Bicicleta | 3 min/km |
| 4 | Automóvil | 2 min/km |

## Resultados y demostración

La ejecución de noviembre de 2026 permitió recuperar el mapa interactivo y la tabla de distancias y tiempos. En la evidencia aportada se muestran cinco registros; el último registra aproximadamente **6,38 km y 12,77 minutos**. Estos corresponden al último punto de la tabla, no necesariamente a los totales de la ruta. No se reproducen aquí las coordenadas de prueba.

El mapa muestra el origen en verde, el destino en rojo, la trayectoria en azul y los puntos seleccionados mediante círculos rojos. El mapa base corresponde a CARTO Positron y utiliza datos de OpenStreetMap.

### Visualización cartográfica del recorrido

El siguiente mapa muestra la trayectoria calculada entre
los puntos de origen y destino, incluyendo los puntos
intermedios del recorrido.

![Mapa del recorrido](images/mapa-resultado.png)

### Tabla de distancias y tiempos intermedios

La siguiente tabla presenta las coordenadas, distancias
acumuladas y tiempos estimados obtenidos durante la
ejecución del programa.

![Tabla de resultados](images/tabla-resultados.png)

## Modelo matemático y limitaciones

La ruta se obtiene minimizando la longitud de las aristas del grafo; no se calcula la ruta más rápida. La distancia reportada se estima sumando distancias Haversine entre nodos consecutivos, con un radio terrestre de 6371 km. El tiempo estimado se obtiene multiplicando la distancia por el ritmo supuesto del medio de transporte.

- No constituye una implementación del sistema satelital GPS ni un navegador en tiempo real.
- La trayectoria es una representación discreta; la distribución de puntos no es una parametrización continua ni garantiza exactamente la cantidad solicitada.
- Las distancias de la tabla pueden diferir de la longitud total de la ruta y no necesariamente incluyen el destino.
- Los tiempos no consideran tráfico, pendientes, semáforos ni otras condiciones reales.
- Depende de internet, de datos cartográficos externos y de una clave CARTO válida.
- No se fijaron las versiones de bibliotecas ni se completó la validación matemática avanzada.

## Evolución del proyecto

| Marzo de 2025 | Noviembre de 2026 |
| --- | --- |
| Desarrollo académico original. | Recuperación de la funcionalidad cartográfica tras un bloqueo HTTP 403 del servidor de teselas. |
| Mapa base predeterminado de Folium. | Integración de CARTO Positron y Colab Secrets. |
| Código concentrado en pocas celdas. | Organización en siete secciones y eliminación de instalaciones redundantes. |

Se conservó la lógica matemática original. La restauración cartográfica y estructural fue comprobada mediante ejecuciones en Colab y evidencias visuales aportadas por el estudiante. Las pruebas exhaustivas, la validación matemática y la verificación formal de versiones se pospusieron.

## Participación colaborativa y uso de inteligencia artificial

El proyecto fue desarrollado de forma colaborativa como actividad universitaria. Mi participación incluyó investigación de fundamentos matemáticos y tecnológicos, redacción del informe, diseño y refinamiento de prompts, ejecución de pruebas en Google Colab, identificación de errores y análisis de resultados frente a cálculos manuales.

Se utilizó inteligencia artificial como herramienta de asistencia para generar, corregir y mejorar código, tanto durante el desarrollo original como durante su restauración. El proyecto refleja un proceso de aprendizaje universitario y no se presenta como desarrollo individual íntegramente programado sin asistencia.

## Referencias técnicas

- [Google Colab](https://colab.research.google.com/)
- [OSMnx](https://osmnx.readthedocs.io/)
- [NetworkX](https://networkx.org/)
- [Folium](https://python-visualization.github.io/folium/)
- [Pandas](https://pandas.pydata.org/)
- [OpenStreetMap — atribución](https://www.openstreetmap.org/copyright)
- [CARTO — solicitud de clave API](https://carto.com/basemaps/apikey/)

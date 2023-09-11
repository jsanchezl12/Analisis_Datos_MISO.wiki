# Entrega Modelo Dimensional y Diseño ETL

Basado en la siguiente pagina: [infraestructuravisible](https://www.infraestructuravisible.org/datos)

1. Modelo Dimensional

<img width="786" alt="imagen" src="https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Proyecto_G3_202314/assets/98674577/cb0ec5f5-3fc2-4687-92e3-4f06c28a0062">

1. IVTiempo: 
* Esta dimensión se encarga de representar el tiempo en el que se registra un vuelo específico. Se descompone en Año y Mes.
* Justificación: Esta dimensión es crucial ya que muchos de los análisis de negocio están basados en tendencias temporales y comparaciones de desempeño en diferentes períodos. Al segmentar por mes y año, se ofrece una granularidad que permite flexibilidad en los análisis.

2. IVAeropuerto: 
* Representa todos los detalles pertinentes a un aeropuerto. Cada aeropuerto se identifica por su sigla y tiene atributos adicionales como IATA, nombre, categoría, entre otros.
* Justificación: Dado que muchos análisis se realizan en el contexto de un aeropuerto específico (ya sea origen o destino), es fundamental tener una dimensión dedicada para capturar toda la información relevante de los aeropuertos.

3. IVLocalidad: 
* Representa la información geográfica y administrativa de las localidades, desglosando departamentos y municipios.
* Justificación: Es esencial para realizar análisis basados en la ubicación geográfica. Por ejemplo, comparar el tráfico de vuelos entre diferentes departamentos o municipios, o analizar el comportamiento de vuelos en centros poblados específicos.

4. IVVuelo:
* Representa  la información específica del vuelo, como el tipo de equipo utilizado, la naturaleza del vuelo (regular, taxi, etc.), el tipo de tráfico (nacional, internacional) y la empresa o aerolínea.
* Los detalles específicos del vuelo son cruciales para análisis granulares. Permite, por ejemplo, segmentar los datos según la empresa aérea o el tipo de vuelo, proporcionando insights valiosos sobre el comportamiento de diferentes segmentos.

5. IVHechoVuelo:
* Es la tabla central que contiene las medidas o hechos que queremos analizar. Estas medidas se toman en el contexto de las dimensiones mencionadas anteriormente.
* Justificación: Esta tabla es esencial para el modelo, ya que captura la información cuantitativa que el negocio desea analizar. Al relacionarla con las dimensiones anteriores, se permite responder preguntas como "¿Cuántos pasajeros se transportaron desde el aeropuerto X en enero de 2023?" o "¿Cuál fue la carga total transportada por la empresa Y en el departamento Z durante 2023?".

2. Diseño del proceso ETL: [Link](https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Proyecto_G3_202314/blob/main/Entrega_ModeloDim_ETL/Disen%CC%83oETLIVISIBLE.xlsx)



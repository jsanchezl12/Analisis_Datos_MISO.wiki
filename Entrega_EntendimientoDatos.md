# Entrega Proyecto 

## Entendimiento de Datos

|Tabla | Link de archivo|
|------|----------------|
|aeropuertosCopia|[Link](https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Proyecto_G3_202314/blob/main/Entendimiento_Datos/Entendimientodatos-Aeropuertos.ipynb)|
|proyeccionesCopia|[Link](https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Proyecto_G3_202314/blob/main/Entendimiento_Datos/EntendimientoDatos-Proyecciones.ipynb)|
|vuelosCopia|[Link](https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Proyecto_G3_202314/blob/main/Entendimiento_Datos/EntendimientoDatos-Vuelos.ipynb)|
|pibCopia|[Link](https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Proyecto_G3_202314/blob/main/Entendimiento_Datos/EntendimientoDatos-divipola_pib.ipynb)|
|divipolaCopia|[Link](https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Proyecto_G3_202314/blob/main/Entendimiento_Datos/EntendimientoDatos-divipola_pib.ipynb)|



3. Conclusión del entendimiento de datos 

3.1. Justificación de si es posible resolver los análisis basados en tableros de control propuestos.

Análisis 1: 

Tablas:
* Aeropuertos
* Vuelos

1. Visualizar el número de pasajeros transportados (entrantes y salientes) en un rango de fechas:
* Justificación: Sí es posible. La tabla **Vuelos** tiene los campos ano, mes, origen, destino, y pasajeros. A través de ano y mes, es posible filtrar y agrupar los registros para obtener el número total de pasajeros transportados en un rango de fechas específico.

2. Visualizar el número de pasajeros transportados (entrantes y salientes) en un rango de fechas de aeropuertos Internacionales a aeropuertos en Colombia o entre aeropuertos nacionales:
* Justificación: Sí es posible. La tabla **Vuelos** tiene los campos origen y destino, que son las siglas IATA de los aeropuertos de origen y destino respectivamente. Y teniendo en cuenta la columna de trafico la cual nos indica qué vuelos son internacionales y cuáles son nacionales, podríamos filtrar los registros de interés. Ademas podríamos cruzar la información con la tabla **Aeropuertos** para obtener detalles adicionales.

3. Visualizar el número de pasajeros transportados (entrantes y salientes) en un rango de fechas por departamento y país
* Justificación: Es parcialmente posible. La tabla **Vuelos** proporciona información sobre el aeropuerto de origen y destino, pero la información específica sobre el país no se encuentra entonces no se sabría para el caso de ser vuelos internacionales. Para el análisis por departamento, se necesita cruzar la tabla **Vuelos** con la tabla **Aeropuertos** usando origen/destino y iata para asociar cada vuelo con un departamento específico.

Análisis 2:

Tablas:
* Aeropuertos
* Vuelos

Descripción: Visualizar el número de puestos desaprovechados en un rango de fechas de aeropuertos Internacionales a aeropuertos en Colombia o entre aeropuertos nacionales, los aeropuertos se pueden agrupar por departamento, país, etc

* Justificación: Es posible realizar este análisis ya que se contiene la información necesaria sobre el número de sillas disponibles, el número de pasajeros transportados, y la relación entre aeropuertos y departamentos. La tabla **Vuelos** proporciona detalles sobre la cantidad de sillas y pasajeros, mientras que la tabla **Aeropuertos** ayuda a relacionar los aeropuertos con sus respectivos departamentos. Siempre y cuando solo se realice ese análisis con aeropuertos nacionales.

Análisis 3:

Tablas:
* Aeropuertos
* Vuelos

Descripción: Visualizar la carga transportada (entrante y saliente) en un rango de fechas de aeropuertos Internacionales a aeropuertos en Colombia o entre aeropuertos nacionales, los aeropuertos se pueden agrupar por departamento, país, etc.

* Justificación: Con base en las tablas proporcionadas, es posible realizar este análisis solo para aeropuertos nacionales. La tabla **Vuelos** tiene detalles sobre la carga transportada en el campo carga_bordo, y la tabla **Aeropuertos** permite relacionar los aeropuertos con sus departamentos específicos.

Análisis 4:

Tablas:
* Aeropuertos
* Vuelos

Descripción: Visualizar la carga desaprovechada en un rango de fechas de aeropuertos Internacionales a aeropuertos en Colombia o entre aeropuertos nacionales, los aeropuertos se pueden agrupar por departamento, país, etc

* Justificación: Basándonos en las tablas proporcionadas, es posible realizar este análisis solo para aeropuertos nacionales. La tabla **Vuelos** tiene detalles sobre la carga transportada (carga_bordo) y la carga total ofrecida (carga_ofrecida), lo que nos permite calcular la carga desaprovechada. La tabla **Aeropuertos** permite asociar los vuelos con departamentos específicos. Todo esto nos facilita la tarea de identificar y visualizar la carga desaprovechada según las especificaciones del análisis.

Análisis 5:

Tablas:
* Aeropuertos
* Vuelos

Descripción: Visualizar la información de los aeropuertos que están en centros poblados donde la población de mujeres es mayor a la de hombres, con un PIB, el año de análisis, superior al promedio del Departamento donde está el centro poblado y donde el número de vuelos por mes de un año particular seleccionado está por debajo del promedio nacional ese mismo mes de ese año. 

* Justificación: No es posible realizar este análisis dado que no existe una forma de conectar las tablas con el PIB, dado que esta tabla no tiene una buena estructura y ademas no existe un campo de llave foránea que nos permita hacer joins entre tablas. Además tocaría agregar la tabla de proyecciones para obtener la información de la cantidad de hombres y mujeres.

Análisis 6:

Tablas:
* PIB
* Proyecciones de habitantes por edad y género

Descripción: Visualizar la información de los aeropuertos y/o vuelos en relación a las proyecciones de habitantes por género, edad y pib 

* Justificación: Es posible realizar este análisis. Tenemos datos detallados sobre vuelos y aeropuertos, así como proyecciones de habitantes por género y PIB por departamento. Al combinar estas fuentes de datos, podemos obtener insights sobre cómo la actividad del vuelo se relaciona con factores económicos y demográficos. Sin embargo, es esencial manejar la integración de datos para asegurarse de que las asociaciones entre aeropuertos, departamentos, y datos demográficos/económicos sean correctas. Ademas si se deberían tener en cuenta mas tablas que las nombradas.

3.2 Incluir la síntesis de lo que representa la fila promedio de los datos analizados.

* Tabla Aeropuertos: Esta fila promedio proporciona la información de los aeropuertos que se encuentra ubicados en todos y cada uno de los departamentos de Colombia, también entrega información geográfica (Lat,Lon) y la cantidad de vuelos que se hacen por cada uno de los aeropuertos durante un rango de fechas determinado.

* Tabla Proyecciones: Esta fila promedio proporcionaría información generalizada de las proyecciones en términos de género a lo largo de todos los departamentos y años.

* Tabla Vuelos: Esta fila promedio proporcionaría información general de la actividad promedio de vuelos, la capacidad y el tráfico en un mes típico dentro del rango de años del conjunto de datos.

* Tabla Divipola: Esta fila promedio proporcionaría información  generalizada de los centros poblados en términos de ubicación y categorización.

* Tabla PIB: Esta fila promedio proporcionaría una visión generalizada del PIB de los departamentos de Colombia para cada año, el cual nos brindaría una idea del "tamaño" económico típico de un departamento en un año dado.



NOTA: Las conclusiones, lista de dudas o supuestos de cada fuente de datos se encuentran en el notebook correspondiente.


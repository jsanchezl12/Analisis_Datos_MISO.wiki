# Entrega Proyecto 

## Entendimiento de Datos

|Tabla | Link de archivo|
|------|----------------|
|aeropuertosCopia| [Link]|
|proyeccionesCopia|[Link](https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Proyecto_G3_202314/blob/main/Entendimiento_Datos/EntendimientoDatos-Proyecciones.ipynb)|
|vuelosCopia|[Link](https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Proyecto_G3_202314/blob/main/Entendimiento_Datos/EntendimientoDatos-Vuelos.ipynb)|
|pibCopia|[Link](https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Proyecto_G3_202314/blob/main/Entendimiento_Datos/EntendimientoDatos-divipola_pib.ipynb)|
|divipolaCopia|[Link](https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Proyecto_G3_202314/blob/main/Entendimiento_Datos/EntendimientoDatos-divipola_pib.ipynb)|


## Análisis requeridos o inferidos:
#### Análisis 1
1. Visualizar el número de pasajeros transportados (entrantes y salientes) en un rango de fechas.
```sql
SELECT
    SUM(`vuelosCopia2`.`pasajeros`) AS total_pasajeros
FROM
    `ProyectoTransaccional`.`vuelosCopia2`
WHERE
    (`vuelosCopia2`.`ano` >= 2004 AND `vuelosCopia2`.`mes` >= 1)
    AND
    (`vuelosCopia2`.`ano` <= 2018 AND `vuelosCopia2`.`mes` <= 12);
```

![Alt text](images/total_pasajeros.png)

2. Visualizar el número de pasajeros transportados (entrantes y salientes) en un rango de fechas de aeropuertos Internacionales a aeropuertos en Colombia o entre aeropuertos nacionales.
```sql
SELECT
    SUM(vc2.`pasajeros`) AS total_pasajeros
FROM `ProyectoTransaccional`.`vuelosCopia2` vc2
WHERE
    ((vc2.`ano` >= 2004 and vc2.mes >= 1) AND (vc2.`ano` <= 2018 and vc2.mes <=12))  -- Rango de años
    AND (vc2.`trafico` = 'N' OR vc2.`origen` NOT IN (
        SELECT LOWER(`iata`)
        FROM `ProyectoTransaccional`.`aeropuertosCopia`
        WHERE `iata` IS NOT NULL AND `iata` != ''
        GROUP BY `iata`
    ))
```
![Alt text](images/total_pasajeros_nacionales.png)

3. Visualizar el número de pasajeros transportados (entrantes y salientes) en un rango de fechas por departamento y país
```sql
SELECT
    `origen`,
    `destino`,
    SUM(`pasajeros`) AS total_pasajeros
FROM
    `ProyectoTransaccional`.`vuelosCopia2`
WHERE
    (`ano` >= 2004 and `mes`>=1) AND (`ano` <= 2004 and `mes`<=12) 
GROUP BY
    `origen`,
    `destino`
ORDER BY
    `origen`,
    `destino`;
```
![Alt text](images/pasajeros_departamento_pais.png)


#### Análisis 2
Visualizar el número de puestos desaprovechados en un rango de fechas de aeropuertos Internacionales a aeropuertos en Colombia o entre aeropuertos nacionales, los aeropuertos se pueden agrupar por departamento, país, etc
```sql
SELECT
    aeropuerto.departamento,
    vuelo.ano AS fecha_vuelo,
    SUM(vuelo.sillas - vuelo.pasajeros) AS puestos_desaprovechados
FROM
    vuelosCopia2 AS vuelo
JOIN
    aeropuertosCopia AS aeropuerto ON vuelo.origen = aeropuerto.sigla
WHERE
    (vuelo.origen != vuelo.destino)

    AND vuelo.ano BETWEEN '2004' AND '2023'
GROUP BY
    aeropuerto.departamento, vuelo.ano, vuelo.mes
ORDER BY
    aeropuerto.departamento, vuelo.ano, vuelo.mes;
```

Resultado:

![imagen](https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Proyecto_G3_202314/assets/98674577/af35745b-9526-40fc-8a0e-b2543812bf34)


#### Análisis 3
Visualizar la carga transportada (entrante y saliente) en un rango de fechas de aeropuertos Internacionales a aeropuertos en Colombia o entre aeropuertos nacionales, los aeropuertos se pueden agrupar por departamento, país, etc

#### Análisis 4
Visualizar la carga desaprovechada en un rango de fechas de aeropuertos Internacionales a aeropuertos en Colombia o entre aeropuertos nacionales, los aeropuertos se pueden agrupar por departamento, país, etc

#### Análisis 5
Visualizar la información de los aeropuertos que están en centros poblados donde la población de mujeres es mayor a la de hombres, con un PIB, el año de análisis, superior al promedio del Departamento donde está el centro poblado y donde el número de vuelos por mes de un año particular seleccionado está por debajo del promedio nacional ese mismo mes de ese año. 

```sql

SELECT
    a.sigla AS codigo_aeropuerto,
    a.nombre AS nombre_aeropuerto,
    proyecciones.`Total Mujeres`,
    proyecciones.`Total Hombres`,
    v.ano,
    v.mes,
    COUNT(*) AS numero_vuelos_mes,
    pib.`2014` as PIB_departamento
FROM
    aeropuertosCopia as a
JOIN
    proyeccionesCopia as proyecciones ON a.gcd_departamento = proyecciones.DP
JOIN
    PIBCopia as pib ON proyecciones.DP = pib.`CÃ³digo Departamento (DIVIPOLA)`
JOIN
    vuelosCopia2 as v ON a.sigla = v.origen
WHERE
    proyecciones.`Total Mujeres` > proyecciones.`Total Hombres`
    AND v.ano = 2014 
    AND pib.`2014` > (SELECT AVG(`2014`) FROM PIBCopia)
GROUP BY
    a.sigla, a.nombre, 
    proyecciones.`Total Mujeres`, proyecciones.`Total Hombres`,
    v.ano, v.mes,
    pib.`2014`
HAVING
    COUNT(*) < (SELECT AVG(vuelos) FROM vuelosCopia2 WHERE ano = 2014 AND mes = v.mes)
ORDER BY
    a.sigla, a.nombre, v.ano, v.mes;
```

No se tiene resultado por la falta de información y los códigos del departamento no cuadran.

![imagen](https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Proyecto_G3_202314/assets/98674577/353997ab-16fa-4d00-8975-cce1961d0fcc)


#### Análisis 6
Visualizar la información de los aeropuertos y/o vuelos en relación a las proyecciones de habitantes por género, edad y pib

```sql
SELECT 
    a.sigla AS codigo_aeropuerto,
    a.nombre AS nombre_aeropuerto,
    a.departamento,
    a.municipio,
    SUM(v.vuelos) AS total_vuelos_2014,
    SUM(v.pasajeros) AS total_pasajeros_2014,
    proyecciones.`Total Hombres` AS total_hombres_proyectados_2014,
    proyecciones.`Total Mujeres` AS total_mujeres_proyectadas_2014,
    pib.`2014` AS PIB_2014_departamento
FROM 
    aeropuertosCopia AS a
LEFT JOIN 
    vuelosCopia2 AS v ON a.sigla = v.origen AND v.ano = 2014
LEFT JOIN 
    proyeccionesCopia AS proyecciones ON a.gcd_departamento = proyecciones.DP AND proyecciones.Anio = 2014
LEFT JOIN 
    PIBCopia AS pib ON proyecciones.DP = pib.`CÃ³digo Departamento (DIVIPOLA)`
GROUP BY 
    a.sigla, a.nombre, a.departamento, a.municipio,
    proyecciones.`Total Hombres`, proyecciones.`Total Mujeres`, pib.`2014`
ORDER BY 
    total_vuelos_2014 DESC;
```

Al igual que el otro análisis tenemos falta de datos y falta de consistencia en los datos por lo cual nos genera unas columnas en null

![imagen](https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Proyecto_G3_202314/assets/98674577/6b9d5cde-05b9-461e-816e-0a0acd4dcbed)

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

* Justificación: Es posible realizar este análisis ya que se contiene la información necesaria sobre el número de sillas disponibles, el número de pasajeros transportados, y la relación entre aeropuertos y departamentos. La tabla **Vuelos** proporciona detalles sobre la cantidad de sillas y pasajeros, mientras que la tabla **Aeropuertos** ayuda a relacionar los aeropuertos con sus respectivos departamentos. Por otro lado, el campo trafico permite diferenciar entre vuelos nacionales e internacionales.

Análisis 3:

Tablas:
* Aeropuertos
* Vuelos

Descripción: Visualizar la carga transportada (entrante y saliente) en un rango de fechas de aeropuertos Internacionales a aeropuertos en Colombia o entre aeropuertos nacionales, los aeropuertos se pueden agrupar por departamento, país, etc.

* Justificación: Con base en las tablas proporcionadas, es posible realizar este análisis. La tabla **Vuelos** tiene detalles sobre la carga transportada en el campo carga_bordo, y la tabla **Aeropuertos** permite relacionar los aeropuertos con sus departamentos específicos. El campo trafico en la tabla Vuelos distingue entre vuelos nacionales e internacionales, lo que facilita la clasificación y filtrado de datos según los requisitos del análisis.

Análisis 4:

Tablas:
* Aeropuertos
* Vuelos

Descripción: Visualizar la carga desaprovechada en un rango de fechas de aeropuertos Internacionales a aeropuertos en Colombia o entre aeropuertos nacionales, los aeropuertos se pueden agrupar por departamento, país, etc

* Justificación: Basándonos en las tablas proporcionadas, es posible realizar este análisis. La tabla **Vuelos** tiene detalles sobre la carga transportada (carga_bordo) y la carga total ofrecida (carga_ofrecida), lo que nos permite calcular la carga desaprovechada. La tabla **Aeropuertos** permite asociar los vuelos con departamentos específicos. La clasificación entre vuelos nacionales e internacionales se puede lograr con el campo trafico. Todo esto nos facilita la tarea de identificar y visualizar la carga desaprovechada según las especificaciones del análisis.

Análisis 5:

Tablas:
* Aeropuertos
* Vuelos

Descripción: Visualizar la información de los aeropuertos que están en centros poblados donde la población de mujeres es mayor a la de hombres, con un PIB, el año de análisis, superior al promedio del Departamento donde está el centro poblado y donde el número de vuelos por mes de un año particular seleccionado está por debajo del promedio nacional ese mismo mes de ese año. 

* Justificación: Es posible realizar este análisis pero se deberían tener en cuenta la siguientes tablas Proyecciones, PIB, vuelos, aeropuertos y divipola, las cuales proveen la información requerida para filtrar, relacionar y visualizar los datos de acuerdo con los criterios establecidos. Sin embargo, es crucial asegurarse de que la integridad y calidad de los datos sean adecuadas para obtener resultados precisos. Se debería hacer filtrado por genero en centros poblados, luego identificar el PIB superior al promedio del departamento, luego determinar el promedio nacional de vuelos por mes. Pero con las tablas que se dan en el tablero brindado faltarían 3 tablas para generar este informe como tal.

Análisis 6:

Tablas:
* PIB
* Proyecciones de habitantes por edad y género

Descripción: Visualizar la información de los aeropuertos y/o vuelos en relación a las proyecciones de habitantes por género, edad y pib 

* Justificación: Es posible realizar este análisis. Tenemos datos detallados sobre vuelos y aeropuertos, así como proyecciones de habitantes por género y PIB por departamento. Al combinar estas fuentes de datos, podemos obtener insights sobre cómo la actividad del vuelo se relaciona con factores económicos y demográficos. Sin embargo, es esencial manejar la integración de datos para asegurarse de que las asociaciones entre aeropuertos, departamentos, y datos demográficos/económicos sean correctas. Ademas si se deberian tener en cuenta mas tablas que las nombradas.

3.2 Incluir la síntesis de lo que representa la fila promedio de los datos analizados.


3.3 Concluir sobre si es posible integrar las diferentes fuentes cuando se requiere

3.4 Lista de dudas o supuestos


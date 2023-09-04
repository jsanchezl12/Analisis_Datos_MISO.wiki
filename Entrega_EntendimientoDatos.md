# Entrega Proyecto 

## Entendimiento de Datos

|Tabla | Link de archivo|
|------|----------------|
|aeropuertosCopia| [Link]|
|proyeccionesCopia|[Link](https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Proyecto_G3_202314/blob/main/Entendimiento_Datos/EntendimientoDatos-Proyecciones.ipynb)|
|vuelosCopia|[Link]|
|pibCopia|[Link](https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Proyecto_G3_202314/blob/main/Entendimiento_Datos/EntendimientoDatos-divipola_pib.ipynb)|
|divipolaCopia|[Link](https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Proyecto_G3_202314/blob/main/Entendimiento_Datos/EntendimientoDatos-divipola_pib.ipynb)|


## Análisis requeridos o inferidos:
#### Análisis 1
1. Visualizar el número de pasajeros transportados (entrantes y salientes) en un rango de fechas.
2. Visualizar el número de pasajeros transportados (entrantes y salientes) en un rango de fechas de aeropuertos Internacionales a aeropuertos en Colombia o entre aeropuertos nacionales.
3. Visualizar el número de pasajeros transportados (entrantes y salientes) en un rango de fechas por departamento y país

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


##  Terminación, comunicación y evaluación del proyecto final

| Tema analítico | Análisis requerido o inferidos | Categoría de Análisis | Procesos de negocio | Fuentes de datos |
|----------------|--------------------------------|-----------------------|---------------------|------------------|
| Cambios y actualizaciones en aeropuertos de Colombia| Análisis 1: <br> a. Identificar los aeropuertos con el mayor número de cambios registrados en un rango de fechas. <br> b. Visualizar la duración promedio de los cambios en los aeropuertos (tiempo entre fechaInicio y fechaFinal). <br> c. Identificar qué aeropuertos han tenido cambios más recientes. <br> d. Comparar el número de vuelos de origen en aeropuertos con mayor número de cambios vs aeropuertos con menor número de cambios. | Tablero de control | Actualizaciones, modificaciones y cambios en la infraestructura de los aeropuertos de Colombia. | Aeropuertos, HechoHistoriaCambios, MiniDimensionAeropuerto.|
|Historia de los Vuelos| Análisis 1: <br> a. Cantidad maxima de vuelos por municipio <br> b. Promedio de Pasajeros <br> c. Cantidad de vuelos por departamento.| Tablero de Control| Promedio de Vuelos por Departamento y Municipio, Promedio de Pasajeros|GeografiaConDemografia, Aeropuertos, HechoVuelo, Fecha|

Mockup 1 - Cambios y Actualizaciones de Aeropuertos:

![imagen](https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Proyecto_G3_202314/assets/98674577/82595a29-f7a6-4729-bb8e-6554f00639e9)

Consulta de Datos:
```sql
SELECT 
    A.sigla AS Aeropuerto_Sigla,
    A.nombre AS Aeropuerto_Nombre,
    HC.cambios AS Numero_Cambios,
    STR_TO_DATE(HC.fechaInicio, '%Y%m%d') AS fechaInicio,
    STR_TO_DATE(HC.fechaFinal, '%Y%m%d') AS fechaFinal,
    DATEDIFF(HC.fechaFinal, HC.fechaInicio) AS Duracion_Dias_Para_Cambios,
    MAX(HC.fechaFinal) AS Ultimo_Cambio,
    MDA.rangoNumeroVuelosOrigen AS Rango_Numero_Vuelos_Origen
FROM Aeropuertos A
LEFT JOIN HechoHistoriaCambios HC ON A.sigla = HC.ID_Aeropuerto_T
LEFT JOIN MiniDimensionAeropuerto_B MDA ON A.sigla = MDA.siglaAeropuerto
GROUP BY A.sigla, A.nombre, MDA.rangoNumeroVuelosOrigen, HC.cambios, HC.fechaFinal, HC.fechaInicio
ORDER BY Numero_Cambios DESC;
```

Tablero 1 - lookerstudio: [Link](https://lookerstudio.google.com/reporting/77d1eacf-0792-4c52-a080-6cce84aa73f4)

Mockup 2 -  Historia de Vuelos:

![imagen](![Tablero de Datos Entrega Grupal](https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Proyecto_G3_202314/assets/99555349/291c60f3-a292-4f5c-a1cd-37383807207d)

Consulta de Datos:
```sql


 SELECT  
    G.nombreMunicipio AS NombreMunicipio,
    G.nombreDepartamento AS NombreDepartamento,
    A.nombre AS NombreAeropuerto,
    H.pasajeros AS NumeroPasajarosPorVuelo, 
    F.descripcion AS FechaVuelo
FROM  
    Proyecto_G3_202314.GeografiaConDemografia AS G
left JOIN
    Proyecto_G3_202314.Aeropuertos AS A ON G.nombreMunicipio = A.municipio 
left JOIN
    Proyecto_G3_202314.HechoVuelo AS H ON A.ID_Aeropuerto_DWH = H.idAeropuertoDestino_DWH
left JOIN
    Proyecto_G3_202314.Fecha AS F ON H.idFecha = F.idFecha
```
Tablero 2- lookerstudio: [Link](https://lookerstudio.google.com/reporting/c380fe12-cfb9-4049-8eca-73596864ebbc)
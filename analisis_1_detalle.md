Eventos y festivales destacados en algunas de las ciudades más importantes del país (Colombia): 

- Barranquilla: El Carnaval de Barranquilla es uno de los más grandes y famosos de Colombia. Se celebra en febrero y es conocido por sus coloridos desfiles, danzas, música y disfraces. Barranquilla también alberga el Festival Internacional de Cine de Barranquilla y el Festival de la Cerveza.

- Medellín: La Feria de las Flores es uno de los eventos más importantes de Medellín y se celebra en agosto. Incluye desfiles de flores, conciertos, eventos culturales y exposiciones de arte. Además, la ciudad es conocida por su iluminación navideña en diciembre.

- Cartagena: El Festival Internacional de Música de Cartagena es un evento destacado que reúne a músicos y artistas de renombre de todo el mundo. También se celebra el Festival de Cine de Cartagena y el Festival Internacional de Danza de Cartagena.

- Bogotá: La capital de Colombia alberga eventos como el Festival Iberoamericano de Teatro, el Festival de Rock al Parque (uno de los festivales de rock más grandes de América Latina) y la Feria Internacional del Libro de Bogotá.

- Cali: Cali es famosa por su Feria de Cali, que se lleva a cabo en diciembre y celebra la cultura y la música salsa. También alberga el Festival Mundial de Salsa, que atrae a amantes de la salsa de todo el mundo.

- Santa Marta: Además del Carnaval de Negros y Blancos en Pasto, Santa Marta cuenta con el Festival Nacional del Mar, que celebra la relación de la ciudad con el mar y ofrece actividades náuticas y culturales.

- Cúcuta: El Festival de la Cumbia es un evento importante que se celebra en Cúcuta en honor a la cumbia, un género musical y danza tradicional de la región.

Aqui algunas consultas SQL para dar respuesta al caso de estudio: 


- Consulta para Barranquilla (Carnaval de Barranquilla)
```
SELECT
    `vuelosCopia2`.`ano`,
    `vuelosCopia2`.`mes`,
    SUM(`vuelosCopia2`.`pasajeros`) AS Total_Pasajeros_Barranquilla
FROM
    `ProyectoTransaccional`.`vuelosCopia2`
WHERE
    `vuelosCopia2`.`origen` IN ('BOG', 'MDE', 'CLO', 'BAQ', 'CTG') -- Ciudades de origen
    AND `vuelosCopia2`.`destino` = 'BAQ' -- Ciudad de destino (Barranquilla)
    AND `vuelosCopia2`.`mes` in (2) -- Mes del Carnaval de Barranquilla
GROUP BY
    `vuelosCopia2`.`ano`, `vuelosCopia2`.`mes`;
```
![Alt text](image-3.png)

- Consulta para Medellín (Feria de las Flores)
```
SELECT
    `vuelosCopia2`.`ano`,
    `vuelosCopia2`.`mes`,
    SUM(`vuelosCopia2`.`pasajeros`) AS Total_Pasajeros_Medellin
FROM
    `ProyectoTransaccional`.`vuelosCopia2`
WHERE
    `vuelosCopia2`.`origen` IN ('BOG', 'CLO', 'CTG', 'SMR', 'BAQ') -- Ciudades de origen
    AND `vuelosCopia2`.`destino` = 'MDE' -- IATA de Medellín
    AND `vuelosCopia2`.`mes` in (8) -- Agosto (mes de la Feria de las Flores en Medellín)
GROUP BY
    `vuelosCopia2`.`ano`, `vuelosCopia2`.`mes`;
```
![Alt text](image-4.png)

- Consulta para Cartagena (Festival Internacional de Música de Cartagena)
```
SELECT
    `vuelosCopia2`.`ano`,
    `vuelosCopia2`.`mes`,
    SUM(`vuelosCopia2`.`pasajeros`) AS Total_Pasajeros_Cartagena
FROM
    `ProyectoTransaccional`.`vuelosCopia2`
WHERE
    `vuelosCopia2`.`origen` IN ('BOG', 'MDE', 'CLO', 'SMR', 'BAQ')  -- Ciudades de origen
    AND `vuelosCopia2`.`destino` = 'CTG' -- IATA de Cartagena
    AND `vuelosCopia2`.`mes` in (1) -- Enero (mes del Festival Internacional de Música en Cartagena)
GROUP BY
    `vuelosCopia2`.`ano`, `vuelosCopia2`.`mes`;
```
![Alt text](image-5.png)


- Consulta para Semana Santa en Bogotá
```
SELECT
    `vuelosCopia2`.`ano`,
    `vuelosCopia2`.`mes`,
    SUM(`vuelosCopia2`.`pasajeros`) AS Total_Pasajeros_Bogota
FROM
    `ProyectoTransaccional`.`vuelosCopia2`
WHERE
    `vuelosCopia2`.`origen` IN ('CTG', 'MDE', 'CLO', 'SMR', 'BAQ')  -- Ciudades de origen
    AND `vuelosCopia2`.`destino` = 'BOG' -- IATA de Bogota
    AND `vuelosCopia2`.`mes` in (3,4) -- Considera los meses de marzo y abril para abarcar la Semana Santa
GROUP BY
    `vuelosCopia2`.`ano`, `vuelosCopia2`.`mes`;
```

![Alt text](image-6.png)


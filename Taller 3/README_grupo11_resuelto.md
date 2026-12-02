# Solución propuesta · Grupo 11

**Integrantes**
- Ramirez Castaño Ethan Steven
- Payan Lopez Joan Esteban
- Rivas Caicedo Laura Valentina

## Consultas sobre la carga original

### Pregunta 1. Países y territorios con sus códigos internacionales

Liste los países y territorios con sus códigos ISO de dos y tres caracteres, ordenados alfabéticamente por nombre.

```sql
SELECT
    nombre,
    codigo_iso2,
    codigo_iso3
FROM pais
ORDER BY nombre ASC;
```

**Explicación:** se consulta directamente la tabla `pais`, porque allí se almacenan el nombre y los dos códigos internacionales. `ORDER BY nombre ASC` organiza los resultados alfabéticamente de forma ascendente.

### Pregunta 2. Todas las divisiones administrativas junto con sus ciudades

Incluya también las divisiones que todavía no tengan ciudades registradas.

```sql
SELECT
    p.nombre AS pais,
    d.nombre AS division_administrativa,
    d.tipo,
    c.nombre AS ciudad,
    c.codigo_divipola
FROM departamento AS d
INNER JOIN pais AS p
    ON d.id_pais = p.id_pais
LEFT JOIN ciudad AS c
    ON d.id_departamento = c.id_departamento
ORDER BY
    p.nombre,
    d.nombre,
    c.nombre;
```

**Explicación:** se relacionan `departamento`, `pais` y `ciudad` mediante sus llaves. Se utiliza `LEFT JOIN` entre departamentos y ciudades para conservar todas las divisiones administrativas, incluso cuando no tengan ciudades; en esos casos, las columnas de ciudad aparecerán como `NULL`.

### Pregunta 3. Países con más de veinte divisiones administrativas

```sql
SELECT
    p.nombre AS pais,
    COUNT(d.id_departamento) AS cantidad_divisiones
FROM pais AS p
INNER JOIN departamento AS d
    ON p.id_pais = d.id_pais
GROUP BY
    p.id_pais,
    p.nombre
HAVING COUNT(d.id_departamento) > 20
ORDER BY cantidad_divisiones DESC;
```

**Explicación:** se agrupan las divisiones por país y se cuentan con `COUNT`. La cláusula `HAVING` filtra los países cuya cantidad de divisiones es superior a veinte.

**Resultado esperado con la carga original:**

| País | Cantidad de divisiones |
|---|---:|
| Colombia | 33 |
| Perú | 25 |
| Ecuador | 24 |

### Pregunta 4. Cantidad de divisiones de cada tipo en cada país

```sql
SELECT
    p.nombre AS pais,
    COALESCE(d.tipo, 'Sin divisiones registradas') AS tipo_division,
    COUNT(d.id_departamento) AS cantidad
FROM pais AS p
LEFT JOIN departamento AS d
    ON p.id_pais = d.id_pais
GROUP BY
    p.id_pais,
    p.nombre,
    d.tipo
ORDER BY
    p.nombre,
    tipo_division;
```

**Explicación:** se utiliza `LEFT JOIN` para conservar también los países que no tengan divisiones registradas. `GROUP BY` agrupa por país y tipo de división, mientras que `COUNT` cuenta los registros. `COALESCE` muestra un texto cuando el país no tiene divisiones.

**Comprobación de los países que sí tienen divisiones en la carga original:**

| País | Tipo | Cantidad |
|---|---|---:|
| Colombia | Departamento | 32 |
| Colombia | Distrito Capital | 1 |
| Perú | Departamento | 24 |
| Perú | Provincia Constitucional | 1 |
| Ecuador | Provincia | 24 |

## Preparación común C1 a C9

Ejecute estos pasos en el orden indicado. Los pasos C1 a C6 modifican la estructura; C7 a C9 modifican los registros.

### C1. Agregar población estimada

```sql
ALTER TABLE ciudad
ADD COLUMN poblacion INT UNSIGNED NULL;

DESCRIBE ciudad;
```

La columna admite números enteros no negativos y permite `NULL` cuando no se conoce la población.

### C2. Agregar superficie en kilómetros cuadrados

```sql
ALTER TABLE ciudad
ADD COLUMN superficie_km2 DECIMAL(12,2) NULL,
ADD CONSTRAINT chk_ciudad_superficie
CHECK (superficie_km2 IS NULL OR superficie_km2 > 0);

DESCRIBE ciudad;
```

La restricción permite dejar la superficie en `NULL`, pero si se registra un valor, este debe ser mayor que cero.

### C3. Agregar estado activo o inactivo

```sql
ALTER TABLE ciudad
ADD COLUMN activo BOOLEAN NOT NULL DEFAULT TRUE;

DESCRIBE ciudad;
```

Los registros existentes quedan activos y los nuevos también quedan activos por defecto.

### C4. Agregar año de referencia

```sql
ALTER TABLE ciudad
ADD COLUMN año_referencia YEAR NULL;

DESCRIBE ciudad;
```

El año puede quedar en `NULL` cuando se desconozca.

### C5. Ampliar el nombre de la ciudad a 200 caracteres

```sql
ALTER TABLE ciudad
MODIFY COLUMN nombre VARCHAR(200) NOT NULL;

DESCRIBE ciudad;
```

Se conserva la condición `NOT NULL` del atributo.

### C6. Crear y eliminar el atributo temporal de observaciones

```sql
ALTER TABLE departamento
ADD COLUMN observaciones VARCHAR(250) NULL;

DESCRIBE departamento;

ALTER TABLE departamento
DROP COLUMN observaciones;

DESCRIBE departamento;
```

La primera comprobación permite verificar que se creó el atributo. La segunda permite verificar que se eliminó sin borrar los demás datos.

### C7. Actualizar población, superficie y año de las diez ciudades

```sql
UPDATE ciudad
SET
    poblacion = CASE codigo_divipola
        WHEN '05001' THEN 2500000
        WHEN '05088' THEN 550000
        WHEN '76001' THEN 2200000
        WHEN '76109' THEN 310000
        WHEN '76520' THEN 350000
        WHEN '76834' THEN 210000
        WHEN '27001' THEN 130000
        WHEN '19001' THEN 320000
        WHEN '52001' THEN 400000
        WHEN '52356' THEN 115000
    END,
    superficie_km2 = CASE codigo_divipola
        WHEN '05001' THEN 380.00
        WHEN '05088' THEN 150.00
        WHEN '76001' THEN 560.00
        WHEN '76109' THEN 6078.00
        WHEN '76520' THEN 1160.00
        WHEN '76834' THEN 910.00
        WHEN '27001' THEN 3300.00
        WHEN '19001' THEN 512.00
        WHEN '52001' THEN 1100.00
        WHEN '52356' THEN 1700.00
    END,
    año_referencia = 2026
WHERE codigo_divipola IN (
    '05001', '05088', '76001', '76109', '76520',
    '76834', '27001', '19001', '52001', '52356'
);

SELECT
    nombre,
    codigo_divipola,
    poblacion,
    superficie_km2,
    año_referencia
FROM ciudad
WHERE codigo_divipola IN (
    '05001', '05088', '76001', '76109', '76520',
    '76834', '27001', '19001', '52001', '52356'
)
ORDER BY nombre;
```

### C8. Crear la división administrativa Zona de Pruebas

```sql
INSERT INTO departamento (
    id_pais,
    codigo_iso3166_2,
    codigo_local,
    nombre,
    tipo
)
SELECT
    id_pais,
    'CO-ZPR',
    NULL,
    'Zona de Pruebas',
    'Zona experimental'
FROM pais
WHERE codigo_iso2 = 'CO';

SELECT
    d.codigo_iso3166_2,
    d.nombre,
    d.codigo_local,
    d.tipo,
    p.nombre AS pais
FROM departamento AS d
INNER JOIN pais AS p
    ON d.id_pais = p.id_pais
WHERE d.codigo_iso3166_2 = 'CO-ZPR';
```

### C9. Crear Puerto Laboratorio y Villa Ensayo

```sql
INSERT INTO ciudad (
    id_departamento,
    codigo_divipola,
    nombre,
    poblacion,
    superficie_km2,
    año_referencia
)
SELECT
    id_departamento,
    NULL,
    'Puerto Laboratorio',
    12000,
    40.00,
    2026
FROM departamento
WHERE codigo_iso3166_2 = 'CO-ZPR';

INSERT INTO ciudad (
    id_departamento,
    codigo_divipola,
    nombre,
    poblacion,
    superficie_km2,
    año_referencia
)
SELECT
    id_departamento,
    NULL,
    'Villa Ensayo',
    8000,
    25.00,
    2026
FROM departamento
WHERE codigo_iso3166_2 = 'CO-ZPR';

SELECT
    c.nombre,
    c.codigo_divipola,
    c.poblacion,
    c.superficie_km2,
    c.año_referencia,
    d.nombre AS division_administrativa
FROM ciudad AS c
INNER JOIN departamento AS d
    ON c.id_departamento = d.id_departamento
WHERE d.codigo_iso3166_2 = 'CO-ZPR';
```

## Consultas de análisis después de la preparación común

### Pregunta 5. Ciudad o ciudades con la mayor población conocida

La consulta debe incluir todos los empates y excluir las poblaciones desconocidas.

```sql
SELECT
    nombre AS ciudad,
    poblacion
FROM ciudad
WHERE poblacion IS NOT NULL
  AND poblacion = (
      SELECT MAX(poblacion)
      FROM ciudad
      WHERE poblacion IS NOT NULL
  );
```

**Explicación:** la subconsulta obtiene la población máxima entre los registros que tienen un valor conocido. La consulta principal devuelve todas las ciudades que coincidan con ese máximo, por lo que también contempla posibles empates.

**Resultado esperado después de C7:** Medellín, con 2500000 habitantes.

### Pregunta 6. Ciudades cuya población supera el promedio de su departamento

```sql
WITH promedios AS (
    SELECT
        id_departamento,
        AVG(poblacion) AS promedio_departamento
    FROM ciudad
    WHERE poblacion IS NOT NULL
    GROUP BY id_departamento
)
SELECT
    d.nombre AS departamento,
    c.nombre AS ciudad,
    c.poblacion,
    ROUND(p.promedio_departamento, 2) AS promedio_departamento
FROM ciudad AS c
INNER JOIN departamento AS d
    ON c.id_departamento = d.id_departamento
INNER JOIN promedios AS p
    ON c.id_departamento = p.id_departamento
WHERE c.poblacion IS NOT NULL
  AND c.poblacion > p.promedio_departamento
ORDER BY
    d.nombre,
    c.nombre;
```

**Explicación:** primero se calcula el promedio de población conocida por departamento mediante una expresión `WITH` (CTE). Después se relaciona ese promedio con las ciudades de su departamento. Finalmente, se muestran únicamente las ciudades cuya población es estrictamente superior al promedio correspondiente.

**Resultado esperado con los datos de práctica:**

- Antioquia: Medellín.
- Valle del Cauca: Cali.
- Nariño: Pasto.

Las ciudades que tengan la misma población que el promedio de su departamento no aparecen, porque la condición utiliza `>` y no `>=`.

## Operaciones de mantenimiento

### Pregunta 7. Cambiar a 2027 el año de referencia de las ciudades del Valle del Cauca

Primero, consulte los registros antes de modificarlos:

```sql
SELECT
    c.nombre,
    c.poblacion,
    c.superficie_km2,
    c.año_referencia,
    d.nombre AS departamento
FROM ciudad AS c
INNER JOIN departamento AS d
    ON c.id_departamento = d.id_departamento
WHERE d.codigo_iso3166_2 = 'CO-VAC'
  AND c.poblacion IS NOT NULL
  AND c.superficie_km2 IS NOT NULL;
```

Realice la actualización:

```sql
UPDATE ciudad AS c
INNER JOIN departamento AS d
    ON c.id_departamento = d.id_departamento
SET c.año_referencia = 2027
WHERE d.codigo_iso3166_2 = 'CO-VAC'
  AND c.poblacion IS NOT NULL
  AND c.superficie_km2 IS NOT NULL;
```

Compruebe los resultados después del cambio:

```sql
SELECT
    c.nombre,
    c.poblacion,
    c.superficie_km2,
    c.año_referencia,
    d.nombre AS departamento
FROM ciudad AS c
INNER JOIN departamento AS d
    ON c.id_departamento = d.id_departamento
WHERE d.codigo_iso3166_2 = 'CO-VAC'
  AND c.poblacion IS NOT NULL
  AND c.superficie_km2 IS NOT NULL;
```

**Explicación:** se actualiza únicamente el año de referencia de las ciudades que pertenecen al Valle del Cauca y que tienen población y superficie conocidas. Los demás atributos permanecen sin modificaciones.

### Pregunta 8. Eliminar temporalmente ciudades colombianas que comienzan por «San» y tienen población desconocida

Esta operación debe hacerse en una copia desechable. También se puede documentar mediante una transacción y `ROLLBACK`, para demostrar el resultado de la eliminación sin conservar los cambios.

**1. Identificar los registros que cumplen la condición:**

```sql
SELECT
    c.id_ciudad,
    c.nombre,
    c.poblacion,
    d.nombre AS departamento,
    p.nombre AS pais
FROM ciudad AS c
INNER JOIN departamento AS d
    ON c.id_departamento = d.id_departamento
INNER JOIN pais AS p
    ON d.id_pais = p.id_pais
WHERE p.codigo_iso2 = 'CO'
  AND c.nombre LIKE 'San%'
  AND c.poblacion IS NULL;
```

**2. Iniciar la transacción y eliminar los registros:**

```sql
START TRANSACTION;

DELETE c
FROM ciudad AS c
INNER JOIN departamento AS d
    ON c.id_departamento = d.id_departamento
INNER JOIN pais AS p
    ON d.id_pais = p.id_pais
WHERE p.codigo_iso2 = 'CO'
  AND c.nombre LIKE 'San%'
  AND c.poblacion IS NULL;

SELECT ROW_COUNT() AS registros_eliminados;
```

**3. Comprobar temporalmente que los registros ya no aparecen:**

```sql
SELECT
    c.id_ciudad,
    c.nombre,
    c.poblacion,
    d.nombre AS departamento
FROM ciudad AS c
INNER JOIN departamento AS d
    ON c.id_departamento = d.id_departamento
INNER JOIN pais AS p
    ON d.id_pais = p.id_pais
WHERE p.codigo_iso2 = 'CO'
  AND c.nombre LIKE 'San%'
  AND c.poblacion IS NULL;
```

**4. Restaurar los registros mediante `ROLLBACK`:**

```sql
ROLLBACK;
```

**5. Verificar que los registros originales volvieron a aparecer:**

```sql
SELECT
    c.id_ciudad,
    c.nombre,
    c.poblacion,
    d.nombre AS departamento
FROM ciudad AS c
INNER JOIN departamento AS d
    ON c.id_departamento = d.id_departamento
INNER JOIN pais AS p
    ON d.id_pais = p.id_pais
WHERE p.codigo_iso2 = 'CO'
  AND c.nombre LIKE 'San%'
  AND c.poblacion IS NULL;
```

**Explicación:** la transacción permite ejecutar la eliminación y comprobar temporalmente sus efectos. `ROLLBACK` revierte los cambios realizados desde `START TRANSACTION`, restaurando los registros eliminados. En la carga original de ciudades, los registros que cumplen esta condición son San Andrés y San José del Guaviare, siempre que no se les haya asignado población.


# Analisis de Ventas

![AgropecuariaBCO1](https://github.com/user-attachments/assets/4dcce597-7243-4f55-a467-ae238028ff56)

***

## Introducción

Este proyecto forma parte del **bootcamp de análisis de datos en Unicorn Academy** 🎓. En resumen, el proyecto consta del analisis de ventas de la empresa  Agropecuaria Unicorn, usando herramientas como SQL para el análisis, Power BI para la visualización y GitHub para la documentación.

## 1. Objetivos del Proyecto

Este proyecto busca demostrar competencias en manejo de datos, modelado relacional y visualización mediante:
- Creación de una base de datos en MySQL desde cero.
- Procesamiento de datos mediante consultas SQL.
- Aplicación de métricas avanzadas DAX en Power BI.
- Diseño de un dashboard interactivo para dar visibilidad de la informacion y dar soporte a la toma de decisiones.
- Análisis del 1er periodo de Ventas para identificar oportunidades en el desempeño comercial de la empresa.

---

## 2. Metodología: Guia paso a paso

### Paso 1: Extracción de Datos
Los datos fueron obtenidos de una base real y anonimizados usando alias generados mediante un script en Python usando la librería `itertools`.

```python
import itertools
import csv

# leer archivos .csv
def read_names_from_csv(filename):
    names = []
    try:
                 # Cambio de encoding para que lea caracteres latinos
        with open(filename, mode='r', encoding='ISO-8859-1') as file:  
            reader = csv.reader(file)
            for row in reader:
                # Asumo que cada registro tiene un solo nombre
                names.append(row[0].strip())
    except UnicodeDecodeError as e:
        print(f"Error reading {filename}: {e}")
    return names

# Leer primero nombres y luego apellitos en cada .csv
first_names = read_names_from_csv('Names.csv')
last_names = read_names_from_csv('LastNames.csv')

# Generar combinaciones entre ambos listados
combinations = list(itertools.product(first_names, last_names))

# Imprima las combinaciones
for combo in combinations:
    print(f"{combo[0]} {combo[1]}")
```

### Paso 2: Creación de la Base de Datos y Carga de registros
Se creó una base de datos en MySQL con un esquema relacional bien estructurado.

📌 **Archivo SQL:** [`ETL_Script_Agropecuaria.sql`](https://github.com/ClaudiaSofiaChavez/Proyecto_Integrador_Unicorn/blob/67876cfa182007a5c1a3281e4080e335539680b5/SQL/ETL_Script_Agropecuaria.sql)

```sql
# Creando la base de datos
CREATE database agropecuaria_unicorn;

# Creando tabla inicial sin limpiar
CREATE TABLE agropecuaria_unicorn.data_ventas (
    punto_venta VARCHAR (30),
    Ciudad VARCHAR (20),
    vendedor VARCHAR (30),
    fecha_Venta TEXT,
    Vencimiento TEXT,
    Condicion VARCHAR (10),
    cliente VARCHAR (30),
    cliente_tipo VARCHAR (25),
    tipo_facturacion VARCHAR (10),
    doc_serie INT,
    doc_numero INT,
    producto VARCHAR (40),
    linea_prod VARCHAR (15),
    familia_prod VARCHAR (25),
    categoria_prod VARCHAR (20),
    precio_kg_MXN DOUBLE,
    unidades INT,
    kilos DOUBLE,
    facturado_bruto_MXN DOUBLE,
    descuento_MXN DOUBLE,
    facturado_neto_MXN DOUBLE,
    id_descuento INT,
    descuento_nombre VARCHAR (10)
);

# Importando datos a tabla inicial total (Ejemplo de 5 registros)
INSERT INTO agropecuaria_unicorn.data_ventas(punto_venta,Ciudad,vendedor,fecha_Venta,Vencimiento,fecha_Venta,Vencimiento,Condicion,cliente,cliente_tipo,tipo_facturacion,doc_serie,doc_numero,producto,linea_prod,familia_prod,categoria_prod,precio_kg_MXN,unidades,kilos,facturado_bruto_MXN,descuento_MXN,facturado_neto_MXN,id_descuento,descuento_nombre)
VALUES ('39 Almacen Veracruz','Veracruz','501 Orion Vilma','1/01/2024','8/01/2024','1/1/2024','8/1/2024','CREDITO 7','ELAS699 Eli Macias','221 DISTRIBUIDORES','Factura',695,11701,'3723 COGOTE BONELESS','CERDO','CORTES','COGOTE',36.10,360,'1,043.60','37,673.96','1,127.09','36,546.87',680,'DCTO. HANN');
INSERT INTO agropecuaria_unicorn.data_ventas(punto_venta,Ciudad,vendedor,fecha_Venta,Vencimiento,fecha_Venta,Vencimiento,Condicion,cliente,cliente_tipo,tipo_facturacion,doc_serie,doc_numero,producto,linea_prod,familia_prod,categoria_prod,precio_kg_MXN,unidades,kilos,facturado_bruto_MXN,descuento_MXN,facturado_neto_MXN,id_descuento,descuento_nombre)
VALUES ('39 Almacen Veracruz','Veracruz','501 Orion Vilma','1/01/2024','8/01/2024','1/1/2024','8/1/2024','CREDITO 7','IVOS900 Ivy Ramos','222 RESTAURANTES','Boleta',695,55123,'3723 COGOTE BONELESS','CERDO','CORTES','COGOTE',36.10,2363,'6,772.70','244,494.47','7,314.52','237,179.95',680,'DCTO. HANN');
INSERT INTO agropecuaria_unicorn.data_ventas(punto_venta,Ciudad,vendedor,fecha_Venta,Vencimiento,fecha_Venta,Vencimiento,Condicion,cliente,cliente_tipo,tipo_facturacion,doc_serie,doc_numero,producto,linea_prod,familia_prod,categoria_prod,precio_kg_MXN,unidades,kilos,facturado_bruto_MXN,descuento_MXN,facturado_neto_MXN,id_descuento,descuento_nombre)
VALUES ('39 Almacen Veracruz','Veracruz','501 Orion Vilma','1/01/2024','8/01/2024','1/1/2024','8/1/2024','CREDITO 7','IVOS900 Ivy Ramos','222 RESTAURANTES','Boleta',695,55124,'3723 COGOTE BONELESS','CERDO','CORTES','COGOTE',36.10,240,'673.80','24,324.18','727.70','23,596.48',680,'DCTO. HANN');
INSERT INTO agropecuaria_unicorn.data_ventas(punto_venta,Ciudad,vendedor,fecha_Venta,Vencimiento,fecha_Venta,Vencimiento,Condicion,cliente,cliente_tipo,tipo_facturacion,doc_serie,doc_numero,producto,linea_prod,familia_prod,categoria_prod,precio_kg_MXN,unidades,kilos,facturado_bruto_MXN,descuento_MXN,facturado_neto_MXN,id_descuento,descuento_nombre)
VALUES ('39 Almacen Veracruz','Veracruz','501 Orion Vilma','1/01/2024','8/01/2024','1/1/2024','8/1/2024','CREDITO 7','AYNI379 Ayla Mamani','223 PUBLICO GENERAL','Factura',695,11702,'3723 COGOTE BONELESS','CERDO','CORTES','COGOTE',36.10,90,'265.25','9,575.53','286.47','9,289.06',680,'DCTO. HANN');
INSERT INTO agropecuaria_unicorn.data_ventas(punto_venta,Ciudad,vendedor,fecha_Venta,Vencimiento,fecha_Venta,Vencimiento,Condicion,cliente,cliente_tipo,tipo_facturacion,doc_serie,doc_numero,producto,linea_prod,familia_prod,categoria_prod,precio_kg_MXN,unidades,kilos,facturado_bruto_MXN,descuento_MXN,facturado_neto_MXN,id_descuento,descuento_nombre)
VALUES ('39 Almacen Veracruz','Veracruz','501 Orion Vilma','1/01/2024','8/01/2024','1/1/2024','8/1/2024','CREDITO 7','IVOS900 Ivy Ramos','222 RESTAURANTES','Boleta',695,55126,'3990 LOMO DE CERDO','CERDO','CORTES','LOMO',37.80,406,'1,099.20','41,549.76','1,187.14','40,362.62',680,'DCTO. HANN');

# Verificando cantidad de registros (Total 158,219)
SELECT
Count(punto_venta) AS 'Total registros'
FROM agropecuaria_unicorn.data_ventas;
```

### Paso 3: Creacion de tablas, limpieza y Transformación de Datos
- Creación de tablas a partir de la tabla inicial con datos crudos.
- Corrección de valores nulos, duplicados y errores en datos.
- Normalización de datos mediante consultas SQL.
- Estandarización de formatos de fecha y moneda.

📌 **Archivo SQL:** [`ETL_Script_Agropecuaria.sql`](https://github.com/ClaudiaSofiaChavez/Proyecto_Integrador_Unicorn/blob/67876cfa182007a5c1a3281e4080e335539680b5/SQL/ETL_Script_Agropecuaria.sql)

#### 3.1. Creando tablas:

Tabla 1: `Punto de Venta`
```sql
CREATE TABLE agropecuaria_unicorn.punto_venta AS
SELECT distinct
CAST(TRIM(LEFT(punto_venta,LOCATE(' ',punto_venta))) AS UNSIGNED) AS PV_id,
TRIM(MID(punto_venta,LOCATE(' ',punto_venta), 100)) AS punto_venta,
ciudad
FROM agropecuaria_unicorn.data_ventas
ORDER BY CAST(TRIM(LEFT(punto_venta,LOCATE(' ',punto_venta))) AS UNSIGNED);

# Estableciendo primary key en tabla punto_venta
ALTER TABLE agropecuaria_unicorn.punto_venta ADD PRIMARY KEY (PV_id);

```

Tabla 2: `Vendedores`
```sql
CREATE TABLE agropecuaria_unicorn.vendedor AS
SELECT distinct
CAST(TRIM(LEFT(vendedor, 3)) AS UNSIGNED) AS id_vendedor,
TRIM(MID(vendedor, 5, 100)) AS nombre_vendedor
FROM agropecuaria_unicorn.data_ventas
ORDER BY CAST(TRIM(LEFT(vendedor, 3)) AS UNSIGNED);

# Estableciendo primary key en tabla vendedor
ALTER TABLE agropecuaria_unicorn.vendedor ADD PRIMARY KEY (id_vendedor);
```

Tabla 3: `Clientes`
```sql
CREATE TABLE agropecuaria_unicorn.cliente AS
SELECT distinct
TRIM(LEFT(cliente, 7)) AS id_cliente,
TRIM(MID(cliente, 9, 100)) AS nombre_cliente,
CAST(TRIM(LEFT(cliente_tipo, 3)) AS UNSIGNED) AS id_cliente_tipo
FROM agropecuaria_unicorn.data_ventas
ORDER BY TRIM(LEFT(cliente, 7));

# Estableciendo primary key en tabla cliente
ALTER TABLE agropecuaria_unicorn.cliente ADD PRIMARY KEY (id_cliente);
```

Tabla 4: `Tipo Cliente`
```sql
CREATE TABLE agropecuaria_unicorn.cliente_tipo AS
SELECT distinct
CAST(TRIM(LEFT(cliente_tipo, 3)) AS UNSIGNED) AS id_cliente_tipo,
TRIM(MID(cliente_tipo, 5, 50)) AS cliente_tipo
FROM agropecuaria_unicorn.data_ventas
ORDER BY CAST(TRIM(LEFT(cliente_tipo, 3)) AS UNSIGNED);

# Estableciendo primary key en tabla cliente tipo
ALTER TABLE agropecuaria_unicorn.cliente_tipo ADD PRIMARY KEY (id_cliente_tipo);
```

Tabla 5: `Productos`
```sql
CREATE TABLE agropecuaria_unicorn.productos AS
SELECT distinct
CAST(TRIM(LEFT(producto, 4)) AS UNSIGNED) AS sku_producto,
linea_prod,
familia_prod,
categoria_prod,
TRIM(MID(producto, 6, 100)) AS producto
FROM agropecuaria_unicorn.data_ventas
ORDER BY linea_prod, familia_prod, categoria_prod, TRIM(MID(producto, 6, 100));

# Estableciendo primary key en tabla productos
ALTER TABLE agropecuaria_unicorn.productos ADD PRIMARY KEY (sku_producto);
```

Tabla 6: `Descuentos`
```sql
CREATE TABLE agropecuaria_unicorn.descuentos AS
SELECT distinct
id_descuento AS id_dcto,
descuento_nombre AS dcto_nombre
FROM agropecuaria_unicorn.data_ventas
ORDER BY id_descuento;

# Estableciendo primary key en tabla cliente tipo
ALTER TABLE agropecuaria_unicorn.descuentos ADD PRIMARY KEY (id_dcto);
```

#### 3.2. Modificando tablas:
```sql
# Creando columna pv_tipo
ALTER TABLE agropecuaria_unicorn.punto_venta
ADD COLUMN pv_tipo VARCHAR(10);

# Llenando columna pv_tipo (Tienda, Almacen)
UPDATE agropecuaria_unicorn.punto_venta
SET pv_tipo = LEFT(punto_venta, LOCATE(' ', punto_venta));
```

#### 3.3. Corrigiendo errores, estandarizando datos:

```sql
# Corregimos caracteres especiales en tres nombres
UPDATE agropecuaria_unicorn.punto_venta
SET punto_venta = 'Almacen Zacatecas'
WHERE Pv_id = 125;

UPDATE agropecuaria_unicorn.punto_venta
SET punto_venta = 'Tienda Guzman'
WHERE Pv_id = 134;

UPDATE agropecuaria_unicorn.punto_venta
SET punto_venta = 'Tienda Obregon'
WHERE Pv_id = 171;


# Corrigiendo nombre de familia producto
UPDATE agropecuaria_unicorn.productos
SET familia_prod = 'PIEZAS'
WHERE familia_prod = 'TROZADO';

UPDATE agropecuaria_unicorn.productos
SET familia_prod = 'FILETES CERDO'
WHERE familia_prod = 'CHULETAS';

UPDATE agropecuaria_unicorn.productos
SET familia_prod = 'POLLO COMPLETO'
WHERE familia_prod = 'POLLO';


# Corregiendo facturado_neto negativo a 0 MXN
UPDATE agropecuaria_unicorn.data_ventas
SET facturado_neto_MXN = 0
WHERE facturado_neto_MXN < 0;


# Corrigiendo errores vendedor 515 y 545
UPDATE agropecuaria_unicorn.data_ventas
SET vendedor = '515 Venta Directa'
WHERE TRIM(LEFT(vendedor, 3)) = 515;

UPDATE agropecuaria_unicorn.data_ventas
SET vendedor = '545 Venta Directa Almacen'
WHERE TRIM(LEFT(vendedor, 3)) = 545;


# Corrigiendo errores en descuentos antes de crear tabla(7 y 20 estan incorrectos)
UPDATE agropecuaria_unicorn.data_ventas
SET id_descuento = 700
WHERE id_descuento = 7;

UPDATE agropecuaria_unicorn.data_ventas
SET id_descuento = 200
WHERE id_descuento = 20;
```

#### 3.4. Consolidando la tabla de registros final

Tabla 7: `Ventas tabla FINAL`

```sql
CREATE TABLE agropecuaria_unicorn.ventas_final AS
SELECT
CAST(TRIM(LEFT(punto_venta,LOCATE(' ',punto_venta))) AS UNSIGNED) AS PV_id,
CAST(TRIM(LEFT(vendedor, 3)) AS UNSIGNED) AS id_vendedor,
fecha_Venta,
Vencimiento,
Condicion,
TRIM(LEFT(cliente, 7)) AS id_cliente,
CAST(TRIM(LEFT(cliente_tipo, 3)) AS UNSIGNED) AS id_cliente_tipo,
tipo_facturacion,
CONCAT(doc_serie,'-',doc_numero) AS ticket_num,
CAST(TRIM(LEFT(producto, 4)) AS UNSIGNED) AS sku_producto,
precio_kg_MXN,
unidades,
kilos,
facturado_bruto_MXN,
descuento_MXN,
facturado_neto_MXN,
id_descuento
FROM agropecuaria_unicorn.data_ventas
ORDER BY fecha_Venta;

# Cambiando nombre de data sin limpiar
ALTER TABLE agropecuaria_unicorn.data_ventas 
RENAME TO  agropecuaria_unicorn.data_ventas_raw;
```

#### 3.5. Modelado
```sql
# Estableciendo Foreign Keys
ALTER TABLE agropecuaria_unicorn.ventas_final
ADD FOREIGN KEY (PV_id) REFERENCES punto_venta(PV_id),
ADD FOREIGN KEY (id_vendedor) REFERENCES vendedor(id_vendedor),
ADD FOREIGN KEY (id_cliente) REFERENCES cliente(id_cliente),
ADD FOREIGN KEY (id_cliente_tipo) REFERENCES cliente_tipo(id_cliente_tipo),
ADD FOREIGN KEY (sku_producto) REFERENCES productos(sku_producto),
ADD FOREIGN KEY (id_descuento) REFERENCES descuentos(id_dcto),
ADD FOREIGN KEY (id_descuento) REFERENCES descuentos(id_dcto);
```

Creación de modelo tipo estrella:

![ModeloERR](https://github.com/user-attachments/assets/b06d3889-2f43-40d8-a893-1b405ae731f6)

### Paso 4: Análisis Exploratorio con SQL

📌 **Archivo SQL:** [`Analisis_Exploratorio.sql`](https://github.com/ClaudiaSofiaChavez/Proyecto_Integrador_Unicorn/blob/10e71b56d4f35caddf44fc883be6b6cba7f7d2ce/SQL/Analisis_exploratorio.sql)

Se realizaron consultas clave para sondear los datos y posibles caminos de analisis, por ejemplo:

```sql
-- Ventas por ciudad
SELECT 
    punto_venta.Ciudad,
    ROUND(SUM(ventas_final.facturado_neto_MXN), 1) AS total_ventas
FROM agropecuaria_unicorn.ventas_final
JOIN agropecuaria_unicorn.punto_venta
    ON ventas_final.PV_id = punto_venta.PV_id
GROUP BY punto_venta.Ciudad
ORDER BY total_ventas DESC;

-- Top 5 Vendedores
SELECT 
    v.nombre_vendedor,
    ROUND(SUM(vf.facturado_neto_MXN),1) AS total_ventas
FROM agropecuaria_unicorn.ventas_final vf
JOIN agropecuaria_unicorn.vendedor v ON vf.id_vendedor = v.id_vendedor
GROUP BY v.nombre_vendedor
ORDER BY total_ventas DESC
LIMIT 5;

-- Top 5 Ciudades
SELECT 
    pv.ciudad,
    round(SUM(vf.facturado_neto_MXN),1) AS total_ventas
FROM agropecuaria_unicorn.ventas_final vf
JOIN agropecuaria_unicorn.punto_venta pv ON vf.PV_id = pv.PV_id
GROUP BY pv.ciudad
ORDER BY total_ventas DESC
LIMIT 5;

-- Top 5 puntos de venta
SELECT 
    pv.punto_venta,
    round(SUM(vf.facturado_neto_MXN),1) AS total_ventas
FROM agropecuaria_unicorn.ventas_final vf
JOIN agropecuaria_unicorn.punto_venta pv ON vf.PV_id = pv.PV_id
GROUP BY pv.punto_venta
ORDER BY total_ventas DESC
LIMIT 5;

-- Top 5 clientes
SELECT 
    c.nombre_cliente,
    ct.cliente_tipo,
    round(SUM(vf.facturado_neto_MXN),1) AS total_ventas
FROM agropecuaria_unicorn.ventas_final vf
JOIN agropecuaria_unicorn.cliente c ON vf.id_cliente = c.id_cliente
JOIN agropecuaria_unicorn.cliente_tipo ct ON c.id_cliente_tipo = ct.id_cliente_tipo
GROUP BY c.nombre_cliente, ct.cliente_tipo
ORDER BY total_ventas DESC
LIMIT 5;

-- Top 5 productos mas vendidos
SELECT 
    p.producto,
    p.linea_prod,
    round(SUM(vf.kilos),1) AS total_kilos,
    round(SUM(vf.facturado_neto_MXN),1) AS total_ventas
FROM agropecuaria_unicorn.ventas_final vf
JOIN agropecuaria_unicorn.productos p ON vf.sku_producto = p.sku_producto
GROUP BY p.producto, p.linea_prod
ORDER BY total_ventas DESC
LIMIT 5;

-- Descuento respecto a la venta bruta
SELECT 
    round(SUM(vf.descuento_MXN) / SUM(vf.facturado_bruto_MXN) * 100,1) AS porcentaje_descuento
FROM agropecuaria_unicorn.ventas_final vf;

-- Tasa recompra general
WITH compras_clientes AS (
    SELECT 
        vf.id_cliente,
        COUNT(DISTINCT vf.fecha_Venta) AS dias_compra
    FROM agropecuaria_unicorn.ventas_final vf
    GROUP BY vf.id_cliente
)
SELECT 
    COUNT(*) / (SELECT COUNT(*) FROM compras_clientes) * 100 AS tasa_recompra
FROM compras_clientes
WHERE dias_compra > 1;
```



### Paso 5: Conexión de MySQL a Power BI
Para integrar los datos en Power BI, se utilizó el conector MySQL.

🔧 **Configuración:**
- Fuente de datos: MySQL Server
- Modo de importación: DirectQuery
- Ingreso de servidor, base de datos y credenciales.

![Conexion](https://github.com/user-attachments/assets/123f5566-b863-478c-a31f-3b1dec7cf925)


### Paso 6. Modelado en Power BI
- Optimización de modelos de datos, manteniendo la minima cantidad de pasos para mantener el modelo liviano.

![PowerQuery](https://github.com/user-attachments/assets/ab3c0aed-8bdf-4ac7-ae8b-c4a632c87a45)

- Creación de relaciones entre tablas.

![ModeloPBI](https://github.com/user-attachments/assets/3d3e3697-640e-4ed5-b185-fd1253435c9b)


### Paso 7: Creación de Tabla Calendario y Medidas en DAX
📌 **Archivo Power BI:** [`Agropecuaria_Unicorn_dashboard.pbix`](https://github.com/ClaudiaSofiaChavez/Proyecto_Integrador_Unicorn/blob/a8a2a0150505c9741e1efc9594a8b085dfdcd1d8/Power%20BI/Agropecuria_Unicorn_dashboard.pbix)

- Creación de tabla calendario usando DAX:

```DAX
Calendario = 
ADDCOLUMNS(
    CALENDAR(
        DATE(YEAR(MIN(ventas[fecha_Venta])), 1, 1), 
        DATE(YEAR(MAX(ventas[fecha_Venta])), 12, 31)
    ),
    "Año", YEAR([Date]),
    "Trimestre", "Q" & QUARTER([Date]),
    "Semestre", ROUNDUP(MONTH([Date]) / 6, 0),
    "Mes", FORMAT([Date], "MMMM"),
    "MesNum", MONTH([Date]),
    "Semana", WEEKNUM([Date], 11),
    "Dia", DAY([Date]),
    "DiaSemana", FORMAT([Date], "DDDD"),
    "MesOffset", (YEAR([Date]) - YEAR(TODAY())) * 12 + (MONTH([Date]) - MONTH(TODAY())),
    "SemOffset", (YEAR([Date]) - YEAR(TODAY())) * 53 + (WEEKNUM([Date], 11) - WEEKNUM(TODAY(), 11))
)
```

- Se crearon **44 medidas** usando DAX, a continuación un ejemplo de algunas medidas por tipo:

`01 Elementales`
```DAX
Ventas_bruto = SUM(ventas[facturado_bruto_MXN])

Cantidad_clientes = COUNTROWS(VALUES(ventas[id_cliente]))

Total_Dcto = SUM(ventas[descuento_MXN])
```

`02 Indicadores`
```DAX
Tasa_Recompra_Mes = 
DIVIDE(
    COUNTROWS(
        FILTER(
            VALUES(cliente[id_cliente]),            -- Lista unica de clientes
            CALCULATE(
                COUNT(ventas[ticket_num]),
                DATESMTD(ventas[fecha_Venta])
            ) > 1                                   -- Clientes con mas de una compra por mes
        )
    ),
    COUNTROWS(
        FILTER(
            VALUES(cliente[id_cliente]),
            CALCULATE(
                COUNT(ventas[ticket_num]),
                DATESMTD(ventas[fecha_Venta])
            ) >= 1                                  -- Todos los clientes
        )
    )
)
```

```dax
Ratio Volumen-Vendedor = 
DIVIDE(
    -- Total de kilos divido por el número de vendedores activos con ventas mayores a 0 
    SUM(ventas[kilos]) / 
    CALCULATE(   
        DISTINCTCOUNT(ventas[id_vendedor]), 
        FILTER(ventas, ventas[facturado_bruto_MXN] > 0)
    ),
    -- Volumen por vendedor por fila, luego lo sumamos.
    CALCULATE(    
        SUMX(
            ventas, 
            ventas[kilos] / 
            CALCULATE(
                DISTINCTCOUNT(ventas[id_vendedor]), 
                FILTER(ventas, ventas[facturado_bruto_MXN] > 0)
            )
        ),
        ALL(ventas)
    ),
    0
)
```

`03 Periodo Anterior`
```DAX
Ventas_mes_anterior_neto = 
CALCULATE(
    [Ventas_neto],
    DATEADD(Calendario[Date], -1,MONTH)
)

Ventas_sem_anterior_bruto = 
CALCULATE(
    [Ventas_bruto],
    Calendario[Semana] = MAX(Calendario[Semana]) - 1
)
```

`04 Acumulados`
```DAX
YTD_kg = 
CALCULATE(
    [Ventas_kg],
    DATESYTD(Calendario[Date])
)

YTD_neto = 
CALCULATE(
    [Ventas_neto],
    DATESYTD(Calendario[Date])
)
```

`05 Diferencia Porcentual`
```DAX
% Dif_Ventas_sem_bruto = 
DIVIDE(
    [Ventas_bruto] - [Ventas_sem_anterior_bruto], 
    [Ventas_sem_anterior_bruto], 
    0
)

% Dif_Dcto_sem = 
DIVIDE(
    [Total_Dcto] - [Dcto_sem_anterior], 
    [Dcto_sem_anterior], 
    0
)

% Dif_Ventas_mes_kg KPI_CIRCLE = 
VAR GreenCircle = UNICHAR(128994)
VAR RedCircle = UNICHAR(128992)
RETURN
    IF([% Dif_Ventas_mes_kg] <= 0, RedCircle & " " & ROUND([% Dif_Ventas_mes_kg]*100,2)&"%",
        IF([% Dif_Ventas_mes_kg] > 0, GreenCircle & " " & ROUND([% Dif_Ventas_mes_kg]*100,2)&"%",
        BLANK()
        )
    )
```

`06 Proyeccion`
```DAX
Proyeccion_porcentual = 
[Ventas_neto]*([Valor Incremento %]+1)

Dif_Proyeccion%-Neto = 
[Proyeccion_porcentual]-[Ventas_neto]
```

`07 Otros`
```DAX
Cantidad_facturas = DISTINCTCOUNT(ventas[ticket_num])

% SKUs no vendidos = [SKUs no vendidos]/[Cantidad SKUs en catalogo]
```

### Paso 8: Diseño del Dashboard en Power BI
📌 **Archivo Power BI:** [`Agropecuaria_Unicorn_dashboard.pbix`](https://github.com/ClaudiaSofiaChavez/Proyecto_Integrador_Unicorn/blob/a8a2a0150505c9741e1efc9594a8b085dfdcd1d8/Power%20BI/Agropecuria_Unicorn_dashboard.pbix)

- Implementación de visualizaciones para tendencias de ventas y KPI.
- Aplicación de principios UI/UX.

![Dashboardpreview](https://github.com/user-attachments/assets/031c69c8-e530-4ccf-8aa2-52f8d21af24f)

---

## 3. Archivos del Proyecto
  - **sql/**  
    - `Agropecuario_Unicorn_Schema&Data.sql` - Script para la creación de la base de datos.  
    - `ETL_Script_Agropecuaria.sql` - Script para definir tablas y relaciones, limpieza y corrección de datos. 
    - `Model_Diagram_AgropecuarioUnicorn.mwb` - Modelo estrella generado a partir de las relaciones entre tablas.  
    - `Analisis_exploratorio.sql` - Consultas para el análisis exploratorio de datos.  
  - **power_bi/**  
    - `Agropecuria_Unicorn_dashboard.pbix` - Archivo del modelo y dashboard en Power BI con medidas DAX.
  - **python/**
    - `Generador de Nombres.ipynb` - Script de python para generar nombres randomizados usando dos archivos `.csv`de nombres y apellidos.
    - `Names.csv` y `LastNames.csv` - Archivos que alimentan el archivo `.ipynb`
  - **docs/**  
    - `wiki.md` - Documentación completa del proyecto.
    - `Memoria_Técnica_Proyecto.pdf` - Memoria Técnica del proyecto donde se explica a profundidad el proceso de analisis de datos, analisis realizado, resultados, limitaciones y recomendaciones.
    - `Presentacion_PPTSlides.pptx` - Presentacion PPT para la exposición del proyecto.
    - `Raw data ventas.csv` - Datos en crudo.

📌 **Repositorio en GitHub:** [Accede aquí](https://github.com/ClaudiaSofiaChavez/Proyecto_Integrador_Unicorn)

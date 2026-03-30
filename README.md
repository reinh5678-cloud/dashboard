# Dashboard Interactivo para Analisis de Ventas

## Descripcion
Este proyecto consiste en el desarrollo de un dashboard interactivo en Power BI para analizar el rendimiento comercial de una tienda minorista. A partir de un conjunto de datos de ventas, se construyo una solucion visual orientada a identificar productos destacados, categorias con mayor facturacion, comportamiento mensual de ingresos y desempeño por sede.

## Objetivo del proyecto
Diseñar un dashboard interactivo que permita analizar ventas por producto, categoria, sede y periodo de tiempo, facilitando la interpretacion de datos y apoyando la toma de decisiones comerciales.

## Problema de negocio
La tienda registraba sus ventas en archivos dispersos, sin contar con una herramienta visual centralizada para monitorear su desempeño. Esto dificultaba responder preguntas clave del negocio, como:

- que productos generan mayores ventas
- que categorias son mas rentables
- en que meses se concentran mayores ingresos
- que sede presenta mejor rendimiento comercial

## Herramientas utilizadas
- Power BI
- Power Query
- DAX
- Excel

## Dataset
Se trabajo con un dataset de ventas con mas de 200 registros, diseñado para simular un escenario realista de una tienda minorista.

### Variables incluidas
- `id_venta`
- `fecha`
- `producto`
- `categoria`
- `sede`
- `cliente`
- `cantidad`
- `precio_unitario`
- `total_venta`

## Proceso de desarrollo
El proyecto fue desarrollado en las siguientes etapas:

1. Creacion del dataset.
2. Limpieza y transformacion de datos en Power Query.
3. Modelado de datos en Power BI.
4. Creacion de medidas DAX para indicadores clave.
5. Diseño de dashboard interactivo con visualizaciones orientadas al analisis comercial.

## Preparacion de datos
Durante la fase de limpieza y transformacion se realizaron tareas como:

- revision de tipos de datos
- limpieza y estandarizacion de campos de texto
- correccion de inconsistencias en categorias y sedes
- validacion de fechas
- generacion de columnas limpias para mejorar la visualizacion y el analisis

## Medidas DAX implementadas
```DAX
Ventas Totales = SUM(ventas_raw[total_venta])

Cantidad Total Vendida = SUM(ventas_raw[cantidad])

Ticket Promedio = DIVIDE([Ventas Totales], DISTINCTCOUNT(ventas_raw[id_venta]), 0)

Productos Unicos = DISTINCTCOUNT(ventas_raw[producto])

# 📊 Dashboard de Análisis de Ventas y Rendimiento Comercial (Power BI)

![Design preview for the Hotel booking confirmation page coding challenge](./preview.JPG)

Este repositorio contiene un reporte interactivo desarrollado en **Microsoft Power BI**, diseñado para analizar el desempeño comercial global, la evolución diaria de ingresos y el rendimiento por sucursales y categorías de productos.

---

## 🎯 Objetivo del Proyecto
Brindar una visión integral y dinámica del comportamiento de las ventas para facilitar la toma de decisiones estratégicas, permitiendo identificar los mercados geográficos más rentables, las categorías con mayor demanda y el rendimiento operativo de cada punto de venta.

---

## 📈 Características Principales del Dashboard

### 1. Indicadores Clave de Rendimiento (KPIs)
* **Cantidad de productos vendidos:** `4,3 mil` unidades totales comercializadas.
* **Suma total de ventas:** `289,56 mil` en ingresos acumulados.

### 2. Visualizaciones Interactivas
* **Ventas por País (Gráfico de Columnas):** Ranking comparativo del volumen de ventas a nivel internacional, destacando a **España**, **Francia** y **Brasil** como los principales mercados, seguidos de México, Estados Unidos, Alemania, Italia, entre otros.
* **Valor Total de Venta por Día (Gráfico de Líneas):** Seguimiento temporal de los ingresos diarios durante el mes de mayo, permitiendo detectar picos de demanda y tendencias de comportamiento.
* **Detalle por Sucursal y Categoría (Tabla Resumen):** Desglose granular que muestra por cada punto de venta (ej. *Sucursal Vibrante Norte*, *Sucursal Vanguardista Original Oeste*) las **unidades vendidas** y el **número de ventas** segmentadas por categoría.

### 3. Controles y Segmentación Dinámica
* **Segmentador por Categoría (`Botón de Categoría`):** Filtro interactivo en formato de botones para explorar los datos específicamente por:
  * 👜 **Accesorios**
  * 👟 **Calzado**
  * 👕 **Ropa**
* **Botón de Restablecimiento (`Quitar filtros`):** Acción rápida configurada mediante marcadores (*Bookmarks*) para limpiar cualquier selección activa y volver a la vista general con un solo clic.

---

## 🗂️ Modelo de Datos
El reporte está respaldado por un modelo relacional compuesto por las siguientes tablas:
* `ventas` *(Tabla de hechos principal)*
* `Calendario` *(Tabla de dimensiones temporales)*
* `productos`
* `clientes`
* `sucursales`
* `Paises`
* `proveedores`
* `productos_proveedores`

---

## 🛠️ Tecnologías Utilizadas
* **Microsoft Power BI Desktop:** Modelado de datos, diseño de interfaz UI/UX y configuración de marcadores/botones.

---

## 🚀 Cómo usar este archivo
1. Descarga el archivo `.pbix` desde este repositorio.
2. Ábrelo con **Power BI Desktop** (versión actualizada recomendada).
3. Interactúa con los botones de categoría o selecciona cualquier país en el gráfico de barras para filtrar dinámicamente todo el reporte.
4. Utiliza el botón azul **"Quitar filtros"** para restablecer la vista inicial.

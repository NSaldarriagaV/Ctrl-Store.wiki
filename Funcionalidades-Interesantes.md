# Funcionalidades interesantes – Ctrl+Store

Además de las operaciones básicas de crear, leer, actualizar y eliminar (CRUD), la aplicación **Ctrl+Store** implementa **4 funcionalidades interesantes**:

---

## 1. Búsqueda de productos por categoría
- **Descripción:** El usuario puede buscar productos mediante un filtro de búsqueda en el catálogo.  
- **Implementación:** `catalog/views.py`, función `product_list`, línea 6.  

---

## 2. Top 3 productos más vendidos
- **Descripción:** Muestra un ranking con los tres productos con mayor cantidad de ventas.  
- **Implementación:** `analytics/views.py`, función `top_products`, línea 6.  

---

## 3. Generación de factura en PDF
- **Descripción:** El sistema genera una factura en PDF para cada pedido confirmado.  
- **Implementación:** `payment/views.py`, función `generate_invoice_pdf`, línea 172.  

---

## 4. Comparador de productos de la misma categoría
- **Descripción:** El usuario puede seleccionar una categoría y comparar productos que pertenecen a ella, visualizando sus características lado a lado.  
- **Implementación:** `catalog/views.py`, función `compare_category_select` y `compare_products`, líneas 41 y 76 respectivamente. 

---


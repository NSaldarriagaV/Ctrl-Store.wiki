# Funcionalidades interesantes – Ctrl+Store

Además de las operaciones básicas de crear, leer, actualizar y eliminar (CRUD), la aplicación **Ctrl+Store** implementa **4 funcionalidades interesantes**:

---

## 1. Búsqueda de productos por categoría
- **Descripción:** El usuario puede buscar productos mediante un filtro de búsqueda en el catálogo.  
- **Implementación:** `catalog/views.py`, función `product_list`, línea 6.  

<img width="1325" height="809" alt="image" src="https://github.com/user-attachments/assets/0c58112f-2726-4a24-8195-9d49309c1eb0" />

---

## 2. Top 3 productos más vendidos
- **Descripción:** Muestra un ranking con los tres productos con mayor cantidad de ventas.  
- **Implementación:** `analytics/views.py`, función `top_products`, línea 6.  
<img width="1320" height="263" alt="image" src="https://github.com/user-attachments/assets/c29f456d-85e7-4faa-b3e8-ad030991ca55" />

---

## 3. Generación de factura en PDF
- **Descripción:** El sistema genera una factura en PDF para cada pedido confirmado.  
- **Implementación:** `payment/views.py`, función `generate_invoice_pdf`, línea 172.  
<img width="1919" height="915" alt="image" src="https://github.com/user-attachments/assets/aeec9070-a187-41d7-8bd5-51d957ccaf26" />
<img width="1919" height="914" alt="image" src="https://github.com/user-attachments/assets/a09fd851-372f-41ab-8a0d-cf9e5c1db241" />

---

## 4. Comparador de productos de la misma categoría
- **Descripción:** El usuario puede seleccionar una categoría y comparar productos que pertenecen a ella, visualizando sus características lado a lado.  
- **Implementación:** `catalog/views.py`, función `compare_category_select` y `compare_products`, líneas 41 y 76 respectivamente. 
<img width="1919" height="909" alt="image" src="https://github.com/user-attachments/assets/eb2b0cc1-8354-473c-957a-51d253ef525b" />
<img width="1919" height="906" alt="image" src="https://github.com/user-attachments/assets/c28daafd-c685-493a-a4d8-76bdf9a85794" />
<img width="1919" height="911" alt="image" src="https://github.com/user-attachments/assets/4b4a1983-5855-4167-a79b-5fdfc4d2553d" />
<img width="1919" height="908" alt="image" src="https://github.com/user-attachments/assets/9d9e9391-d86d-4237-b0cc-7dde5dc3252c" />

---


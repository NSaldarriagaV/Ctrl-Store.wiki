# Inversión de Dependencias en Ctrl+Store

## 📚 ¿Qué es la Inversión de Dependencias?

La **Inversión de Dependencias** es el principio **D** de **SOLID**. Establece que:

> **Los módulos de alto nivel no deben depender de módulos de bajo nivel. Ambos deben depender de abstracciones.**

En otras palabras:
- ❌ **Mal:** Una clase `Servicio` depende directamente de `ClaseConcretaPDF` o `ClaseConcretaExcel`
- ✅ **Bien:** Una clase `Servicio` depende de una **interfaz/abstracción** (`IGeneradorReporte`), y las clases concretas (`PDF`, `Excel`) implementan esa interfaz

## 🎯 Implementación en Ctrl+Store

### Contexto del Problema

En Ctrl+Store necesitamos generar **reportes de ventas** en múltiples formatos:
- 📄 **CSV** (archivo de texto separado por comas)
- 📑 **PDF** (documento formateado)
- 📊 **Excel** (hoja de cálculo)

**Sin inversión de dependencias**, tendríamos código como este (❌ **mala práctica**):

```python
# ❌ CÓDIGO MALO - Sin inversión de dependencias
class SalesReportService:
    def generate_csv(self, orders):
        # Lógica específica de CSV mezclada con la lógica de negocio
        output = StringIO()
        writer = csv.DictWriter(output, ...)
        # ... más código ...
        return output.getvalue()
    
    def generate_pdf(self, orders):
        # Lógica específica de PDF mezclada con la lógica de negocio
        buffer = BytesIO()
        c = canvas.Canvas(buffer, ...)
        # ... más código ...
        return buffer.getvalue()
    
    def generate_excel(self, orders):
        # Lógica específica de Excel mezclada con la lógica de negocio
        wb = Workbook()
        # ... más código ...
        return wb.save(...)
```

**Problemas de este enfoque:**
- 🔴 Agregar un nuevo formato (JSON, XML) requiere modificar `SalesReportService`
- 🔴 Difícil de testear (necesitas generar archivos reales)
- 🔴 Lógica de negocio mezclada con detalles de implementación
- 🔴 Viola el principio **Abierto/Cerrado** (OCP)

---

## ✅ Solución: Inversión de Dependencias

### Arquitectura Implementada

En Ctrl+Store, la inversión de dependencias se implementa usando:

1. **Clase Abstracta Base** (`ReportGenerator`) - Define el contrato
2. **Implementaciones Concretas** (`CsvReportGenerator`, `PdfReportGenerator`, `ExcelReportGenerator`)
3. **Servicio** (`SalesReportService`) - Depende de la abstracción, no de las implementaciones

### 1. La Abstracción: `ReportGenerator`

**Archivo:** `ctrlstore/apps/order/reporting.py`

```python
from abc import ABC, abstractmethod

class ReportGenerator(ABC):
    """
    Abstracción para la generación de reportes de ventas.
    Define el CONTRATO que todas las implementaciones deben cumplir.
    """
    
    @abstractmethod
    def generate(self, rows: Sequence[dict]) -> bytes:
        """
        Recibe filas (lista de dicts) y devuelve los bytes del archivo.
        Cada implementación decide cómo convertir las filas a bytes.
        """
        ...
    
    @property
    @abstractmethod
    def content_type(self) -> str:
        """Tipo MIME del archivo generado (ej: 'text/csv', 'application/pdf')"""
        ...
    
    @property
    @abstractmethod
    def file_extension(self) -> str:
        """Extensión del archivo (ej: 'csv', 'pdf', 'xlsx')"""
        ...
```

**¿Qué hace esto?**
- Define un **contrato** que todas las implementaciones deben cumplir
- Permite que el código cliente (como `SalesReportService`) **no conozca** los detalles de cómo se genera cada formato
- Usa `ABC` (Abstract Base Class) de Python para forzar que las subclases implementen todos los métodos abstractos

---

### 2. Implementaciones Concretas

#### CSV Report Generator

```python
class CsvReportGenerator(ReportGenerator):
    content_type = "text/csv"
    file_extension = "csv"
    
    def generate(self, rows: Sequence[dict]) -> bytes:
        if not rows:
            return b""
        
        output = StringIO()
        fieldnames = list(rows[0].keys())
        writer = csv.DictWriter(output, fieldnames=fieldnames)
        
        writer.writeheader()
        for row in rows:
            writer.writerow(row)
        
        return output.getvalue().encode("utf-8")
```

#### PDF Report Generator

```python
class PdfReportGenerator(ReportGenerator):
    content_type = "application/pdf"
    file_extension = "pdf"
    
    def generate(self, rows: Sequence[dict]) -> bytes:
        buffer = BytesIO()
        c = canvas.Canvas(buffer, pagesize=A4)
        
        # Lógica específica de PDF usando ReportLab
        # ... código de generación de PDF ...
        
        c.save()
        return buffer.getvalue()
```

#### Excel Report Generator

```python
class ExcelReportGenerator(ReportGenerator):
    content_type = "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet"
    file_extension = "xlsx"
    
    def generate(self, rows: Sequence[dict]) -> bytes:
        wb = Workbook()
        ws = wb.active
        
        # Lógica específica de Excel usando OpenPyXL
        # ... código de generación de Excel ...
        
        buffer = BytesIO()
        wb.save(buffer)
        return buffer.getvalue()
```

**Observaciones:**
- Cada clase **implementa** el contrato definido por `ReportGenerator`
- Cada una sabe **cómo** generar su formato específico
- Son **intercambiables** entre sí (polimorfismo)

---

### 3. El Servicio: `SalesReportService`

**Archivo:** `ctrlstore/apps/order/reporting.py`

```python
class SalesReportService:
    """
    Servicio que sabe cómo transformar Orders -> filas de reporte,
    pero NO sabe nada del formato (PDF/Excel/CSV).
    
    Depende de la ABSTRACCIÓN ReportGenerator, no de implementaciones concretas.
    """
    
    def __init__(self, generator: ReportGenerator):
        """
        Recibe cualquier implementación de ReportGenerator.
        No le importa si es CSV, PDF o Excel.
        """
        self.generator = generator
    
    def build_rows(self, orders) -> list[dict[str, Any]]:
        """
        Transforma órdenes de la BD en filas de datos.
        Esta es la LÓGICA DE NEGOCIO, independiente del formato.
        """
        rows: list[dict[str, Any]] = []
        
        for o in orders:
            items_str = "; ".join(
                f"{it.product.name} x{it.quantity}" for it in o.items.all()
            )
            
            rows.append({
                "order_id": o.id,
                "fecha": timezone.localtime(o.created_at).strftime("%Y-%m-%d %H:%M"),
                "usuario": (o.user.get_full_name() or o.user.username) if o.user_id else "",
                "email": o.user.email if o.user_id else "",
                "total": str(o.total_amount or Decimal("0.00")),
                "items": items_str,
            })
        
        return rows
    
    def build_report(self, orders) -> bytes:
        """
        Construye el reporte completo.
        Usa el generador inyectado (sin saber qué formato es).
        """
        rows = self.build_rows(orders)  # Lógica de negocio
        return self.generator.generate(rows)  # Delegación al generador
```

**Clave:** `SalesReportService` **recibe** un `ReportGenerator` en su constructor. No crea ni conoce las clases concretas (`CsvReportGenerator`, `PdfReportGenerator`, etc.).

---

### 4. Uso en la Vista

**Archivo:** `ctrlstore/apps/authx/views.py`

```python
class AdminSalesExportView(AdminRequiredMixin, View):
    """
    Exportación del historial filtrado en CSV / PDF / Excel.
    Usa inversión de dependencias (ReportGenerator).
    """
    
    def get(self, request: HttpRequest, *args: Any, **kwargs: Any) -> HttpResponse:
        # ... obtener órdenes de la BD ...
        
        # Elegir formato según parámetro URL: ?format=csv|pdf|excel
        fmt = request.GET.get("format", "csv").lower()
        
        # Mapa de generadores disponibles
        generator_map = {
            "csv": CsvReportGenerator(),
            "pdf": PdfReportGenerator(),
            "excel": ExcelReportGenerator(),
            "xlsx": ExcelReportGenerator(),
        }
        
        # Obtener el generador correcto (inyección de dependencia)
        generator = generator_map.get(fmt, generator_map["csv"])
        
        # Crear servicio con el generador inyectado
        service = SalesReportService(generator)
        
        # Generar reporte (el servicio no sabe qué formato está usando)
        file_bytes = service.build_report(qs)
        
        # Retornar respuesta HTTP con el archivo
        response = HttpResponse(file_bytes, content_type=generator.content_type)
        filename = f"ventas.{generator.file_extension}"
        response["Content-Disposition"] = f'attachment; filename="{filename}"'
        return response
```

**Flujo:**
1. Usuario visita `/admin/sales/export/?format=pdf`
2. La vista elige el generador apropiado (`PdfReportGenerator`)
3. Inyecta el generador en `SalesReportService`
4. El servicio genera el reporte sin saber que es PDF
5. Se retorna el archivo al usuario

---

## 🧪 Testabilidad

### Pruebas Unitarias con Mock

**Archivo:** `ctrlstore/apps/order/test_sales_report_service.py`

```python
class FakeReportGenerator(ReportGenerator):
    """
    Generador FAKE para pruebas.
    No genera archivos reales, solo captura los datos.
    """
    content_type = "application/x-fake"
    file_extension = "fake"
    
    def __init__(self):
        self.rows = None  # Guardará las filas recibidas
    
    def generate(self, rows):
        self.rows = list(rows)  # Guardar para verificación
        return b"FAKE_BYTES"  # Bytes ficticios


@pytest.mark.django_db
def test_sales_report_service_builds_rows_correctly(order_factory):
    # Crear órdenes de prueba
    order1 = order_factory()
    order2 = order_factory()
    
    # Usar generador FAKE (no genera archivos reales)
    generator = FakeReportGenerator()
    service = SalesReportService(generator)
    
    # Generar reporte
    result_bytes = service.build_report([order1, order2])
    
    # Verificaciones
    assert result_bytes == b"FAKE_BYTES"
    assert len(generator.rows) == 2
    assert "order_id" in generator.rows[0]
    assert "total" in generator.rows[0]
```

**Ventajas:**
- ✅ No necesita generar archivos reales (más rápido)
- ✅ No depende de librerías externas (`reportlab`, `openpyxl`)
- ✅ Prueba la **lógica de negocio** (`build_rows`) sin detalles de formato
- ✅ Fácil de entender y mantener

---

## 📊 Diagrama de Dependencias

```
┌─────────────────────────────────────────────────────────┐
│                  AdminSalesExportView                    │
│              (Alto nivel - Vista HTTP)                  │
└────────────────────┬────────────────────────────────────┘
                     │ usa
                     ▼
         ┌───────────────────────┐
         │  SalesReportService   │
         │  (Lógica de negocio)  │
         └───────────┬───────────┘
                     │ depende de
                     ▼
         ┌───────────────────────┐
         │   ReportGenerator      │ ◄─── ABSTRACCIÓN
         │     (Interfaz)         │
         └───────────┬───────────┘
                     │ implementan
         ┌───────────┼───────────┐
         │           │           │
         ▼           ▼           ▼
┌──────────────┐ ┌──────────┐ ┌──────────┐
│ CsvReportGen │ │ PdfReport│ │ ExcelRep │
│              │ │ Generator│ │ Generator│
└──────────────┘ └──────────┘ └──────────┘
  (Concreto)      (Concreto)   (Concreto)
```

**Dirección de dependencias:**
- Las **flechas apuntan hacia arriba** (dependencias hacia abstracciones)
- Los módulos de **alto nivel** (`AdminSalesExportView`, `SalesReportService`) dependen de la **abstracción** (`ReportGenerator`)
- Las **implementaciones concretas** (`CsvReportGenerator`, etc.) también dependen de la abstracción

---

## 🎁 Beneficios de esta Arquitectura

### 1. **Extensibilidad** ✨

Agregar un nuevo formato es **trivial**:

```python
class JsonReportGenerator(ReportGenerator):
    content_type = "application/json"
    file_extension = "json"
    
    def generate(self, rows: Sequence[dict]) -> bytes:
        import json
        return json.dumps(rows, indent=2).encode("utf-8")
```

**Solo necesitas:**
1. Crear la nueva clase que herede de `ReportGenerator`
2. Agregarla al `generator_map` en la vista
3. **No modificar** `SalesReportService` ✅

### 2. **Testabilidad** 🧪

- Puedes crear `FakeReportGenerator` para pruebas rápidas
- No necesitas librerías externas en tests
- Pruebas unitarias más rápidas y aisladas

### 3. **Separación de Responsabilidades** 🎯

- `SalesReportService`: Lógica de negocio (transformar Orders → filas)
- `ReportGenerator`: Lógica de formato (transformar filas → bytes)
- Cada clase tiene **una sola responsabilidad**

### 4. **Mantenibilidad** 🔧

- Cambios en un formato no afectan otros formatos
- Cambios en la lógica de negocio no afectan los formatos
- Código más fácil de entender y modificar

### 5. **Principio Abierto/Cerrado (OCP)** 📖

- **Abierto para extensión:** Puedes agregar nuevos formatos
- **Cerrado para modificación:** No necesitas modificar código existente

---

## 🔄 Comparación: Con vs Sin Inversión de Dependencias

### ❌ Sin Inversión de Dependencias

```python
class SalesReportService:
    def generate_csv(self, orders):
        # Lógica CSV mezclada aquí
        pass
    
    def generate_pdf(self, orders):
        # Lógica PDF mezclada aquí
        pass
    
    def generate_excel(self, orders):
        # Lógica Excel mezclada aquí
        pass
```

**Problemas:**
- Agregar JSON requiere modificar `SalesReportService`
- Tests necesitan librerías externas
- Código acoplado y difícil de mantener

### ✅ Con Inversión de Dependencias

```python
class SalesReportService:
    def __init__(self, generator: ReportGenerator):
        self.generator = generator
    
    def build_report(self, orders) -> bytes:
        rows = self.build_rows(orders)
        return self.generator.generate(rows)
```

**Ventajas:**
- Agregar JSON: solo crear `JsonReportGenerator`
- Tests: usar `FakeReportGenerator`
- Código desacoplado y fácil de mantener

---

## 📝 Resumen

### ¿Qué es la Inversión de Dependencias?

**Definición técnica:**
> Los módulos de alto nivel no deben depender de módulos de bajo nivel. Ambos deben depender de abstracciones.

**En palabras simples:**
> Depende de **qué** hace algo (interfaz), no de **cómo** lo hace (implementación).

### ¿Cómo se implementa en Ctrl+Store?

1. **Abstracción:** `ReportGenerator` (clase abstracta)
2. **Implementaciones:** `CsvReportGenerator`, `PdfReportGenerator`, `ExcelReportGenerator`
3. **Servicio:** `SalesReportService` depende de `ReportGenerator`, no de las implementaciones
4. **Vista:** Inyecta el generador apropiado según el formato solicitado

### ¿Por qué es importante?

- ✅ **Extensible:** Fácil agregar nuevos formatos
- ✅ **Testeable:** Tests rápidos con mocks
- ✅ **Mantenible:** Cambios aislados por formato
- ✅ **Desacoplado:** Lógica de negocio separada de detalles de implementación

---

## 🔗 Referencias

- **Principio SOLID - D (Dependency Inversion):** https://en.wikipedia.org/wiki/Dependency_inversion_principle
- **Python ABC Module:** https://docs.python.org/3/library/abc.html
- **Documentación del proyecto:** `docs/SALES_REPORT_DEPENDENCY_INVERSION.md`

---

**Última actualización:** 2025-01-11  
**Responsable:** Equipo Ctrl+Store


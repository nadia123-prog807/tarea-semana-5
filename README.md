# tarea-semana-5

### Tipos de datos utilizados

| Atributo | Tipo de dato | Ejemplo |
|:---------|:------------:|:--------|
| `id_producto` | `int` | 1, 2, 3 |
| `nombre` | `str` | "Ceviche" |
| `precio` | `float` | 8.50 |
| `categoria` | `str` | "Entrada" |
| `disponible` | `bool` | True / False |
| `id_cliente` | `int` | 1, 2, 3 |
| `telefono` | `str` | "0987654321" |
| `historial_compras` | `list` | ["Ceviche", "Arroz"] |

### Uso de listas

Las listas se utilizan en la clase `Restaurante` para almacenar múltiples objetos:

```python
self.productos = []   # Lista de objetos Producto
self.clientes = []    # Lista de objetos Cliente


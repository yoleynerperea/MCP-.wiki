# Servidor MCP — Gestión de Productos

Este módulo implementa un **servidor MCP (Multi Command Protocol)** utilizando la librería **FastMCP**.  
El servidor actúa como interfaz entre el cliente y la base de datos **SQLite**, permitiendo ejecutar las operaciones **CRUD** (Crear, Leer, Actualizar y Eliminar) sobre la tabla de productos.

---




## Código fuente

```python
from mcp.server.fastmcp import FastMCP 
import sqlite3 
from database import init_db 
 
# Inicializa la estructura de la base de datos
init_db() 

# Configuración de FastMCP
mcp = FastMCP("InventarioDB") 
DB = "inventory.db" 
 
# --- 1. TOOL: Crear Producto (CREATE) ---
@mcp.tool() 
def crear_producto(nombre: str, categoria: str, cantidad: int, precio: float) -> str: 
    conn = sqlite3.connect(DB) 
    cursor = conn.cursor() 
    cursor.execute(
        "INSERT INTO productos (nombre, categoria, cantidad, precio) VALUES (?, ?, ?, ?)", 
        (nombre, categoria, cantidad, precio)
    ) 
    conn.commit() 
    conn.close() 
    return f"Producto '{nombre}' creado exitosamente con ID: {cursor.lastrowid}" 

# --- 2. TOOL: Consultar Producto (READ por ID) ---
@mcp.tool() 
def consultar_producto(id: int) -> dict: 
    conn = sqlite3.connect(DB) 
    cursor = conn.cursor() 
    cursor.execute("SELECT id, nombre, categoria, cantidad, precio FROM productos WHERE id = ?", (id,)) 
    row = cursor.fetchone() 
    conn.close() 
    if row: 
        return {"id": row[0], "nombre": row[1], "categoria": row[2], "cantidad": row[3], "precio": row[4]} 
    return {"error": f"Producto con ID {id} no encontrado"} 

# --- 3. TOOL: Actualizar Producto (UPDATE Cantidad) ---
@mcp.tool() 
def actualizar_producto(id: int, cantidad: int) -> str: 
    conn = sqlite3.connect(DB) 
    cursor = conn.cursor() 
    cursor.execute("UPDATE productos SET cantidad = ? WHERE id = ?", (cantidad, id)) 
    conn.commit() 
    conn.close() 
    if cursor.rowcount > 0:
        return f"Producto con ID {id} actualizado. Nueva cantidad: {cantidad}"
    return f"Error: Producto con ID {id} no encontrado."

# --- 4. TOOL: Eliminar Producto (DELETE) ---
@mcp.tool() 
def eliminar_producto(id: int) -> str: 
    conn = sqlite3.connect(DB) 
    cursor = conn.cursor() 
    cursor.execute("DELETE FROM productos WHERE id = ?", (id,)) 
    conn.commit() 
    conn.close() 
    if cursor.rowcount > 0:
        return f"Producto con ID {id} eliminado correctamente."
    return f"Error: Producto con ID {id} no encontrado."

# --- 5. RESOURCE: Listar Productos (READ ALL) ---
@mcp.resource("productos://listado") 
def listar_productos() -> dict: 
    conn = sqlite3.connect(DB) 
    cursor = conn.cursor() 
    cursor.execute("SELECT id, nombre, categoria, cantidad, precio FROM productos") 
    rows = cursor.fetchall() 
    conn.close() 
    return { 
        row[0]: {"nombre": row[1], "categoria": row[2], "cantidad": row[3], "precio": row[4]} 
        for row in rows 
    } 

if __name__ == "__main__": 
    print("Iniciando FastMCP como servicio de Inventario...")
    mcp.run()

# Introducción
**Claudia Liliana Alarcón Murcia - Yoleyner Perea Mosquera**  
  
El objetivo de este proyecto es construir una aplicación que utilice un servidor MCP (Multi Command Protocol) como interfaz para gestionar las operaciones CRUD (Crear, Leer, Actualizar y Eliminar) sobre una base de datos de productos de una tienda, tomando como ejemplo el contexto de una tienda de electrónica.

La aplicación busca integrar la comunicación entre el cliente y el servidor mediante el protocolo MCP, permitiendo un control eficiente de los datos almacenados en la base de productos.  

<br>

## Propósito de la aplicación

- Implementar un servidor MCP como capa de comunicación entre el cliente y la base de datos.  
- Desarrollar las operaciones CRUD para gestionar los productos del sistema.  
- Garantizar la integridad, coherencia y actualización de los datos a través de comandos bien definidos.  

<br>

Esta documentación describe los componentes principales del proyecto, su arquitectura y las funcionalidades desarrolladas.

<img width="1116" height="386" alt="Imagen8" src="https://github.com/user-attachments/assets/a238d74f-c430-48c1-9a03-be940a771cc2" />

<br>

## Flujo General del Sistema

1. El cliente envía un comando (por ejemplo, `crear producto` o `eliminar producto`) al servidor MCP.
2. El servidor MCP, implementado con FastMCP, procesa la solicitud y ejecuta la operación correspondiente.
3. El servidor se comunica con la base de datos SQLite, donde se guardan los registros de productos.
4. Finalmente, el servidor envía la respuesta al cliente con el resultado de la operación.

<br>





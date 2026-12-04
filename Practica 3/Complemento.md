# Complemento de la práctica 3

Este documento explica las ampliaciones realizadas en `backend/`. Las instrucciones generales del proyecto se encuentran en el README de la raíz del repositorio.

1. Integración de la práctica 1

La aplicación FastAPI expone la tienda online de la práctica 1, con usuarios, productos y pedidos.

Las clases Producto, ProductoElectronico, ProductoRopa, Usuario, Cliente, Administrador y Pedido se encuentran en app/dominio/.

La clase TiendaService, situada en app/Services/, conserva la lógica de registro de usuarios, inventario y pedidos.

## Integración de la tienda

Las clases `Producto`, `Usuario`, `Pedido` y sus especializaciones están en `app/dominio/`. La lógica de negocio se mantiene en `TiendaService`.

Se añaden esquemas Pydantic y endpoints para gestionar usuarios, productos y pedidos. Al crear un pedido, el servicio comprueba las existencias, descuenta el stock y conserva el precio del momento de compra.

Crear y eliminar productos requiere un token de administrador. Crear pedidos requiere un token de cliente y que `cliente_id` corresponda a ese cliente. Los listados de usuarios y productos son públicos.

## Clientes de la API

- **`cliente/cliente.py`:** utiliza `requests` para crear un cliente y un administrador, comprobar permisos, crear productos y un pedido, eliminar un producto y consultar los listados y el historial. Comprueba los códigos HTTP y procesa las respuestas JSON.
- **`frontend/`:** permite gestionar la tienda desde el navegador. La función `api()` de `app.js` centraliza las peticiones con `fetch()`, envía el token de la sesión cuando existe y trata las respuestas. Para crear productos hay que iniciar sesión como administrador; para hacer un pedido, como el cliente seleccionado.

Ambos clientes se comunican exclusivamente mediante HTTP. No importan `TiendaService` ni acceden directamente a los modelos del servidor. Se añade CORS para permitir que el frontend y la API funcionen en puertos locales distintos.

## Datos y simulación

La simulación crea dos usuarios, dos productos y un pedido de **120 €**. Al terminar, elimina uno de los productos. Los datos restantes pueden consultarse también desde la web y `/docs`, mientras siga ejecutándose la misma API.

Los usuarios, productos y pedidos se guardan **en memoria** y se pierden al reiniciar el servidor.

## Alcance

Esta versión incluye el cliente Python y el frontend con ejecución local. La prueba entre dos ordenadores indicada en el enunciado no se ha realizado.

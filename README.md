# Tienda online

**Autor:** Álvaro Dosil Pérez

Aplicación para gestionar una tienda online. Permite registrar usuarios, gestionar productos y realizar pedidos con control de stock.

## Tecnologías

- Python y FastAPI para la API.
- HTML, CSS y JavaScript para la interfaz web.
- Requests para el cliente Python de simulación.
- Docker y Docker Compose para ejecutar el backend y el frontend.

## Estructura

```text
Practica 3/
├── compose.yaml             # Arranque conjunto de backend y frontend
├── requirements.txt
├── Complemento.md
├── backend/                 # API y lógica de la tienda
│   ├── app/
│   ├── requirements.txt
│   ├── dockerfile
│   └── .dockerignore
├── frontend/               # Interfaz web y su imagen Docker
│   ├── index.html
│   ├── styles.css
│   ├── app.js
│   ├── dockerfile
│   └── .dockerignore
└── cliente/                # Cliente de simulación independiente
    ├── cliente.py
    └── requirements.txt
```

## Ejecutar con Docker Compose

Desde `Practica 3`, con Docker Desktop en ejecución:

```powershell
docker compose up -d --build
docker compose ps
```

Compose construye el código local. La API está en `http://127.0.0.1:8001/docs` y la tienda en `http://127.0.0.1:8081`. Estos puertos evitan el conflicto con el proyecto de cine.

En la tienda, comprueba que el campo **Servidor de la tienda** contiene `http://127.0.0.1:8001` y pulsa **Conectar**. El registro requiere contraseña (mínimo 8 caracteres). Después puedes iniciar sesión con el correo y la contraseña usados en el registro. El token se conserva solo en la memoria de la página y se borra al cerrar sesión o cambiar de servidor.

Para crear o eliminar productos, inicia sesión como **administrador**. Para crear un pedido, inicia sesión como **cliente** y selecciona tu propio usuario como comprador. Sin token, estas operaciones devuelven 401; con un usuario sin permiso, devuelven 403. El catálogo y el listado de usuarios se pueden consultar sin iniciar sesión.

La clave JWT de `backend/app/security.py` es únicamente para la práctica local; debe sustituirse antes de publicar la API.

Para ver los registros o detener los servicios:

```powershell
docker compose logs backend --tail 100
docker compose down
```

## Ejecutar el cliente de prueba

El cliente HTTP registra un cliente y un administrador, comprueba el rechazo de correos duplicados y obtiene un JWT para cada uno. Verifica los permisos al crear y eliminar productos y al crear pedidos, además del stock y el historial. Usa la contraseña `Ejemplo1234!` para ambas cuentas y genera correos nuevos en cada ejecución.

```powershell
py -m pip install -r cliente/requirements.txt
py cliente/cliente.py --base-url http://127.0.0.1:8001
```
## Almacenamiento

Los usuarios, productos y pedidos de la tienda se guardan **en memoria** y se pierden al reiniciar la API. Docker Compose no cambia este comportamiento.

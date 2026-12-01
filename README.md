# API de Productos (Back-end)

API REST hecha con Node.js y Express para gestionar los productos de una tienda. Usa MySQL como base de datos (con `mysql2`), autenticación con JWT y contraseñas cifradas con bcrypt.

Front-end que consume esta API: [PEGA AQUÍ EL ENLACE DEL REPO DEL FRONT-END]

## Requisitos

- Node.js 20.6 o superior (el proyecto usa `node --env-file`)
- MySQL 8 o superior
- Postman (opcional, para probar los endpoints)

## Instalación

1. Clona el repositorio e ingresa a la carpeta:
   ```bash
   git clone https://github.com/asonleonardo-max/API-back-end-.git
   cd API-back-end-
   ```

2. Instala las dependencias:
   ```bash
   npm install
   ```

3. Crea la base de datos y las tablas importando `tienda.sql`:
   ```bash
   mysql -u root -p < tienda.sql
   ```
   (o ejecútalo desde MySQL Workbench).

4. Crea tu archivo `.env` a partir del ejemplo:
   ```bash
   cp .env.example .env
   ```
   Y complétalo con tus datos:
   ```
   DB_HOST=localhost
   DB_USER=root
   DB_PASSWORD=tu_contraseña_de_mysql
   DB_NAME=tienda
   JWT_SECRET=una_clave_larga_y_secreta
   ```

## Ejecución

```bash
npm start
```

Modo desarrollo (se reinicia solo al guardar cambios):

```bash
npm run dev
```

La API queda disponible en `http://localhost:3000`.

## Estructura del proyecto

```
├── src/
│   ├── server.js                  punto de entrada (Express + CORS)
│   ├── db.js                      conexión a MySQL
│   ├── validaciones.js            validaciones (un mensaje por campo)
│   ├── routes/
│   │   ├── auth.routes.js         registro e inicio de sesión
│   │   └── productos.routes.js    CRUD de productos
│   └── middlewares/
│       └── auth.middleware.js     verificación del token JWT y rol
├── postman/
│   └── coleccion-api.json         colección de Postman
├── tienda.sql                     script para crear la base de datos
├── .env.example                   ejemplo de variables de entorno
└── package.json
```

## Endpoints

### Autenticación

| Método | Ruta | Descripción | Respuestas |
|--------|------|-------------|------------|
| POST | `/registro` | Registrar un usuario | 201, 400 |
| POST | `/login` | Iniciar sesión y recibir el token JWT | 200, 400, 401 |

Ejemplo de body para `/registro` y `/login`:

```json
{
  "email": "usuario@correo.com",
  "password": "1234"
}
```

El login responde:

```json
{ "token": "eyJhbGciOiJIUzI1NiIs..." }
```

### Productos

| Método | Ruta | Descripción | Token | Respuestas |
|--------|------|-------------|-------|------------|
| GET | `/productos` | Listar todos los productos | No | 200 |
| GET | `/productos/:id` | Obtener un producto por id | No | 200, 404 |
| POST | `/productos` | Crear un producto | Sí | 201, 400, 401 |
| PUT | `/productos/:id` | Reemplazar un producto completo | Sí | 200, 400, 401, 404 |
| PATCH | `/productos/:id` | Actualizar campos de un producto | Sí | 200, 400, 401, 404 |
| DELETE | `/productos/:id` | Eliminar un producto | Sí (rol admin) | 204, 401, 403, 404 |

Ejemplo de body para crear o reemplazar un producto:

```json
{
  "nombre": "Camiseta",
  "precio": 45000,
  "stock": 10
}
```

Las rutas protegidas necesitan el encabezado:

```
Authorization: Bearer <token>
```

## Códigos de estado

| Código | Significado |
|--------|-------------|
| 200 | OK |
| 201 | Creado |
| 204 | Eliminado (sin contenido) |
| 400 | Datos inválidos |
| 401 | Token faltante, inválido o vencido |
| 403 | No tienes el rol necesario (solo admin puede borrar) |
| 404 | Producto no encontrado |
| 500 | Error en la base de datos |

## Errores de validación

Cuando los datos llegan mal, la API responde con un mensaje por cada campo que tenga error, para que el front-end los muestre debajo de cada input:

```json
{
  "errores": {
    "nombre": "El nombre es obligatorio",
    "precio": "El precio debe ser un número mayor o igual a 0"
  }
}
```

## Pruebas con Postman

Importa el archivo `postman/coleccion-api.json` en Postman. Primero haz login para obtener el token y úsalo en el encabezado `Authorization` de las rutas protegidas.

## Autor

Anderson Leonardo Sarmiento Perez

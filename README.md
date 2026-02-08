# Backend - Digitalización de Boletas

API RESTful para la gestión de digitalización de boletas y facturas.

## 🚀 Instalación

1. Instalar dependencias:
```bash
npm install
```

2. Configurar variables de entorno en el archivo `.env`:
```
SUPABASE_URL=tu_url_de_supabase
SUPABASE_ANON_KEY=tu_api_key_anonima
PORT=3000
NODE_ENV=development
```

3. Iniciar servidor:
```bash
# Desarrollo
npm run dev

# Producción
npm start
```

## 📚 Endpoints API

### Proveedores
- `GET /api/proveedores` - Obtener todos los proveedores activos

### Productos
- `GET /api/productos` - Obtener todos los productos activos

### Compras
- `GET /api/compras` - Obtener todas las compras con detalles
- `GET /api/compras/:id` - Obtener compra específica con detalles
- `POST /api/compras` - Crear nueva compra
- `PUT /api/compras/:id` - Actualizar compra existente
- `DELETE /api/compras/:id` - Eliminar compra (y sus detalles)

### Detalles de Compra
- `POST /api/compras-detalles` - Crear detalle de compra

### Sistema
- `GET /api/health` - Health check del servidor

## 🏗️ Estructura del Proyecto

```
backend/
├── server.js          # Servidor principal Express
├── package.json       # Dependencias y scripts
├── .env              # Variables de entorno
└── README.md         # Documentación
```

## 🔧 Tecnologías

- **Node.js** - Runtime JavaScript
- **Express.js** - Framework web
- **Supabase** - Base de datos y backend como servicio
- **CORS** - Manejo de solicitudes cross-origin
- **dotenv** - Gestión de variables de entorno

## 📝 Formato de Datos

### Compra
```json
{
  "numero_documento": "001-022901",
  "tipo_documento": "BOLETA",
  "fecha_compra": "2024-01-15",
  "id_proveedor": 1,
  "total": 150.50,
  "observaciones": "Boleta manuscrita"
}
```

### Detalle de Compra
```json
{
  "id_compra": 1,
  "numero_linea": 1,
  "id_producto": 10,
  "cantidad": 2.0,
  "precio_unitario": 75.25,
  "total_linea": 150.50
}
```

## 🛡️ Seguridad

- Las credenciales de Supabase están en variables de entorno
- Validación de datos de entrada
- Manejo adecuado de errores
- CORS configurado para desarrollo

## 🚨 Errores Comunes

- **400 Bad Request**: Datos inválidos o faltantes
- **404 Not Found**: Recurso no encontrado
- **500 Internal Server Error**: Error del servidor

## 📊 Logs

El servidor incluye logging automático de todas las solicitudes HTTP con timestamp.

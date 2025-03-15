<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
</head>
<body>

<h1>API y Endpoints</h1>

<p>Esta API permite interactuar con el sistema <strong>Medication Tracker</strong>, proporcionando funcionalidades para la gestión de usuarios, medicamentos, tratamientos y mensajes con el asistente virtual.</p>

<h2>Introducción a la API</h2>
<ul>
    <li><strong>Base URL:</strong> <code>http://localhost:8000</code></li>
    <li><strong>Formato de respuesta:</strong> JSON (<code>application/json</code>)</li>
    <li><strong>Autenticación:</strong> Se usa <strong>JWT</strong> en los endpoints protegidos</li>
</ul>

<h2>Autenticación y Seguridad</h2>
<h3>Obtener Token de Acceso</h3>
<pre><code>POST /login</code></pre>

<h4>Request Body:</h4>

```json
{
  "email": "usuario@example.com",
  "password": "123456"
}
```

<h4>Response (200 OK):</h4>

```json
{
  "access_token": "eyJhbGciOiJIUz...",
  "token_type": "bearer"
}
```

<p>Este token debe enviarse en cada petición protegida con el encabezado:</p>
<pre><code>Authorization: Bearer TOKEN_AQUI</code></pre>

<h2>Lista de Endpoints</h2>
<table>
    <tr>
        <th>Método</th>
        <th>Endpoint</th>
        <th>Descripción</th>
    </tr>
    <tr><td>POST</td><td>/register</td><td>Registrar usuario</td></tr>
    <tr><td>POST</td><td>/login</td><td>Iniciar sesión y obtener token JWT</td></tr>
    <tr><td>GET</td><td>/profile</td><td>Obtener perfil del usuario autenticado</td></tr>
    <tr><td>PUT</td><td>/profile</td><td>Actualizar perfil del usuario</td></tr>
    <tr><td>GET</td><td>/meds</td><td>Buscar medicamento por código</td></tr>
    <tr><td>GET</td><td>/search</td><td>Autocompletar nombres de medicamentos</td></tr>
    <tr><td>POST</td><td>/sporadic</td><td>Registrar una medicación esporádica</td></tr>
    <tr><td>POST</td><td>/treatments</td><td>Registrar un tratamiento</td></tr>
    <tr><td>DELETE</td><td>/treatments/delete</td><td>Eliminar un tratamiento por nombre</td></tr>
    <tr><td>GET</td><td>/treatments</td><td>Obtener todos los tratamientos de un usuario</td></tr>
    <tr><td>POST</td><td>/messages</td><td>Enviar un mensaje al asistente virtual</td></tr>
</table>

<h2>Detalles de los Endpoints</h2>

<h3>🔹 Usuarios</h3>

<h4>Registrar un nuevo usuario</h4>
<pre><code>POST /register</code></pre>

<h4>Request Body:</h4>

```json
{
  "name": "Juan",
  "surname": "Pérez",
  "email": "juan@example.com",
  "password": "123456"
}
```

<h4>Response (201 Created):</h4>

```json
{
  "access_token": "eyJhbGciOiJIUz...",
  "token_type": "bearer"
}
```

<h3>🔹 Medicamentos</h3>

<h4>Buscar medicamento por código</h4>
<pre><code>GET /meds?code=CODIGO_MEDICAMENTO</code></pre>

<h4>Response (200 OK):</h4>

```json
{
  "name": "Paracetamol",
  "active_ingredient": "Acetaminofén",
  "presentation": "Tabletas 500mg"
}
```

<h3>🔹 Mensajes</h3>

<h4>Enviar un mensaje al asistente virtual</h4>
<pre><code>POST /messages</code></pre>

<h4>Request Body:</h4>

```json
{
  "text": "¿Cuándo debo tomar mi medicamento?"
}
```

<h4>Response (200 OK):</h4>

```json
{
  "text": "Debes tomarlo a las 8:00 AM y a las 8:00 PM.",
  "author": "assistant"
}
```

<h2>⚠️ Errores Comunes y Soluciones</h2>
<table>
    <tr>
        <th>Código</th>
        <th>Error</th>
        <th>Solución</th>
    </tr>
    <tr>
        <td>400</td>
        <td>Invalid request</td>
        <td>Verifica los datos enviados en el JSON</td>
    </tr>
    <tr>
        <td>401</td>
        <td>Unauthorized</td>
        <td>Asegúrate de enviar un token JWT válido</td>
    </tr>
    <tr>
        <td>404</td>
        <td>Not found</td>
        <td>El recurso solicitado no existe</td>
    </tr>
    <tr>
        <td>500</td>
        <td>Internal Server Error</td>
        <td>Puedes revisar los logs para más detalles</td>
    </tr>
</table>

<h2>✅ Buenas Prácticas</h2>
<ul>
    <li><strong>Usar autenticación JWT</strong> en todas las peticiones protegidas.</li>
    <li><strong>Validar los datos de entrada</strong> antes de hacer las solicitudes.</li>
    <li><strong>Manejar los errores adecuadamente</strong> para evitar fallos inesperados.</li>
    <li><strong>Optimizar las consultas en MongoDB</strong> para mejorar el rendimiento.</li>
</ul>

<hr>

</body>
</html>

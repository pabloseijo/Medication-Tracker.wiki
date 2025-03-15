<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Base de Datos y Modelos</h1>
<p>Esta sección detalla la estructura de la base de datos utilizada en <strong>Medication Tracker</strong>. Se usa <strong>MongoDB</strong> como base de datos NoSQL para almacenar la información de usuarios, medicamentos, mensajes y registros de consumo.</p>
<h2>Visión General</h2>
<p>La base de datos está organizada en diferentes colecciones, cada una diseñada para almacenar un tipo específico de información. A continuación, se detallan las principales colecciones y sus respectivos modelos.</p>
<h2>Estructura de la Base de Datos</h2>
<pre><code>DATABASE: medication_tracker

  ├── users
  │   ├── _id (ObjectId)
  │   ├── name (string)
  │   ├── surname (string)
  │   ├── email (string, unique)
  │   ├── password_hash (string)
  │   ├── age (float)
  │   ├── height (float)
  │   ├── weight (float)
  │   ├── diabetes (bool)
  │   ├── hypertension (bool)
  │   ├── isMedic (bool)
  │   ├── patients (array of Objects -&gt; email)
  │
  ├── medications
  │   ├── _id (ObjectId)
  │   ├── user_id (ObjectId -&gt; users._id)
  │   ├── name (string)
  │   ├── cantidad (int)
  │   ├── moments (array of bool)
  │   ├── inicio (datetime)
  │   ├── duration_days (int)
  │
  ├── messages
  │   ├── _id (ObjectId)
  │   ├── user_id (ObjectId -&gt; users._id)
  │   ├── text (string)
  │   ├── author ("user" | "assistant")
</code></pre>
<h2>Explicación de Cada Colección</h2>
<h3><strong>🔹 Users (Usuarios)</strong></h3>
<p>Guarda la información de los usuarios registrados.</p>

Campo | Tipo | Descripción
-- | -- | --
_id | ObjectId | Identificador único del usuario
name | string | Nombre del usuario
surname | string | Apellido del usuario
email | string (único) | Correo electrónico
password_hash | string | Hash de la contraseña (bcrypt)
age | float | Edad del usuario
height | float | Altura del usuario en cm
weight | float | Peso del usuario en kg
diabetes | bool | Indica si el usuario tiene diabetes
hypertension | bool | Indica si el usuario tiene hipertensión
isMedic | bool | Indica si el usuario es un profesional sanitario
patients | array | Lista de pacientes asignados (si es médico)


<h2>🔍 Consultas Útiles en MongoDB</h2>
<h3><strong>Obtener todos los tratamientos de un usuario</strong></h3>
<pre><code class="language-json">db.medications.find({ "user_id": "USER_ID_AQUI" })
</code></pre>
<h3><strong>Obtener todos los registros de consumo de un usuario</strong></h3>
<pre><code class="language-json">db.medication_logs.find({ "user_id": "USER_ID_AQUI" })
</code></pre>
<h3><strong>Obtener todos los mensajes de un usuario</strong></h3>
<pre><code class="language-json">db.messages.find({ "user_id": "USER_ID_AQUI" })
</code></pre>
<h2>Seguridad y Buenas Prácticas</h2>
<p><strong>No almacenar contraseñas en texto plano</strong> (usar bcrypt).
<strong>Usar autenticación JWT o OAuth2 para proteger el acceso a la API</strong>.
<strong>Evitar exponer información sensible de los usuarios</strong> en respuestas JSON.
<strong>Indexar los campos de búsqueda en MongoDB</strong> para mejorar el rendimiento.</p>
<hr>

</body>
</html>
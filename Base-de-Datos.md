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
<h3>🔹 Users (Usuarios)</h3>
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

<h3>🔹 Medications (Medicamentos)</h3>
<p>Almacena información sobre los medicamentos registrados por los usuarios, permitiendo gestionar tanto <strong>medicaciones esporádicas</strong> como <strong>tratamientos recurrentes</strong>.</p>

<table>
    <tr>
        <th>Campo</th>
        <th>Tipo</th>
        <th>Descripción</th>
    </tr>
    <tr>
        <td>_id</td>
        <td>ObjectId</td>
        <td>Identificador único del medicamento</td>
    </tr>
    <tr>
        <td>user_id</td>
        <td>ObjectId</td>
        <td>Referencia al usuario que registra el medicamento</td>
    </tr>
    <tr>
        <td>name</td>
        <td>string</td>
        <td>Nombre del medicamento</td>
    </tr>
    <tr>
        <td>cantidad</td>
        <td>int</td>
        <td>Cantidad total de dosis disponibles</td>
    </tr>
    <tr>
        <td>moments</td>
        <td>array of bool</td>
        <td>Lista de booleanos que indican en qué momentos del día se debe tomar el medicamento</td>
    </tr>
    <tr>
        <td>inicio</td>
        <td>datetime</td>
        <td>Fecha de inicio del tratamiento</td>
    </tr>
    <tr>
        <td>duration_days</td>
        <td>int</td>
        <td>Número de días que durará el tratamiento</td>
    </tr>
</table>

<p><strong>Notas sobre la colección Medications:</strong></p>
<ul>
    <li>Los <strong>medicamentos esporádicos</strong> tienen un <code>duration_days</code> de <code>1</code>, mientras que los <strong>tratamientos recurrentes</strong> tienen valores mayores.</li>
    <li>Se pueden registrar varias dosis al día usando la estructura de <code>moments</code>.</li>
    <li>El <code>user_id</code> permite vincular cada medicamento con un usuario en específico.</li>
</ul>

<h3>🔹 Messages (Mensajes del Chat)</h3>
<p>Almacena el historial de mensajes intercambiados entre el usuario y el <strong>asistente virtual</strong>, permitiendo la navegación y recuperación de conversaciones pasadas.</p>

<table>
    <tr>
        <th>Campo</th>
        <th>Tipo</th>
        <th>Descripción</th>
    </tr>
    <tr>
        <td>_id</td>
        <td>ObjectId</td>
        <td>Identificador único del mensaje</td>
    </tr>
    <tr>
        <td>user_id</td>
        <td>ObjectId</td>
        <td>Identificador del usuario que envió o recibió el mensaje</td>
    </tr>
    <tr>
        <td>text</td>
        <td>string</td>
        <td>Contenido del mensaje</td>
    </tr>
    <tr>
        <td>author</td>
        <td>string</td>
        <td>Indica quién escribió el mensaje (<code>"user"</code> o <code>"assistant"</code>)</td>
    </tr>
</table>

<p><strong>Notas sobre la colección Messages:</strong></p>
<ul>
    <li>Los <strong>mensajes son persistentes</strong>, permitiendo que el usuario recupere su historial de conversaciones.</li>
    <li>Se pueden <strong>ordenar cronológicamente</strong> usando el <code>_id</code> o un campo de timestamp adicional.</li>
    <li>El campo <code>author</code> diferencia entre mensajes escritos por el usuario (<code>"user"</code>) y por el asistente (<code>"assistant"</code>).</li>
</ul>


<h2>Consultas Útiles en MongoDB</h2>

<h3>Añadir un tratamiento para un usuario</h3>

```python
async def add_treatment(collection: AsyncIOMotorCollection, treatment: Medication) -> Optional[str]:
    """Añade un tratamiento para el usuario asociado."""
    result = await collection.insert_one(treatment.model_dump())
    return str(result.inserted_id)
```

<h3>Eliminar un tratamiento de un usuario</h3>

```python
async def delete_treatment(collection: AsyncIOMotorCollection, treatment: Medication) -> Optional[str]:
    """Elimina un tratamiento para el usuario asociado."""
    result = await collection.delete_one(treatment.model_dump())
    return str(result.deleted_id)
```

<h3>Obtener todos los tratamientos de un usuario</h3>

```python
async def get_all_treatments(collection: AsyncIOMotorCollection, user_id: str) -> List[dict]:
    """Obtiene todos los tratamientos de un usuario."""
    treatments = []
    async for treatment in collection.find({"user_id": user_id}):
        treatment["_id"] = str(treatment["_id"])
        treatments.append(treatment)
    return treatments
```

<h3>Obtener todas las medicaciones esporádicas de un usuario</h3>

```python
async def get_all_sporadic_medications(collection: AsyncIOMotorCollection, user_id: str) -> List[dict]:
    """Obtiene todas las medicaciones esporádicas de un usuario."""
    medications = []
    async for medication in collection.find({"user_id": user_id}):
        medication["_id"] = str(medication["_id"])
        medication["user_id"] = str(medication["user_id"])
        medications.append(medication)
    return medications
```

<h3>Obtener todos los mensajes de un usuario</h3>

```python
async def get_all_user_conversation(collection: AsyncIOMotorCollection, user_id: str) -> List[Dict[Literal["role", "content"], str]]:
    """Devuelve todos los mensajes de las conversaciones del usuario."""
    messages = []
    async for message in collection.find({"user_id": user_id}):
        messages.append({"role": message["author"], "content": message["text"]})
    return messages
```

<h2>Seguridad y Buenas Prácticas</h2>
<ul>
<li><strong>No almacenar contraseñas en texto plano</strong> (usar bcrypt).</li>
<li><strong>Usar autenticación JWT o OAuth2 para proteger el acceso a la API</strong>.</li>
<li><strong>Evitar exponer información sensible de los usuarios</strong> en respuestas JSON.</li>
<li><strong>Indexar los campos de búsqueda en MongoDB</strong> para mejorar el rendimiento.</li>
</ul>
<hr>
<!--EndFragment-->
</body>
</html>
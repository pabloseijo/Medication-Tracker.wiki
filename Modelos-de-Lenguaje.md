<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Modelos de Lenguaje - Medication Tracker</title>
</head>
<body>

<h1>Modelos de Lenguaje en Medication Tracker</h1>

<h2>Introducción</h2>
<p>Medication Tracker cuenta con un asistente virtual llamado <strong>Alex</strong>. Su función es ayudar a los usuarios a navegar por la aplicación, registrar medicamentos y obtener información general sobre ellos.</p>
<p>Alex no proporciona asesoramiento médico ni realiza diagnósticos. En caso de dudas médicas, siempre recomienda consultar a un profesional de la salud.</p>

<h2>¿Cómo funciona el asistente virtual?</h2>
<p>El asistente utiliza un modelo de lenguaje basado en inteligencia artificial para interpretar preguntas y generar respuestas.</p>
<ul>
    <li>Sigue instrucciones predefinidas para garantizar respuestas claras y concisas.</li>
    <li>Responde preguntas sobre el uso de la aplicación, como registrar medicamentos y revisar tratamientos.</li>
    <li>No ofrece diagnósticos médicos ni recomienda medicamentos.</li>
</ul>

<h3>Ejemplos de preguntas y respuestas</h3>
<table border="1">
    <tr>
        <th>❓ Pregunta</th>
        <th>✅ Respuesta posible</th>
        <th>❌ No responde</th>
    </tr>
    <tr>
        <td>¿Cómo agrego un medicamento?</td>
        <td>Explica el proceso paso a paso.</td>
        <td>No realiza cambios automáticos en la cuenta del usuario.</td>
    </tr>
    <tr>
        <td>¿Para qué sirve el Paracetamol?</td>
        <td>Proporciona información general basada en fuentes médicas.</td>
        <td>No recomienda dosis específicas ni alternativas.</td>
    </tr>
    <tr>
        <td>Tengo dolor de cabeza, ¿qué debo tomar?</td>
        <td>Indica que debe consultar a un médico o farmacéutico.</td>
        <td>No recomienda medicamentos específicos.</td>
    </tr>
</table>

<h2>Modelos de lenguaje disponibles</h2>
<p>El asistente funciona con un modelo de lenguaje que puede modificarse en el código, lo que permite adaptarlo a diferentes necesidades.</p>

<h3>Modelo actual utilizado</h3>
<ul>
    <li><strong>Nombre:</strong> r1-1776</li>
    <li><strong>Proveedor:</strong> Perplexity AI</li>
    <li><strong>Función:</strong> Procesa preguntas y genera respuestas basadas en instrucciones predefinidas.</li>
</ul>

<h3>Cómo cambiar el modelo</h3>
<p>El modelo de lenguaje utilizado está definido en el código en la variable <code>MODEL</code>:</p>

<pre><code>MODEL = "r1-1776"</code></pre>

<p>Si se desea cambiar el modelo, se puede modificar la variable y reemplazar el valor por otro modelo compatible, como:</p>

<pre><code>MODEL = "gpt-4-turbo"</code></pre>

<p><strong>Nota:</strong> Cambiar el modelo puede alterar el comportamiento del asistente y requerir ajustes en las instrucciones.</p>

<h2>Personalización del asistente</h2>

<h3>Modificar el nombre del asistente</h3>
<p>Actualmente el asistente se llama <strong>Alex</strong>. Para cambiar su nombre, se debe modificar la sección donde se define el <code>system_prompt</code>:</p>

<pre><code>"Eres Alex, el Asistente Virtual de Medication Tracker..."</code></pre>

<h3>Modificar el tono y estilo de conversación</h3>
<p>Las reglas y el comportamiento del asistente pueden ajustarse modificando el contenido de <code>system_prompt["content"]</code>. Esto permite adaptar el tono de las respuestas para que sean más formales o más técnicas.</p>

<h2>Limitaciones y futuras mejoras</h2>
<ul>
    <li>Integración con modelos de diferentes proveedores como OpenAI, Cohere o Mistral.</li>
    <li>Opción para que los usuarios puedan seleccionar el modelo de lenguaje desde la configuración de la aplicación.</li>
    <li>Mejoras en la personalización de respuestas mediante entrenamiento adicional.</li>
</ul>

<hr>
<p>Para más información sobre los modelos de lenguaje en Medication Tracker, se recomienda revisar la documentación del proveedor del modelo en uso.</p>

</body>
</html>

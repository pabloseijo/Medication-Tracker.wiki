# Instalación y Configuración

Esta guía proporciona instrucciones detalladas para instalar y configurar **Medication Tracker** en tu entorno local.

## Requisitos Previos
Antes de comenzar, asegúrate de tener instalados los siguientes programas:

- **Docker** y **Docker Compose**
- **Node.js** y **npm** (versión 18+ recomendada)
- **Python 3.13** y **Pipenv**

## Pasos para la Instalación

### 1️⃣ Clonar el Repositorio
Abre una terminal y ejecuta el siguiente comando:

```sh
git clone https://github.com/pabloseijo/Medication-Tracker.git
cd Medication-Tracker
```

### 2️⃣ Configurar Variables de Entorno
Crea un archivo **`.env`** en la raíz del proyecto y añade lo siguiente:

```env
MONGO_URI=mongodb://mongo:27017
DATABASE_NAME=medication_tracker
TYPESENSE_API_KEY=your_typesense_api_key
SECRET_KEY=your_secret_key
```

> ⚠️ **Nota:** Nunca subas este archivo a un repositorio público.

### 3️⃣ Iniciar los Servicios con Docker
Ejecuta el siguiente comando para construir y levantar los servicios:

```sh
sudo docker-compose up --build -d
```

Para detener los servicios, usa:

```sh
docker-compose down
```

### 4️⃣ Iniciar el Frontend
Dirígete a la carpeta del frontend e instala las dependencias necesarias:

```sh
cd frontend
npm install
npx expo start --clear
```

### 5️⃣ Acceder a la Aplicación
Después de iniciar los servicios, accede a la aplicación en tu navegador:

- **Frontend:** [http://localhost:8081/](http://localhost:8081)
- **Backend:** [http://localhost:8000/](http://localhost:8000)

## Solución de Problemas
Si encuentras errores durante la instalación, revisa los siguientes puntos:

- **Error de conexión a MongoDB:** Asegúrate de que el servicio de MongoDB está corriendo correctamente.
- **Problemas con Docker:** Verifica que Docker y Docker Compose están instalados y en ejecución.
- **Errores en el frontend:** Intenta borrar la caché de Expo con `npx expo start --clear`.

Si el problema persiste, consulta la [[sección de Preguntas Frecuentes (FAQ)](https://github.com/tu-repo/wiki/faq)](https://github.com/tu-repo/wiki/faq) o abre un issue en el repositorio.

---

Ahora tienes Medication Tracker listo para usarse. 🎯
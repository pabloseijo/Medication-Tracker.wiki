# Estructura del Proyecto

Esta sección describe la organización del código en **Medication Tracker**, diferenciando entre el frontend y el backend, así como los archivos clave del proyecto.

## Visión General
Medication Tracker sigue una arquitectura de **frontend y backend desacoplados**, donde la interfaz de usuario se ejecuta en **React Native con Expo**, mientras que el backend está construido con **FastAPI** y utiliza **MongoDB** como base de datos.

## Estructura del Repositorio

```
Medication-Tracker/
│── frontend/                  # Código del frontend
│   ├── components/            # Componentes reutilizables de UI
│   ├── screens/               # Pantallas principales de la aplicación
│   ├── hooks/                 # Hooks personalizados
│   ├── app/                   # Configuración principal
│   ├── global.css             # Estilos globales con TailwindCSS
│   ├── package.json           # Dependencias del frontend
│   ├── Dockerfile             # Configuración de Docker
│   ├── .dockerignore          # Archivos a ignorar por Docker
│
│── backend/                   # Código del backend
│   ├── app/
│   │   ├── crud/              # Operaciones CRUD para MongoDB
│   │   ├── routes/            # Rutas de la API con FastAPI
│   │   ├── schemas/           # Modelos de datos con Pydantic
│   │   ├── services/          # Lógica de negocio y servicios externos
│   │   ├── utils/             # Funciones auxiliares
│   ├── Pipfile                # Dependencias del backend
│   ├── Dockerfile             # Configuración de Docker
│   ├── .dockerignore          # Archivos a ignorar por Docker
│
│── docker-compose.yml          # Orquestación con Docker Compose
```

## Descripción de Componentes Clave

### **Frontend (React Native + Expo)**
El frontend es una aplicación móvil construida con **React Native** utilizando **Expo** para facilitar el desarrollo. Algunas tecnologías clave incluyen:

- **TypeScript** para tipado seguro.
- **TailwindCSS** para estilos.
- **Expo** para la gestión de permisos y funcionalidades nativas.
- **React Navigation** para la gestión de rutas en la app.

### **Backend (FastAPI + MongoDB)**
El backend está desarrollado con **FastAPI**, proporcionando una API REST rápida y eficiente. Se encarga de la autenticación, gestión de usuarios, almacenamiento de medicamentos y procesamiento de datos.

- **FastAPI** para la API principal.
- **MongoDB** como base de datos NoSQL.
- **Typesense** para indexación y búsqueda rápida de medicamentos.
- **Pydantic** para validación de datos.

### **Docker y Orquestación**
El proyecto utiliza **Docker** para gestionar los entornos de desarrollo y producción de manera reproducible. Con **Docker Compose**, se despliegan los contenedores de:

- **Frontend (React Native en modo desarrollo).**
- **Backend (FastAPI y dependencias).**
- **MongoDB (Base de datos).**
- **Typesense (Buscador de medicamentos).**

## Diagrama de Arquitectura
*(Aquí se incluirá el diagrama de arquitectura para visualizar cómo se comunican los componentes.)*



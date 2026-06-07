# Vision-RAG-Monumentos-MX

Este repositorio contiene el código fuente de un sistema interactivo de asistencia turística que combina Visión por Computadora y Procesamiento de Lenguaje Natural (NLP) para identificar monumentos históricos mexicanos y proporcionar información cultural verídica mediante una interfaz de chat.

## 🚀 Características Principales

* **Detección Visual en Tiempo Real:** Utiliza el modelo **YOLOv8n** (sometido a *fine-tuning*) para identificar con alta precisión monumentos arquitectónicos.
* **Mitigación de Alucinaciones (RAG):** Integra una arquitectura de Generación Aumentada por Recuperación (Micro-RAG) para obligar al modelo de lenguaje a utilizar únicamente datos históricos curados y verificados.
* **Agente Conversacional:** Implementa **LLaMA 3.1 (8B)** a través de Ollama para interactuar con el turista de forma natural y responder preguntas específicas sobre la estructura detectada.
* **Arquitectura Desacoplada:** Backend robusto construido con **FastAPI** y una interfaz gráfica interactiva y amigable desarrollada en **Streamlit**.

## 🏗️ Arquitectura del Sistema

1. **Frontend (Streamlit):** Interfaz web que permite la carga de imágenes y despliega la interacción del chat.
2. **Backend (FastAPI):** Microservicio que orquesta la inferencia visual, inyecta el contexto RAG y se comunica con el LLM.
3. **Motor de Inferencia LLM:** Servidor local de Ollama ejecutando el modelo LLaMA 3.1.
    
## 📋 Requisitos Previos

Asegúrate de tener instalados los siguientes componentes antes de ejecutar el proyecto:
* Python 3.9 o superior.
* [Ollama](https://ollama.com/) con el modelo `llama3.1:8b` descargado localmente (`ollama run llama3.1:8b`).
* Librerías de Python: `ultralytics`, `fastapi`, `uvicorn`, `streamlit`, `opencv-python`, `requests`.

## ⚙️ Instalación y Ejecución

Clona este repositorio y navega a la carpeta del proyecto:

```bash
git clone [https://github.com/TuUsuario/Monumenta-AI-Turismo.git](https://github.com/TuUsuario/Monumenta-AI-Turismo.git)
cd Monumenta-AI-Turismo

```

## 🚀 Ejecución Local

Para levantar el sistema de manera local, es necesario ejecutar los servicios en **tres terminales distintas**, respetando el siguiente orden:

### 1️⃣ Servidor LLM (Ollama)

```bash
ollama serve
```

### 2️⃣ Backend API (FastAPI)

```bash
uvicorn backend_api:app --reload
```

### 3️⃣ Frontend (Streamlit)

```bash
streamlit run app.py
```

---

## 🤝 Contribuciones y Expansión del Dataset

Este proyecto es de **código abierto** y ha sido desarrollado **sin fines de lucro** para promover el conocimiento libre y la preservación digital del patrimonio. Las contribuciones mediante **Pull Requests** son completamente bienvenidas.

Si deseas colaborar ampliando el conjunto de datos de entrenamiento para **YOLOv8** mediante la incorporación de nuevas clases de monumentos, se recomienda realizar la anotación manual de las imágenes (trazado de *bounding boxes*) utilizando la herramienta **LabelImg**.

> **Nota para usuarios de Linux:** presta especial atención a la sensibilidad entre mayúsculas y minúsculas al ejecutar el comando en la terminal. Debes escribir `labelImg` y no `labelimg`, ya que esto puede provocar errores al iniciar correctamente el entorno virtual.

---

## 📄 Licencia

Este proyecto se distribuye bajo la licencia **GNU General Public License v3.0**. Ver el archivo [LICENSE](LICENSE) para más detalles.

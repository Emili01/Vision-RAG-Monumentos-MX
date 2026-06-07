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

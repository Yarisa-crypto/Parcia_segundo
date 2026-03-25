# Proyecto: punto2

Descripción
-----------
Pequeña API en FastAPI que expone un endpoint para generar texto usando la API de Google GenAI (Gemini). El servidor carga variables de entorno desde un archivo `.env` y usa la clave `GEMINI_API_KEY` para autenticar las llamadas.

Estructura
---------
- [main.py](main.py) — aplicación FastAPI con el endpoint `/llm/{prompt}`.
- [requirements.txt](requirements.txt) — dependencias del proyecto.

Dependencias principales
------------------------
Las dependencias están listadas en `requirements.txt`. Las usadas directamente por el proyecto son, entre otras:

- `fastapi`
- `uvicorn`
- `python-dotenv`
- `google-genai` (cliente de Gemini)

Instalación
-----------
1. Crear y activar un entorno virtual (recomendado):

```bash
python -m venv .venv
source .venv/bin/activate
```

2. Instalar dependencias:

```bash
pip install -r requirements.txt
```

Variables de entorno
--------------------
Crear un archivo `.env` en la raíz con la siguiente variable:

```
GEMINI_API_KEY=tu_api_key_aqui
```

Uso
---
Arrancar la aplicación con `uvicorn`:

```bash
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

Endpoint
--------
- `GET /llm/{prompt}` — envía `prompt` al modelo Gemini y devuelve la respuesta como JSON.

Ejemplo con curl:

```bash
curl "http://localhost:8000/llm/Hola%20mundo"
```

Respuesta esperada (ejemplo):

```json
{"Respuesta": "Texto generado por el modelo..."}
```

Notas y recomendaciones
----------------------
- Mantener la `GEMINI_API_KEY` privada; no subir `.env` al control de versiones.
- Revisar `requirements.txt` y pinnear versiones según necesidades de despliegue.
- Este README es una base; amplíalo con ejemplos, tests y un `Dockerfile` si es necesario.

Licencia
--------
Por definir.

Contacto
-------
Si necesitas ayuda con la configuración o pruebas, indícalo y puedo añadir instrucciones adicionales.

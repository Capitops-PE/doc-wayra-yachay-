# Radio-Clase IA — Backend

Backend de **Radio-Clase IA**, una herramienta para docentes rurales de Educación Inicial (aulas multiedad de **3, 4 y 5 años**). El docente elige un tema de matemática y las edades de su aula; el sistema genera un **pack** listo para usar sin smartphones:

- 🔊 **Audio** de la radio-clase (voz de profesora, con pausas reales y frases en quechua opcionales).
- 📄 **Cuadernillo PDF** imprimible con imágenes para colorear y ejercicios diferenciados por edad.
- 📝 **Guion** de la radio-clase.
- 🖼️ **Imágenes** por edad.

Todo se basa en el **Programa Curricular de Educación Inicial** del Ministerio de Educación del Perú (área de Matemática, Ciclo II).

> Este repositorio contiene solo el **backend** (API REST). El frontend está en un repositorio aparte y consume esta API.

---

## Tabla de contenidos

1. [Cómo funciona](#cómo-funciona)
2. [Tecnologías](#tecnologías)
3. [Estructura del proyecto](#estructura-del-proyecto)
4. [Requisitos](#requisitos)
5. [Puesta en marcha](#puesta-en-marcha)
6. [Configuración](#configuración)
7. [API REST](#api-rest)
8. [Ciclo de vida de un pack](#ciclo-de-vida-de-un-pack)
9. [Probar desde la terminal](#probar-desde-la-terminal)
10. [Estado actual y pendientes](#estado-actual-y-pendientes)
11. [Fuentes de datos y uso de IA](#fuentes-de-datos-y-uso-de-ia)
12. [Equipo](#equipo)

---

## Cómo funciona

Cada pack se genera con un pipeline de tres llamadas a Gemini (Vertex AI):

```
Tema + edades
     │
     ▼
1. RAG + plan (rag.py)
   Busca en el currículo el desempeño de cada edad (embeddings + similitud coseno,
   filtrado por edad) y Gemini arma el plan de clase en JSON.
     │
     ▼
2. Guion (guion.py)
   Gemini convierte el plan en texto de radio con marcas [PAUSA Ns]
   y frases cortas en quechua (opcional).
     │
     ▼
3. Producción con function calling (produccion.py)
   Gemini elige las funciones y el backend las ejecuta:
     • generar_audio       → voz TTS; las pausas se vuelven silencio real (WAV / MP3)
     • generar_imagenes    → una ilustración para colorear por bloque (en paralelo)
     • generar_cuadernillo → PDF imprimible con ReportLab
     │
     ▼
Pack en  packs/<id>/  (audio, cuadernillo.pdf, guion.txt, imagenes/, plan.json, pack.json)
```

La generación corre **en segundo plano**: `POST /api/packs` responde enseguida con el `id` y el cliente consulta el estado con `GET /api/packs/{id}` hasta que sea `listo` o `error` (suele tardar de 1 a 2 minutos).

## Tecnologías

| Componente | Tecnología |
|---|---|
| API | Python, **FastAPI**, Uvicorn, Pydantic |
| IA | **Gemini en Vertex AI** (`google-genai`): texto, embeddings, TTS e imágenes |
| RAG | Embeddings `gemini-embedding-001` + similitud coseno sobre un índice local (`indice.json`) |
| PDF | ReportLab |
| Audio | WAV (nativo) y MP3 opcional con `ffmpeg` |
| Almacenamiento | Archivos en la carpeta `packs/` (un `pack.json` por pack) |

Modelos por defecto (proyecto de Google Cloud `ge-upc-hack-02`): `gemini-3.8-flash`, `gemini-embedding-001`, `gemini-3.8-flash-tts`, `gemini-3.1-flash-image`. Se cambian con variables de entorno (ver [Configuración](#configuración)).

## Estructura del proyecto

```
radioclase_mvp/
├── app.py            # API FastAPI (endpoints)
├── pipeline.py       # Orquesta el pack: plan → guion → producción
├── rag.py            # Búsqueda en el currículo + generación del plan
├── guion.py          # Plan → guion de radio con pausas y quechua
├── produccion.py     # Function calling: audio, imágenes y cuadernillo PDF
├── generar_pack.py   # Genera un pack desde la terminal (pruebas y demos)
├── indexar.py        # Crea indice.json con los embeddings (una sola vez)
├── config.py         # Proyecto, regiones y modelos; cliente de Vertex AI
├── catalogo.json     # Catálogo de los 45 fragmentos (15 temas × 3 edades)
├── fragmentos/       # Textos del Programa Curricular (tema01_edad3.txt, ...)
└── requirements.txt
```

Archivos que se crean al ejecutar y **no se suben al repositorio**: `indice.json` y `packs/`.

El proyecto `rag_matematica_inicial` es la versión inicial, que contiene solo el RAG (`rag.py`, `indexar.py`, `probar_rag.py`). Su lógica quedó integrada en este backend.

## Requisitos

- Python 3.10 o superior
- Una cuenta de Google con acceso al proyecto de Google Cloud (Vertex AI)
- [Google Cloud CLI](https://cloud.google.com/sdk/docs/install) (`gcloud`)
- Opcional: `ffmpeg` para generar el audio también en MP3 (más liviano para USB o radio)

## Puesta en marcha

Los comandos son para **Windows PowerShell**; en Linux o macOS cambia `gcloud.cmd` por `gcloud`.

```powershell
# 1. Entrar a la carpeta del backend
cd radioclase_mvp

# 2. (Recomendado) entorno virtual
python -m venv .venv
.venv\Scripts\Activate.ps1

# 3. Instalar dependencias
pip install -r requirements.txt

# 4. Iniciar sesión en Google Cloud (no se usa API key)
gcloud.cmd auth application-default login

# 5. Crear el índice del RAG (una sola vez; son 45 fragmentos)
python indexar.py

# 6. Levantar la API
python -m uvicorn app:app --reload
```

La API queda en `http://localhost:8000`. La documentación interactiva (Swagger) está en **`http://localhost:8000/docs`**.

## Configuración

Todo se puede cambiar con variables de entorno, sin tocar el código (valores por defecto entre paréntesis):

| Variable | Descripción |
|---|---|
| `GOOGLE_CLOUD_PROJECT` | Proyecto de Google Cloud (`ge-upc-hack-02`) |
| `GOOGLE_CLOUD_LOCATION` | Región principal (`global`) |
| `GOOGLE_CLOUD_LOCATION_ALT` | Región alterna si un modelo no existe en la principal (`us-central1`) |
| `GEMINI_MODEL` | Modelo para plan, guion y function calling (`gemini-3.8-flash`) |
| `EMBEDDING_MODEL` | Modelo de embeddings (`gemini-embedding-001`) |
| `EMBEDDING_LOCATION` | Región de los embeddings (`us-central1`) |
| `TTS_MODEL` | Modelo de voz (`gemini-3.8-flash-tts`) |
| `TTS_VOICE` | Voz TTS (`Kore`) |
| `IMAGE_MODEL` | Modelo de imágenes (`gemini-3.1-flash-image`) |

Ejemplo en PowerShell:

```powershell
$env:GOOGLE_CLOUD_PROJECT = "mi-proyecto"
$env:TTS_VOICE = "Kore"
python -m uvicorn app:app --reload
```

## API REST

Prefijo: `/api`. Los cuerpos y respuestas son JSON, salvo las descargas.

| Método | Ruta | Descripción |
|---|---|---|
| `GET` | `/api/temas` | Lista los 15 temas del currículo (`[{ "id", "tema" }]`) para sugerir en el formulario |
| `POST` | `/api/packs` | Inicia la generación de un pack. Responde `{ "id", "estado": "generando" }` |
| `GET` | `/api/packs` | Lista todos los packs, del más reciente al más antiguo |
| `GET` | `/api/packs/{id}` | Estado y datos de un pack (usar para consultar el avance) |
| `GET` | `/api/packs/{id}/audio` | Descarga el audio (`.mp3` si hay `ffmpeg`, si no `.wav`) |
| `GET` | `/api/packs/{id}/cuadernillo` | Descarga el cuadernillo PDF |
| `GET` | `/api/packs/{id}/guion` | Descarga el guion (texto plano UTF-8) |
| `GET` | `/api/packs/{id}/imagenes/{n}` | Imagen número `n` del pack (empieza en 0) |
| `POST` | `/api/packs/{id}/radio` | **Mock**: marca el pack para la radio comunitaria (no envía nada) |

### Crear un pack

`POST /api/packs`

```json
{
  "tema": "contar las ovejas que entran al corral",
  "edades": [3, 4, 5],
  "indicacion": "con ejemplos de la chacra",
  "quechua": true
}
```

| Campo | Tipo | Notas |
|---|---|---|
| `tema` | texto | Obligatorio, mínimo 3 caracteres |
| `edades` | lista de enteros | Valores permitidos: 3, 4, 5. Por defecto `[3, 4, 5]` |
| `indicacion` | texto | Opcional. Por defecto `"ninguna"` |
| `quechua` | booleano | Incluir frases en quechua. Por defecto `true` |

Respuesta:

```json
{ "id": "a1b2c3d4", "estado": "generando" }
```

Errores: `400` si no hay ninguna edad válida entre 3, 4 y 5; `422` si el cuerpo no cumple el formato.

### Consultar un pack

`GET /api/packs/{id}` devuelve el contenido de su `pack.json`. Con el pack listo:

```json
{
  "id": "a1b2c3d4",
  "tema": "contar las ovejas que entran al corral",
  "edades": [3, 4, 5],
  "estado": "listo",
  "paso": "Listo",
  "creado": "2026-11-28 12:00",
  "audio": "audio.mp3",
  "duracion_segundos": 720,
  "cuadernillo": "cuadernillo.pdf",
  "imagenes": [
    { "bloque": 0, "dirigido_a": "todas las edades", "archivo": "imagenes/bloque0.png" }
  ],
  "fragmentos": [
    { "edad": 3, "tema_id": 2, "tema": "Contar objetos", "desempeno": "...", "similitud": 0.82 }
  ],
  "segundos_generacion": 95
}
```

Si falla, `estado` es `"error"` y el campo `error` trae el mensaje. Si el pack no existe responde `404`.

## Ciclo de vida de un pack

| `estado` | Significado |
|---|---|
| `generando` | En proceso. El campo `paso` indica la etapa: buscando en el currículo, escribiendo el guion, grabando el audio y dibujando las imágenes |
| `listo` | Todos los archivos están disponibles para descargar |
| `error` | Falló la generación; ver el campo `error` |

Recomendación para el cliente: consultar `GET /api/packs/{id}` cada 2 o 3 segundos hasta que `estado` deje de ser `generando`.

## Probar desde la terminal

Sin levantar la API:

```powershell
# Un pack con un tema propio; queda en packs/prueba-<tema>/
python generar_pack.py "contar ovejas" 3 4 5

# Los 3 packs de demostración (demo-ovejas, demo-gallina, demo-palos)
python generar_pack.py demos
```

## Estado actual y pendientes

Este backend es un **MVP demostrable**. Lo que ya funciona es el pipeline completo (RAG, guion, audio, imágenes y cuadernillo) y la API de packs.

Pendiente de trabajo:

- [ ] Habilitar **CORS** para el dominio del frontend (hoy se asume mismo origen)
- [ ] Reorganizar el código en una estructura por módulos (`routers`, `services`, `schemas`)
- [ ] Esquemas de respuesta con Pydantic y manejo de errores uniforme
- [ ] Persistencia en base de datos (hoy cada pack es una carpeta con un `pack.json`)
- [ ] Cola de tareas con reintentos para la generación
- [ ] Envío real a la radio comunitaria (hoy es un mock)
- [ ] Pruebas automáticas con Gemini simulado
- [ ] `Dockerfile` y despliegue (por ejemplo, Cloud Run)

Limitaciones conocidas:

- Las frases en quechua las lee una voz en español; un hablante nativo debería revisar el texto.
- 8 de los 45 fragmentos del catálogo no tienen desempeño oficial del currículo para esa edad (están marcados con `desempeno_oficial: false` en `catalogo.json`).

## Fuentes de datos y uso de IA

**Datos del currículo.** El proyecto no usa los datasets del catálogo de la hackatón; trabaja con 45 fragmentos (15 temas × 3 edades) preparados a partir de:

> Ministerio de Educación del Perú. *Programa Curricular de Educación Inicial* (RM N.° 281-2016-ED, modificado por RM N.° 159-2017-ED), área de Matemática, Ciclo II.

- Cada fragmento indica el desempeño esperado por edad. Los marcados con `desempeno_oficial: false` en `catalogo.json` **no** tienen desempeño oficial del currículo para esa edad.
- Los ejemplos de contexto rural que acompañan a cada fragmento (por ejemplo, "mazorcas en dos canastas") **no son oficiales** (así lo indica cada fragmento) y no provienen del currículo.
- Cada fragmento es un extracto breve organizado por tema y edad, no el documento completo.
- Licencia y condiciones de uso del documento original: `[completar tras revisar las condiciones de uso del MINEDU]`.

**Uso de IA generativa.** Los planes de clase, guiones, audios e imágenes de cada pack los genera Gemini (Vertex AI). Son material de apoyo para el docente y deben ser revisados por una persona antes de usarse en el aula, en especial las frases en quechua, que la voz sintética lee con pronunciación del español.

**Datos personales.** El sistema no solicita ni guarda datos de los niños. Solo se guarda el tema, las edades y la indicación que escribe el docente.

## Equipo

Proyecto de la organización **Capitops-PE**.

| Rol | Integrante |
|---|---|
| Backend | _completar_ |
| Frontend | _completar_ |

## Licencia

_Completar según lo que defina el equipo._

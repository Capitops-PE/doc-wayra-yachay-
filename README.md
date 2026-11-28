<div align="center">

<img src="assets/img/upc-logo.png" alt="Logo UPC" width="140">

# UNIVERSIDAD PERUANA DE CIENCIAS APLICADAS

**Facultad de Ingeniería**
**Build with Gemini · Ingeniería UPC**

<br><br>

# WAYRA YACHAY
### Radio-Clase IA: material de Matemática inicial para docentes rurales

<br>

| | |
|---|---|
| **Organización** | Capitops-PE |
| **Eje temático** | A · Educación |
| **Mentor / Docente** | `[completar]` |
| **Fecha** | Noviembre 2026 |

</div>

<div style="page-break-after: always;"></div>

## Integrantes

| Código | Apellidos y nombres | Rol | GitHub |
|---|---|---|---|
| u20241b676 | Alvarado Millán, Boris | Documentación | borisalvaradomillanPE |
| `[completar]` | `[completar]` | Frontend | `[completar]` |
| `[completar]` | `[completar]` | Backend | `[completar]` |
| `[completar]` | `[completar]` | Backend | `[completar]` |

## Repositorios

| Repositorio | Contenido | Enlace |
|---|---|---|
| `documentation-wayra-yachay-` | Documentación del proyecto | `[completar]` |
| `frontend-wayra-yachay-` | Aplicación web | `[completar]` |
| `backend-wayra-yachay-` | API REST con Gemini en Vertex AI | `[completar]` |

> **Nota:** los nombres de los repositorios terminan en guion. Al copiar el enlace, verifica que el guion final no se pierda; si se pierde, GitHub muestra un 404.

## Historial de versiones

| Versión | Fecha | Autor | Cambios |
|---|---|---|---|
| 1.0 | 28/11/2026 | Boris Alvarado Millán | Versión inicial de la documentación |

---

## Índice

1. [Resumen ejecutivo](#1-resumen-ejecutivo)
2. [Problema y contexto](#2-problema-y-contexto)
3. [Objetivos y alcance](#3-objetivos-y-alcance)
4. [Usuarios objetivo](#4-usuarios-objetivo)
5. [Solución propuesta](#5-solución-propuesta)
6. [Requisitos](#6-requisitos)
7. [Arquitectura](#7-arquitectura)
8. [Uso de Gemini](#8-uso-de-gemini)
9. [Pipeline RAG sobre el currículo](#9-pipeline-rag-sobre-el-currículo)
10. [Generación del pack](#10-generación-del-pack)
11. [Modelo de datos](#11-modelo-de-datos)
12. [API REST](#12-api-rest)
13. [Frontend](#13-frontend)
14. [Fuentes de datos y licencias](#14-fuentes-de-datos-y-licencias)
15. [Instalación y ejecución](#15-instalación-y-ejecución)
16. [Pruebas y validación](#16-pruebas-y-validación)
17. [Seguridad y privacidad](#17-seguridad-y-privacidad)
18. [Consideraciones éticas](#18-consideraciones-éticas)
19. [Riesgos](#19-riesgos)
20. [Limitaciones y trabajo futuro](#20-limitaciones-y-trabajo-futuro)
21. [Organización del equipo](#21-organización-del-equipo)
22. [Glosario](#22-glosario)
23. [Referencias](#23-referencias)
24. [Anexos](#24-anexos)

---

## 1. Resumen ejecutivo

**Wayra Yachay** (*"aire que enseña"*, en quechua) es una aplicación que ayuda a docentes de educación inicial en zonas rurales a preparar clases de Matemática. El docente indica un **tema** y las **edades** de sus niños (3, 4 y 5 años) y el sistema genera un **pack de clase** con:

- un **guion** pedagógico con pausas y, opcionalmente, frases en quechua;
- un **audio narrado** apto para transmitirse por radio;
- **imágenes** de apoyo;
- un **cuadernillo en PDF** imprimible.

El contenido se ancla al *Programa Curricular de Educación Inicial* del MINEDU mediante RAG, y se produce con modelos Gemini sobre Vertex AI.

El proyecto se desarrolla para el hackathon **Build with Gemini · Ingeniería UPC**, en el **eje A · Educación**.

## 2. Problema y contexto

- En zonas rurales es frecuente el trabajo en **aulas multigrado**, donde un solo docente atiende niños de distintas edades a la vez.
- La preparación de material para varias edades consume mucho tiempo y suele hacerse con pocos recursos.
- El acceso a internet y a materiales impresos es limitado, mientras que la **radio** sigue siendo un canal de alcance en estas zonas.
- La lengua originaria (quechua) forma parte del contexto de muchos estudiantes y no siempre se refleja en los materiales.

> `[Completar con cifras y citas verificadas del MINEDU / INEI. No incluir datos sin fuente.]`

## 3. Objetivos y alcance

### 3.1 Objetivo general

Reducir el tiempo que un docente rural de educación inicial dedica a preparar clases de Matemática, entregándole material alineado al currículo oficial y listo para usar.

### 3.2 Objetivos específicos

1. Generar un pack de clase (guion, audio, imágenes y cuadernillo) a partir de un tema y las edades.
2. Anclar el contenido al currículo oficial mediante recuperación de fragmentos (RAG).
3. Producir audio con pausas reales, adecuado para radio.
4. Ofrecer una aplicación web instalable (PWA) de uso sencillo.

### 3.3 Alcance del MVP

| Dentro del alcance | Fuera del alcance (por ahora) |
|---|---|
| Matemática, Ciclo II (3 a 5 años) | Otras áreas curriculares |
| Generación de guion, audio, imágenes y PDF | Transmisión real a una emisora |
| Opción de frases en quechua | Revisión lingüística automática |
| Consulta de estado de generación | Cuentas de usuario y autenticación |
| PWA | Modo offline completo |

## 4. Usuarios objetivo

| Usuario | Necesidad | Cómo lo atiende la solución |
|---|---|---|
| Docente de inicial rural | Preparar rápido clases para varias edades | Pack listo en aproximadamente 1 a 2 minutos |
| Programa de radio educativa | Contenido en audio con pausas para que los niños respondan | Audio con silencios reales |
| Familias | Reforzar lo aprendido en casa | Cuadernillo imprimible |

### 4.1 Historias de usuario

| ID | Historia | Criterio de aceptación |
|---|---|---|
| HU-01 | Como docente, quiero ver los temas disponibles para elegir uno. | Se listan los temas del catálogo. |
| HU-02 | Como docente, quiero indicar tema y edades para generar un pack. | Se crea un pack con estado "generando". |
| HU-03 | Como docente, quiero saber si mi pack ya está listo. | El estado cambia a "listo" o "error". |
| HU-04 | Como docente, quiero descargar el audio, el guion y el cuadernillo. | Los archivos se descargan correctamente. |
| HU-05 | Como docente, quiero incluir frases en quechua. | El guion las incluye cuando la opción está activa. |
| HU-06 | Como docente, quiero dar una indicación adicional (por ejemplo, el contexto de mi aula). | La indicación influye en el guion generado. |

## 5. Solución propuesta

```text
Docente ──► elige tema y edades ──► Backend
                                       │
        1. Recupera fragmentos del currículo (RAG)
        2. Gemini redacta el guion con pausas
        3. TTS genera el audio (pausas = silencio real)
        4. Se generan imágenes
        5. Se arma el cuadernillo PDF
                                       │
Docente ◄── descarga el pack ◄─────────┘
```

**Flujo de uso**

1. El docente abre la aplicación y elige un tema y las edades.
2. Envía la solicitud; el sistema responde de inmediato con un identificador y el estado "generando".
3. La aplicación consulta el estado cada 2 a 3 segundos.
4. Cuando el estado es "listo", el docente reproduce o descarga el audio, el guion, las imágenes y el cuadernillo.

## 6. Requisitos

### 6.1 Requisitos funcionales

| ID | Requisito |
|---|---|
| RF-01 | Listar los temas disponibles. |
| RF-02 | Crear un pack indicando tema, edades, indicación adicional y opción de quechua. |
| RF-03 | Consultar el estado y los datos de un pack. |
| RF-04 | Listar los packs generados. |
| RF-05 | Descargar el audio, el guion y el cuadernillo de un pack. |
| RF-06 | Obtener cada imagen del pack. |
| RF-07 | Enviar el audio a radio (simulado en el MVP). |

### 6.2 Requisitos no funcionales

| ID | Requisito |
|---|---|
| RNF-01 | La generación no debe bloquear la solicitud: se procesa en segundo plano. |
| RNF-02 | La generación completa debería tomar alrededor de 1 a 2 minutos. |
| RNF-03 | La aplicación debe poder instalarse como PWA. |
| RNF-04 | No se almacenan datos personales de los niños. |
| RNF-05 | El contenido generado debe poder revisarse antes de usarse. |

## 7. Arquitectura

```mermaid
flowchart LR
    D[Docente] --> F[Frontend]
    F -->|REST / JSON| B[Backend FastAPI]
    B --> R[Módulo RAG]
    R --> I[(indice.json)]
    B --> G[Gemini en Vertex AI]
    G --> G1[Guion]
    G --> G2[Audio TTS]
    G --> G3[Imágenes]
    B --> PDF[Cuadernillo PDF]
    B --> P[(packs / id / pack.json)]
```

### 7.1 Tecnologías

| Capa | Tecnología |
|---|---|
| Frontend | `[completar: tecnología definida por el equipo de frontend]` |
| Backend | Python, FastAPI, Uvicorn, Pydantic |
| IA | Gemini mediante `google-genai` en Vertex AI |
| Recuperación | Embeddings + similitud coseno sobre `indice.json` |
| Audio | WAV; MP3 si `ffmpeg` está disponible |
| PDF | ReportLab |
| Almacenamiento | Archivos en disco: `packs/<id>/pack.json` |

### 7.2 Módulos del backend

| Módulo | Responsabilidad |
|---|---|
| `app.py` | Endpoints REST |
| `pipeline.py` | Orquestación de la generación del pack |
| `rag.py` | Recuperación de fragmentos del currículo |
| `guion.py` | Construcción del guion |
| `produccion.py` | Audio, imágenes y cuadernillo |
| `indexar.py` | Construcción del índice de embeddings |
| `generar_pack.py` | Generación de un pack desde la terminal |
| `config.py` | Configuración y variables de entorno |
| `catalogo.json` | Catálogo de temas |
| `fragmentos/` | Fragmentos de texto del currículo |

## 8. Uso de Gemini

| Tarea | Modelo | Nota |
|---|---|---|
| Guion y orquestación (function calling) | `gemini-3.8-flash` | Región `global` |
| Embeddings para RAG | `gemini-embedding-001` | Región `us-central1` |
| Voz (TTS) | `gemini-3.8-flash-tts` | Voz Kore |
| Ilustraciones | `gemini-3.1-flash-image` | |

- **Proyecto de Google Cloud:** `ge-upc-hack-02`.
- **Function calling:** el modelo decide invocar `generar_audio`, `generar_imagenes` y `generar_cuadernillo`.
- **Pausas:** el guion marca pausas con `[PAUSA Ns]`; el sistema las convierte en silencio real dentro del audio, para que los niños tengan tiempo de responder.

## 9. Pipeline RAG sobre el currículo

1. **Fragmentación:** el currículo de Matemática del Ciclo II se divide en fragmentos breves (`fragmentos/`), uno por tema y edad.
2. **Metadatos:** cada fragmento registra su tema, la edad y si corresponde a un **desempeño oficial** (`desempeno_oficial`).
3. **Indexación:** `indexar.py` calcula los embeddings con `gemini-embedding-001` y los guarda en `indice.json`.
4. **Recuperación:** ante una solicitud, `rag.py` calcula el embedding de la consulta y devuelve los fragmentos más similares por similitud coseno.
5. **Generación:** los fragmentos recuperados se incluyen en el prompt para que el guion se base en el currículo.

> **Transparencia:** algunos fragmentos no corresponden a desempeños oficiales del currículo (los ejemplos de contexto rural no son oficiales). Esto queda indicado en cada fragmento.

## 10. Generación del pack

### 10.1 Estados

| Estado | Significado |
|---|---|
| `generando` | El pack se está procesando |
| `listo` | Todos los archivos están disponibles |
| `error` | La generación falló |

```mermaid
stateDiagram-v2
    [*] --> generando: POST /api/packs
    generando --> listo: archivos generados
    generando --> error: falla en la generación
    listo --> [*]
    error --> [*]
```

### 10.2 Contenido de un pack

| Archivo | Descripción |
|---|---|
| Guion | Texto con pausas y, opcionalmente, quechua |
| Audio | Narración con silencios reales (WAV / MP3) |
| Imágenes | Ilustraciones de apoyo |
| Cuadernillo | PDF imprimible |
| `pack.json` | Metadatos y estado |

## 11. Modelo de datos

**Solicitud de creación (`POST /api/packs`)**

| Campo | Tipo | Regla | Valor por defecto |
|---|---|---|---|
| `tema` | texto | mínimo 3 caracteres | — |
| `edades` | lista de enteros | valores 3, 4 y 5 | — |
| `indicacion` | texto | opcional | `"ninguna"` |
| `quechua` | booleano | opcional | `true` |

**Respuesta inmediata**

```json
{ "id": "ejemplo-id", "estado": "generando" }
```

Cada pack se guarda en `packs/<id>/pack.json`.

## 12. API REST

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/temas` | Lista de temas |
| POST | `/api/packs` | Crea un pack |
| GET | `/api/packs` | Lista de packs |
| GET | `/api/packs/{id}` | Estado y datos del pack |
| GET | `/api/packs/{id}/audio` | Audio |
| GET | `/api/packs/{id}/cuadernillo` | Cuadernillo PDF |
| GET | `/api/packs/{id}/guion` | Guion |
| GET | `/api/packs/{id}/imagenes/{n}` | Imagen número n |
| POST | `/api/packs/{id}/radio` | Envío a radio (simulado) |

**Códigos de respuesta:** `200` correcto · `400` solicitud inválida · `404` recurso no encontrado · `422` error de validación.

**Ejemplo de creación**

```bash
curl -X POST http://localhost:8000/api/packs \
  -H "Content-Type: application/json" \
  -d '{"tema": "Contamos hasta 5", "edades": [3, 4, 5]}'
```

La documentación detallada de cada endpoint está en [Backend.md](Backend.md) `[ajustar enlace]`.

## 13. Frontend

> `[Sección a completar con el equipo de frontend.]`

| Aspecto | Detalle |
|---|---|
| Tecnología | `[completar]` |
| URL desplegada | `[completar]` |
| Conexión con el backend | `[completar: URL base de la API]` |

**Pantallas**

| Pantalla | Función |
|---|---|
| `[completar]` | `[completar]` |
| `[completar]` | `[completar]` |

**Interacción con la API:** el frontend crea el pack con `POST /api/packs` y consulta `GET /api/packs/{id}` cada 2 a 3 segundos hasta que el estado sea `listo` o `error`.

## 14. Fuentes de datos y licencias

| Fuente | Uso en el proyecto | Licencia |
|---|---|---|
| Ministerio de Educación del Perú. *Programa Curricular de Educación Inicial* (RM N.° 281-2016-ED, modificada por RM N.° 159-2017-ED), área de Matemática, Ciclo II | Fragmentos breves para RAG | `[completar tras revisar las condiciones de uso del MINEDU]` |

- Los fragmentos son extractos breves del documento oficial, con su fuente indicada.
- Los ejemplos de contexto rural **no provienen del currículo**.
- No se utilizan datos personales.

## 15. Instalación y ejecución

### 15.1 Backend

**Requisitos:** Python 3.10 o superior, credenciales de Google Cloud con acceso a Vertex AI y (opcional) `ffmpeg`.

```powershell
git clone https://github.com/Capitops-PE/backend-wayra-yachay-.git
cd backend-wayra-yachay-
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python indexar.py
uvicorn app:app --reload
```

La API queda disponible en `http://localhost:8000` y su documentación interactiva en `http://localhost:8000/docs`.

### 15.2 Frontend

```powershell
git clone https://github.com/Capitops-PE/frontend-wayra-yachay-.git
cd frontend-wayra-yachay-
# [completar: comandos según la tecnología del frontend]
```

## 16. Pruebas y validación

| Prueba | Cómo se realiza | Resultado esperado |
|---|---|---|
| Listar temas | `GET /api/temas` | `200` con la lista |
| Crear pack válido | `POST /api/packs` con tema y edades | `200` con `id` y `estado: generando` |
| Tema muy corto | `POST /api/packs` con tema de menos de 3 caracteres | `422` |
| Pack inexistente | `GET /api/packs/{id}` con un id que no existe | `404` |
| Pack terminado | Consultar hasta `listo` y descargar archivos | `200` con el archivo |

> `[Agregar capturas o resultados reales de las pruebas ejecutadas.]`

## 17. Seguridad y privacidad

- No se almacenan datos personales de los niños.
- Las credenciales de Google Cloud se configuran por variables de entorno y **no se suben al repositorio**.
- Los packs se guardan localmente en el servidor.
- Pendiente para producción: configuración de CORS, autenticación y límites de uso de la API.

## 18. Consideraciones éticas

- El contenido generado por IA **debe ser revisado por un docente** antes de usarse, en especial las frases en quechua.
- Se distingue lo que proviene del currículo oficial de lo que fue agregado por el equipo.
- Se citan las fuentes de datos y sus licencias.
- La herramienta apoya al docente; no lo reemplaza.

## 19. Riesgos

| Riesgo | Impacto | Mitigación |
|---|---|---|
| Errores en el quechua generado | Alto | Revisión por un hablante o docente antes de usarlo |
| Contenido que no se ajuste al currículo | Medio | RAG sobre fragmentos oficiales y marca de `desempeno_oficial` |
| Demora o falla en la generación | Medio | Estado `error` y reintento por el usuario |
| Dependencia de servicios de Google Cloud | Medio | Configuración por variables de entorno |
| Poca conectividad en el aula | Medio | PWA; modo offline como trabajo futuro |

## 20. Limitaciones y trabajo futuro

**Limitaciones actuales**

- Cobertura limitada a Matemática del Ciclo II.
- Algunos fragmentos no corresponden a desempeños oficiales.
- El envío a radio es simulado.
- Sin autenticación ni despliegue público.

**Trabajo futuro**

- Integración real con emisoras.
- Modo offline.
- Validación con docentes rurales.
- Más áreas curriculares y más variantes de quechua.
- Despliegue en la nube.

## 21. Organización del equipo

| Área | Responsable | Entregables |
|---|---|---|
| Documentación | Boris Alvarado Millán | Esta documentación y su repositorio |
| Frontend | `[completar]` | Aplicación web |
| Backend | `[completar]` | API, RAG y generación del pack |

## 22. Glosario

| Término | Significado |
|---|---|
| RAG | Generación aumentada por recuperación: el modelo usa fragmentos recuperados como contexto |
| Embedding | Vector numérico que representa el significado de un texto |
| TTS | Conversión de texto a voz |
| Function calling | Capacidad del modelo de invocar funciones definidas por el sistema |
| PWA | Aplicación web instalable que funciona como una app |
| Multigrado | Aula donde un docente atiende a niños de distintas edades |
| Pack | Conjunto de guion, audio, imágenes y cuadernillo generado para una clase |

## 23. Referencias

- Ministerio de Educación del Perú. *Programa Curricular de Educación Inicial*. RM N.° 281-2016-ED, modificada por RM N.° 159-2017-ED.
- Google Cloud. *Documentación de Vertex AI y Gemini*. `[agregar URL]`
- FastAPI. *Documentación oficial*. `[agregar URL]`
- Catálogo de datasets del hackathon Build with Gemini · Ingeniería UPC.

## 24. Anexos

### Anexo A. Capturas del frontend

<img src="assets/img/captura-inicio.png" alt="Pantalla de inicio" width="600">

*Figura 1. Pantalla de inicio.* `[subir captura]`

<img src="assets/img/captura-pack.png" alt="Pack generado" width="600">

*Figura 2. Pack generado.* `[subir captura]`

### Anexo B. Capturas de la API (Swagger)

<img src="assets/img/captura-swagger.png" alt="Documentación interactiva de la API" width="600">

*Figura 3. Documentación interactiva de la API.* `[subir captura]`

### Anexo C. Evidencias de reuniones y trabajo en equipo

<img src="assets/img/evidencia-reunion.png" alt="Evidencia de reunión" width="600">

*Figura 4. Reunión de equipo.* `[subir captura]`

### Anexo D. Documentación del backend

Ver [Backend.md](Backend.md).

# Plan MVP: SmartPhotoOrganizer

## Objetivo y alcance

El MVP recibe una carpeta de imágenes (con y sin metadatos) y propone una estructura de carpetas por año, viaje y evento, que el usuario revisa antes de que se copie nada.

### Entra en el MVP

- Solo imágenes (JPG, PNG, HEIC). Los vídeos quedan fuera.
- Lectura de EXIF, fecha y GPS, con la fecha del nombre del archivo como respaldo para las imágenes de WhatsApp.
- Recuperación de metadatos desde el original: si una copia de WhatsApp coincide visualmente con una foto que sí tiene EXIF, hereda su fecha y su lugar.
- Agrupación por tiempo y lugar, etiquetado con CLIP y reglas en lenguaje natural aplicadas por agentes, con criterios generales fijos y criterios de usuario configurables en un perfil.
- Interfaz en Gradio cuidada (tema propio, árbol, miniaturas, mapa y confianza por colores) con plan de movimientos y confirmación antes de copiar. Nunca se mueve ni se borra nada.
- Observabilidad con Langfuse: traza de cada decisión de los agentes, con tokens y coste.

### Queda fuera, para después

- Vídeos (ffprobe, fotogramas, Whisper).
- Eliminación de duplicados y elección de la foto de mayor calidad.

## Entrada y salida

Entra una carpeta de imágenes desordenada; sale un árbol de carpetas ordenado, que el usuario aprueba antes de generarse.

### Entrada

- Una carpeta con imágenes (JPG, PNG, HEIC), con y sin metadatos, incluidas las de WhatsApp.
- Un perfil de usuario con sus criterios (dónde está la casa, noches y tardes, Navidad, cumpleaños, plantilla de carpetas), o uno de los perfiles de ejemplo.

### Salida

- Un plan de movimientos revisable: por cada grupo de fotos, la carpeta destino, la regla aplicada, la confianza y la justificación.
- Tras aprobarlo, un árbol de carpetas con copias de las imágenes (los originales no se tocan) y un registro de lo copiado.
- La traza de la ejecución en Langfuse (decisiones, tokens y coste), para poder revisarla después.

```text
Entrada:  Fotos_movil/   (1.200 imágenes mezcladas)

Salida:   2026/
          ├── Escocia/
          ├── Zaragoza - Puente de diciembre/
          ├── Navidad/
          ├── Cumpleaños/<Nombre>/
          ├── Noches/Cena en Madrid/
          └── Pendientes/
          Otros/Capturas/
```

## Arquitectura

El código hace lo mecánico y barato (leer, calcular, copiar); el LLM decide dónde va cada grupo de fotos aplicando reglas en lenguaje natural.

1. **Escaneo (código):** recorre la carpeta y extrae EXIF, orientación, resolución y fecha del nombre del archivo.
2. **Geocodificación (código):** convierte el GPS en lugar con OpenStreetMap/Nominatim.
3. **Embeddings y etiquetas (CLIP, local):** vector por imagen y etiquetas de contenido, sin gastar tokens.
4. **Recuperación de metadatos (código):** empareja cada imagen sin EXIF con su original por similitud de embeddings y hereda fecha y lugar.
5. **Agrupación (código):** DBSCAN por tiempo y lugar; las imágenes sin lugar se asignan por fecha y similitud visual.
6. **Agentes con reglas (LLM):** un orquestador recibe un resumen por grupo (fechas, lugares, etiquetas, una foto representativa) y devuelve un JSON con carpeta destino, regla aplicada, confianza y justificación. Cada criterio es una skill que el orquestador carga cuando la necesita: viajes, noches, tardes, Navidad y cumpleaños, ampliable con otras.
7. **Plan y confirmación (Gradio):** vista previa del árbol de carpetas; los casos de baja confianza van a `Pendientes`.
8. **Ejecución (código):** copia los archivos al árbol aprobado y guarda un registro.

**Confianza de la fecha (de mayor a menor):** `DateTimeOriginal` o `DateTime` del EXIF; nombre `IMG_AAAAMMDD_HHMMSS` de la cámara; fecha heredada del original; nombre `WhatsApp Image AAAA-MM-DD`; fecha de modificación del archivo. La fecha del nombre de WhatsApp se toma como una buena aproximación de la real (German pide las fotos a la gente poco después de hacerlas), por lo que cuenta con confianza media-alta y solo se descarta si contradice a las fotos vecinas con EXIF. El agente recibe esa confianza junto con cada fecha.

**Anclas y ventana de fechas (ejemplo Zaragoza):** una foto con algo reconocible actúa como ancla. Si el LLM identifica la Basílica del Pilar en una foto, la etiqueta «Zaragoza» se propaga a las imágenes sin lugar cuya fecha cae dentro de la misma ventana de días (el ancla es la base de la carpeta; la fecha decide qué fotos entran). La ventana no es fija: se amplía a los días contiguos si hay fotos sin lugar pegadas a ese grupo, con un límite razonable (por ejemplo, 1 día de margen).

**Calendario y puentes:** el código calcula, para cada fecha, si es fin de semana o festivo con la librería `holidays` de Python (festivos nacionales y de la comunidad, sin LLM ni tokens) y marca los puentes. El resumen de cada grupo incluye esa información, de modo que si el lunes es festivo, el agente puede unir sábado, domingo y lunes en una sola carpeta (`Zaragoza - Puente de diciembre`). Toda foto dentro de la ventana del ancla va a esa carpeta. El criterio de unión va en las reglas: «fines de semana y puentes consecutivos con el mismo lugar o ancla forman un solo viaje».

**Criterio:** si hay un ancla reconocible (como la Basílica del Pilar), esa identificación es la base de todo lo demás: el lugar de la carpeta sale del ancla y las fotos de su ventana de fechas entran, aunque no encajen visualmente (por ejemplo, un interior doméstico en medio de un puente). Sin ancla, o ante cualquier duda, la fecha manda sobre el contenido visual. `Pendientes` queda solo para fotos sin fecha fiable ni vecinas.

**Criterios de usuario por tipo de ocasión:** cada uno es una skill con sus propias reglas. Orden de prioridad: ancla o viaje, luego fecha señalada (cumpleaños, Navidad), luego franja horaria (noches, tardes) y, por último, el resto. Dentro de un viaje no se crean carpetas de noches ni de tardes.

- **Noches y tardes:** se deciden por la hora de la foto (EXIF o, en WhatsApp, la hora del nombre). Las fotos de tarde-noche sin lugar singular van a `Noches/<Evento> en <Ciudad>`, y las de tarde a `Tardes/<Evento> en <Ciudad>`.
- **Navidad:** del 24 de diciembre al 6 de enero (Nochebuena, Navidad, Nochevieja, Reyes) a `<año>/Navidad`, usando el año en que empieza.
- **Cumpleaños:** el código lee `profiles/<usuario>/cumpleanos.yaml` (nombre, día y mes, relación) y marca los grupos cercanos a cada fecha. Un grupo dentro de ±1 día, o del fin de semana más cercano si CLIP detecta tarta o velas, va a `<año>/Cumpleaños/<Nombre>`. Es un archivo local, fuera del repositorio, porque contiene datos personales de terceros (módulo 13).

**Coste de tokens:** solo se envía al LLM una o dos fotos por grupo, reducidas a ~512 px. Para 1.000 fotos en unos 40 grupos son del orden de 120.000 a 150.000 tokens, frente a ~1,5 millones si se enviaran todas.

## Harness de agentes: LangGraph

Se usa LangGraph (módulos 10-11) como harness: un grafo de estados donde el código decide qué paso toca y el LLM decide solo dentro de su nodo. Eso hace las decisiones más estables y baratas, y permite pausar hasta que el usuario apruebe el plan.

1. **Cargar contexto (código):** resumen del grupo, perfil y calendario.
2. **Enrutar (código):** según banderas calculadas (hay GPS, es festivo, es hora de noche, hay un cumpleaños cerca) elige qué skills cargar. El LLM no las elige, para gastar menos tokens y repetir el mismo resultado.
3. **Decidir (LLM):** recibe las reglas del núcleo y las skills relevantes, y devuelve un JSON con carpeta destino, regla aplicada, confianza y justificación.
4. **Validar (código):** comprueba el esquema, el umbral de confianza y las reglas de seguridad (hook). Si la confianza es baja, el grupo pasa al revisor y, si sigue baja, va a `Pendientes`.
5. **Plan y pausa:** el plan se muestra en Gradio y el grafo espera la aprobación antes de ejecutar.

**Alcance en el MVP:** tres agentes: visión de anclas (reconoce monumentos en las miniaturas y devuelve el lugar), decisor (elige la carpeta) y revisor (segunda opinión sobre los grupos de baja confianza y posibles fusiones de grupos del mismo evento). El resto son herramientas de código. Los subagentes especializados (viajes, eventos) se añaden más adelante, solo si hacen falta.

**Alternativas descartadas:** CrewAI da más autonomía y menos control; Google ADK encaja mejor con modelos de Google; Python simple con function calling vale como plan B si LangGraph complica el arranque.

## Observabilidad con Langfuse

Cada decisión de los agentes queda trazada para saber qué se decidió, por qué y cuánto costó (módulo 12). En un primer sistema con IA es la forma de depurar y de comparar ejecuciones sin adivinar.

**Qué se traza.** Por cada grupo de fotos, la traza completa por los nodos del grafo (contexto, enrutado, visión de anclas, decisor, revisor y validador), con el prompt recibido, las skills cargadas, la respuesta en JSON, la confianza, los tokens, el coste y la latencia.

**Cómo.** Langfuse se engancha a LangGraph con su integración y `src/tracing.py` centraliza la configuración. Cada ejecución lleva etiquetas (perfil, versión de las reglas y del modelo) para poder comparar.

### Para qué sirve en el proyecto

- Depurar una decisión rara viendo exactamente qué recibió el LLM.
- Medir el coste real por cada 1.000 fotos y contrastarlo con la estimación de 120.000 a 150.000 tokens.
- Comprobar la estabilidad: ejecutar dos veces, o cambiar una regla o un prompt, y ver si cambian las carpetas.
- Ver qué grupos van a `Pendientes` y por qué el revisor no los resolvió.
- Tener evidencias para la memoria del proyecto.

**Privacidad.** Las trazas no guardan imágenes ni rutas completas, solo identificadores de grupo y resúmenes. Es preferible ejecutar Langfuse en local para que nada salga del equipo.

**Alcance en el MVP:** trazas completas de cada ejecución desde la fase 5, consultables en el panel de Langfuse.

## Criterios generales y de usuario

La herramienta separa lo que sirve a cualquiera (núcleo) de lo que solo tiene sentido para una persona (perfil), de modo que otro usuario la adapta cambiando su perfil, sin tocar código ni reglas generales.

| Capa | Qué contiene | Dónde vive | Quién la cambia |
| --- | --- | --- | --- |
| Núcleo (general) | Criterios válidos para cualquier fototeca | `rules/core/` y `src/` | Quien desarrolla la herramienta |
| Perfil (usuario) | Criterios personales y parámetros | `profiles/<usuario>/` | El usuario, desde la interfaz o editando archivos |

### Criterios generales

- **Ubicación GPS y nombrado por nivel geográfico:** la carpeta de un viaje toma el nivel más bajo que contiene todos los puntos. Si todas las fotos están en Edimburgo, la carpeta es `Edimburgo`; si hay Edimburgo, Fort William y Portree, es `Escocia`. En el Reino Unido se usa la región (Escocia, Gales, Inglaterra) y no el país. Se ignoran escalas y lugares con muy pocas fotos.
- **Anclas por monumento:** un monumento reconocido por el LLM fija el lugar y se propaga a las fotos de su ventana de fechas.
- **Calendario:** fines de semana y festivos del país y la región configurados, para unir puentes en un solo viaje.
- **Proximidad de fechas:** la fecha manda sobre el contenido visual, salvo que haya un ancla.
- **Recuperación de metadatos desde el original:** una copia sin EXIF hereda fecha y lugar de su foto original.
- **Tipo de contenido:** capturas de pantalla y documentos (billetes, reservas, entradas) se reconocen por formato, resolución, ausencia de EXIF y etiquetas de CLIP. No cuentan para decidir el nombre, el lugar ni las fechas de un viaje, pero si su fecha cae dentro de uno se quedan en esa carpeta; fuera de cualquier viaje van a la carpeta de capturas del perfil.
- **Seguridad:** solo se copia, el plan se revisa antes de ejecutar y la baja confianza va a `Pendientes`.

### Criterios de usuario (perfil)

- Dónde está la casa y cuándo una salida cuenta como viaje (distancia mínima y días).
- Franjas de noche y tarde, y los nombres de sus carpetas.
- Navidad: qué fechas abarca.
- Cumpleaños de personas cercanas.
- Qué hacer con imágenes de WhatsApp sin ubicación: asignarlas por fecha a la carpeta vecina o enviarlas a `Pendientes`, y con qué margen de días.
- Plantilla del árbol de carpetas (año/viaje, año/mes…), idioma de los nombres y destino de las capturas.

El orquestador recibe las reglas del núcleo y las del perfil. Las reglas de seguridad del núcleo no se pueden sobrescribir desde el perfil. Se incluyen perfiles de ejemplo (viajero, familia) en `rules/templates/` para que una persona nueva empiece sin configurar nada.

## Fases

Siete fases, cada una con un resultado que se puede probar por separado. Las fases 1 a 4 son código; los agentes entran en la 5.

| Fase | Entregable | Prueba de que funciona | Módulos del curso |
| --- | --- | --- | --- |
| 0. Preparación | Repositorio, entorno Python, 30-50 fotos de prueba reales (originales por USB, no por mensajería) | El script lista las fotos y sus formatos | Python; Exponential Programming (Copilot, Cursor) |
| 1. Metadatos | `scan.py`: EXIF, fecha y GPS a una tabla (CSV) | Tabla correcta para las fotos de prueba; fecha por nombre cuando no hay EXIF | Módulos 2-3 (pandas), Data Quality |
| 2. Lugar y agrupación | Geocodificación inversa y grupos por tiempo y lugar | Un grupo «viaje» y otro «día en casa» salen bien en la muestra | Módulo 4 (clustering), APIs |
| 3. Embeddings y CLIP | Etiquetas por imagen y vectores guardados | Etiquetas coherentes (playa, interior, monumento) | Módulos 6 y 9 (embeddings, CLIP) |
| 4. Recuperación desde original | Emparejar copias de WhatsApp con su original y heredar fecha y lugar | La foto del perro de WhatsApp recibe el 25 nov y el GPS | Módulos 6 y 9 (embeddings de imágenes) |
| 5. Agentes y reglas | Tres agentes (visión de anclas, decisor, revisor) con reglas generales y perfil de usuario (YAML y skills de noches, tardes, Navidad, cumpleaños) que devuelven el JSON de carpeta destino, con trazas en Langfuse | Mismas decisiones en tres ejecuciones; cambiar el perfil cambia el resultado sin tocar código; en Langfuse se ve qué decidió cada agente y cuánto costó; baja confianza va a `Pendientes` | Módulos 7, 10, 11 y 12 (prompting, agentes, LangGraph, Langfuse) |
| 6. Interfaz y ejecución | Interfaz Gradio con tema propio: elegir carpeta y perfil, árbol, miniaturas, mapa y confianza por colores; copia tras confirmar | El árbol final coincide con el plan aprobado; nada se borra; una persona ajena completa el flujo sin explicación | Módulo 7 (Gradio) |

Si sobra tiempo: revisión de privacidad (módulo 13).

### Fase opcional tras la 3: reconocer personas y mascotas

Esta fase corresponde al módulo 5. Se entrena una vez, aparte, y la aplicación solo usa el resultado.

1. Preparar unas 30-50 fotos por etiqueta (`Rex`, `Mama`) más una clase `otros`, con variedad de ángulos y luz.
2. Calcular los embeddings con CLIP.
3. Entrenar una red densa pequeña o una regresión logística sobre esos vectores (TensorFlow o PyTorch), separando datos de entrenamiento y validación, y medir la precisión.
4. Guardar el modelo en `profiles/<usuario>/model/` y añadir un umbral: si no está seguro, devuelve «desconocido».
5. En el paso de etiquetado, el modelo añade etiquetas a cada foto y el orquestador las recibe en el resumen del grupo.

**Cautelas:** empezar por la mascota, porque reconocer personas es dato biométrico sensible; usarlo solo en local y con consentimiento. CLIP no distingue bien identidades parecidas, así que la precisión se mide antes de usarlo en las reglas. Más adelante, una pestaña «Enseña a la app» en la interfaz podría etiquetar ejemplos y reentrenar.

## Forma de trabajo: PBIs, harness de desarrollo y LiteLLM

El proyecto lo desarrollan dos personas con ayuda de IA. Esta sección describe cómo se organiza ese trabajo. Es independiente de la aplicación: LangGraph y Langfuse siguen siendo el harness y la observabilidad **de la herramienta de fotos**; lo que sigue es el harness y la medición **del desarrollo**.

| Pieza | Para qué sirve | Dónde vive |
| --- | --- | --- |
| Skill `crear-pbi` | Redactar PBIs homogéneos y publicarlos como GitHub Issues | `.github/skills/crear-pbi/SKILL.md` |
| Harness de desarrollo | Que la IA implemente, pruebe y proponga un PR de los PBIs que se le asignen | `.github/workflows/pbi-ai.yml` (GitHub Actions) |
| Servidor LiteLLM | Pasarela única al modelo para medir gasto, tokens y tiempos | Servidor compartido, `infra/litellm/` |

**Decisiones tomadas:**

- El backlog son **GitHub Issues** del repositorio.
- El harness se dispara **al crear o asignar un issue a la IA**: un workflow de GitHub ejecuta todo el proceso sin intervención y termina en un PR en borrador.
- LiteLLM se instala en un **servidor compartido** para los dos.
- Proveedor de modelos: **probablemente OpenAI** (pendiente de confirmar).

### Skill para crear PBIs

Una skill de Copilot (`.github/skills/crear-pbi/SKILL.md`) que convierte una idea en un PBI listo para el backlog. Se invoca, por ejemplo, con «Usa la skill `crear-pbi` para redactar un PBI de la fase 1: leer la fecha del nombre de las imágenes de WhatsApp».

1. Pregunta lo que falte: fase, objetivo y si lo hará una persona o la IA.
2. Redacta el PBI con la plantilla y lo muestra para revisarlo.
3. Solo tras la aprobación, crea el issue con `gh issue create`, con sus etiquetas y, si procede, asignado a la IA.

**Plantilla de PBI:**

```markdown
## Historia
Como <usuario>, quiero <capacidad> para <beneficio>.

## Contexto
Fase del plan, módulos afectados (`src/scan.py`…) y enlaces útiles.

## Criterios de aceptación
- [ ] Dado <situación>, cuando <acción>, entonces <resultado>.
- [ ] ...

## Tests esperados
- Caso normal, caso límite y caso de error.

## Fuera de alcance
Lo que no debe tocarse.

## Definición de hecho
- [ ] Tests nuevos y existentes en verde
- [ ] Lint sin errores
- [ ] README o docs actualizados si cambia el uso
- [ ] PR revisado por la otra persona
```

**Etiquetas:** `fase-0` … `fase-6` (fase del plan), `ia` / `humano` (quién lo hace), `tamaño-S|M|L` y `bloqueado`.

**Reglas para que un PBI sea apto para la IA:** pequeño (tamaño S), con criterios verificables por tests, limitado a `src/` y `tests/`, sin dependencias nuevas, sin credenciales y sin fotos personales (solo `data/sample/`). Lo demás se marca como `humano`.

### Harness de desarrollo con GitHub Actions

Cuando un issue se asigna a la cuenta de GitHub reservada para la IA (al crearlo o después), salta el workflow `pbi-ai.yml` y recorre estos pasos:

| Paso | Qué hace | Si falla |
| --- | --- | --- |
| 1. Comprobar | Que el issue lo creó o asignó uno de los dos, tiene la plantilla completa y la etiqueta `ia` | Comenta en el issue qué falta y se detiene |
| 2. Planificar | El agente lee el issue y el código y escribe un plan breve como comentario | Se detiene |
| 3. Tests primero | Escribe los tests a partir de los criterios de aceptación y comprueba que fallan | Se detiene |
| 4. Implementar | Escribe el código mínimo para que pasen | Reintenta hasta 3 veces con el error |
| 5. Validar | Ejecuta todos los tests, el lint (`ruff`) y comprueba que solo se tocaron archivos permitidos | Reintenta o se detiene con el informe |
| 6. Revisar | Una segunda llamada al modelo revisa el diff contra los criterios | Anota las dudas en el PR |
| 7. Publicar | Crea la rama `ai/issue-<n>`, abre un **PR en borrador** enlazado al issue y comenta un resumen con tiempo, tokens y coste | — |

**Garantías:**

- Nunca hace merge ni toca la rama principal; la otra persona revisa siempre el PR.
- Todas las llamadas al modelo pasan por LiteLLM con una clave propia de CI, de modo que el gasto queda registrado y limitado por presupuesto.
- Un issue a la vez (`concurrency`) y tiempo máximo por ejecución (`timeout-minutes`).
- Para pararlo: quitar la asignación, cerrar el issue o cancelar la ejecución en Actions.

**Motor del agente:** un agente de código ejecutable en CI que admita un endpoint compatible con OpenAI (por ejemplo, OpenAI Codex CLI o Aider) apuntando a LiteLLM. Se elige al montar el piloto.

**Configuración en GitHub** (**Settings → Secrets and variables → Actions**):

| Tipo | Nombre | Valor |
| --- | --- | --- |
| Variable | `AI_ASSIGNEE` | Usuario de GitHub reservado como «la IA» |
| Variable | `AI_APPROVERS` | Los dos usuarios autorizados, p. ej. `["persona1","persona2"]` |
| Variable | `LITELLM_BASE_URL` | URL del servidor, p. ej. `https://llm.ejemplo.com/v1` |
| Variable | `LITELLM_MODEL` | Alias del modelo en LiteLLM, p. ej. `capstone-code` |
| Secreto | `LITELLM_CI_KEY` | Clave virtual de CI creada en LiteLLM (nunca la de OpenAI) |

Además, en **Settings → Actions → General**, permitir que GitHub Actions cree PRs, y proteger la rama principal exigiendo revisión.

**Primer piloto propuesto:** un PBI de la fase 1 para extraer la fecha de `WhatsApp Image AAAA-MM-DD at HH.MM.SS.jpeg`, con tres tests: fecha válida, fecha imposible (30 de febrero) y nombre no reconocido. Prueba todo el circuito sin usar fotos reales.

### Servidor LiteLLM compartido

[LiteLLM](https://docs.litellm.ai/) es un proxy compatible con la API de OpenAI. Todas las llamadas al modelo (harness de CI y, si se quiere, los editores de cada uno) pasan por él y quedan registradas.

**Qué permite saber:**

- Gasto en USD por clave, persona, modelo y día, con presupuestos máximos.
- Tokens de entrada y salida por llamada.
- Latencia de cada llamada y errores.
- Gasto por PBI, enviando el número de issue como metadato (`tags: ["issue-12"]`) en cada llamada del harness.

El **tiempo total de cada tarea** lo da GitHub Actions (duración de la ejecución y de cada paso), y el harness lo incluye en el comentario final del PR junto al gasto de LiteLLM.

**Instalación prevista** (Docker Compose en el servidor, en `infra/litellm/`):

| Servicio | Imagen | Función |
| --- | --- | --- |
| `litellm` | `ghcr.io/berriai/litellm:main-stable` | Proxy y panel de administración (`/ui`) en el puerto 4000 |
| `db` | `postgres:16` | Guarda claves, gasto y registros de llamadas |

Configuración mínima (`config.yaml`):

```yaml
model_list:
  - model_name: capstone-code          # alias que usan el harness y los editores
    litellm_params:
      model: openai/<modelo-elegido>
      api_key: os.environ/OPENAI_API_KEY

general_settings:
  master_key: os.environ/LITELLM_MASTER_KEY
  database_url: os.environ/DATABASE_URL
```

Variables en un `.env` del servidor, fuera del repositorio: `OPENAI_API_KEY`, `LITELLM_MASTER_KEY`, `DATABASE_URL` y `POSTGRES_PASSWORD`.

**Pasos:**

1. Elegir el servidor (una VM pequeña basta) con Docker y dominio con HTTPS (por ejemplo, Caddy delante). No exponer el puerto 4000 sin TLS.
2. Copiar `compose.yaml`, `config.yaml` y `.env`, y arrancar con `docker compose up -d`.
3. Comprobar que responde: `curl https://llm.ejemplo.com/health/liveliness`.
4. Entrar al panel (`/ui`) con la clave maestra y crear tres claves virtuales con presupuesto mensual: `persona1`, `persona2` y `ci`.
5. Probar una llamada con cada clave y ver en el panel el gasto, los tokens y la latencia.
6. Guardar la clave `ci` como secreto `LITELLM_CI_KEY` en GitHub y activar el harness.

**Seguridad:** la clave de OpenAI y la maestra solo viven en el servidor; cada persona y el CI usan su clave virtual, revocable. Fijar también un límite de gasto en la cuenta de OpenAI.

**Relación con Langfuse:** Langfuse traza las decisiones de los agentes de la aplicación (fase 5). LiteLLM mide el coste del desarrollo. Si más adelante la aplicación también llama al modelo a través de LiteLLM, este puede reenviar las trazas a Langfuse con su callback, sin cambiar la arquitectura.

### Pendiente de decidir

- Modelo concreto (y confirmar OpenAI como proveedor).
- Servidor donde se aloja LiteLLM y su dominio.
- Herramienta de agente que ejecutará el harness en CI.
- Presupuesto mensual por clave.

## Interfaz

La interfaz decide si la herramienta se entiende de un vistazo. Para el MVP se usa Gradio Blocks con un tema propio (módulo 7), y queda como opción posterior un front web aparte, por ejemplo con Lovable (módulo 1).

1. **Elegir carpeta y perfil:** una sola pantalla, con perfiles de ejemplo para empezar sin configurar.
2. **Procesar:** barra de progreso y un resumen claro (fotos leídas, grupos creados, pendientes).
3. **Revisar:** árbol de carpetas propuesto a un lado; al seleccionar un grupo, sus miniaturas, un mapa con los puntos GPS, la justificación del modelo y una etiqueta de confianza en verde, ámbar o rojo. Acciones: aceptar, renombrar, mover a otra carpeta o enviar a `Pendientes`.
4. **Confirmar y copiar:** resumen final, registro de lo copiado y forma de deshacer.

**Principios de diseño:** pocos elementos por pantalla, lenguaje no técnico, tema claro y oscuro, mensajes amables en los estados vacíos y de error, y un conjunto de fotos de ejemplo para hacer una demostración sin datos personales. Hay que decir la verdad sobre privacidad: el procesamiento es local salvo una o dos miniaturas reducidas por grupo que se envían al LLM.

## Estructura del repositorio

Cada paso del pipeline es un módulo independiente, para probarlo y pedirle código a Copilot o Cursor de uno en uno.

```text
fotos-organizer/
├── README.md
├── requirements.txt
├── .env.example            # claves de API (nunca en el repo)
├── .github/
│   ├── skills/crear-pbi/   # skill para redactar PBIs
│   └── workflows/pbi-ai.yml # harness de desarrollo con IA
├── infra/litellm/          # Compose y config del servidor LiteLLM
├── data/
│   ├── sample/             # 30-50 fotos de prueba
│   └── cache/              # embeddings, geocodificación
├── rules/
│   ├── core/               # criterios generales
│   │   ├── system_prompt.md
│   │   ├── viajes.md       # GPS, anclas, nombrado por nivel
│   │   └── calendario.md   # festivos y puentes
│   └── templates/          # perfiles de ejemplo (viajero, familia)
├── profiles/
│   └── german/             # criterios de usuario (local, fuera del repo)
│       ├── profile.yaml
│       ├── noches_tardes.md
│       ├── festivos.md
│       └── cumpleanos.yaml
├── src/
│   ├── scan.py             # EXIF, fechas, nombres
│   ├── geo.py              # geocodificación inversa
│   ├── embeddings.py       # CLIP: vectores y etiquetas
│   ├── recover.py          # heredar metadatos del original
│   ├── cluster.py          # DBSCAN por tiempo y lugar
│   ├── profile.py          # carga y valida el perfil
│   ├── agents.py           # orquestador y subagentes
│   ├── plan.py             # JSON de movimientos
│   ├── tracing.py          # trazas con Langfuse
│   └── execute.py          # copia al árbol aprobado
├── ui/
│   ├── app.py              # interfaz Gradio
│   └── theme.py            # tema y estilos
└── tests/
```

## Reglas de ejemplo para los agentes

Punto de partida para los archivos de reglas, entre ellos `rules/core/system_prompt.md` y `rules/core/viajes.md`. Se ajustan mirando las decisiones que el modelo toma mal con la muestra.

### `system_prompt.md` (orquestador)

````markdown
Eres el organizador de la fototeca de German. Recibes un resumen por grupo
de fotos (fechas, lugares, etiquetas de contenido, confianza de la fecha)
y decides en qué carpeta va cada grupo.

## Estructura
- Raíz por año: `2026/`.
- Dentro, una carpeta por viaje o evento relevante.
- Lo que no tiene entidad relevante va a `Noches/<Evento> en <Ciudad>`
  o a `Otros/<tema>`.

## Contexto personal
- Casa: área metropolitana de Madrid.
- Capturas de pantalla y documentos: si su fecha cae dentro de un viaje,
  se quedan en el viaje; si no, van a `Otros/Capturas`.

## Reglas generales
- Si la confianza es menor de 0,7, usa `Pendientes` y explica por qué.
- Si dos grupos parecen el mismo evento, propón fusionarlos.
- Nombres en español, sin tildes ni caracteres raros: `Escocia`, `Cena en Madrid`.
- Nunca propongas borrar ni mover: solo copiar.

## Salida (JSON, una entrada por grupo)

```json
{
  "grupo": "id",
  "carpeta_destino": "2026/Escocia",
  "regla": "viajes",
  "confianza": 0.0,
  "justificacion": "texto breve"
}
```
````

### `viajes.md` (skill)

```markdown
- Un grupo es viaje si está a más de 100 km de casa durante 2 días o más.
- Nombra la carpeta por el nivel geográfico más bajo que contenga todos
  los puntos GPS y anclas del viaje: ciudad si es una sola (`Edimburgo`),
  región o país si hay varias (`Escocia`); si hay varios países, un nombre
  que los reúna.
- En el Reino Unido usa la región (Escocia, Gales, Inglaterra), no el país.
- Ignora escalas y lugares con muy pocas fotos.
- Las fotos sin GPS cuya fecha cae dentro del viaje y cuyas etiquetas
  encajan (paisaje, monumentos) entran en ese viaje.
- Si la fecha viene del nombre de WhatsApp se usa igualmente:
  la fecha manda sobre el contenido visual, salvo que haya un ancla
  reconocible en el grupo, que prevalece sobre todo.
```

### `noches_tardes.md`, `festivos.md` y `cumpleanos.md` (skills)

```markdown
## Prioridad (de mayor a menor)
ancla o viaje > cumpleaños o Navidad > noches o tardes > resto.
Dentro de un viaje no se crean carpetas de noches ni de tardes.

## Noches y tardes
- Noche: fotos entre las 21:00 y las 06:00 sin lugar singular.
  Carpeta `Noches/<Evento> en <Ciudad>`, por ejemplo `Cena en Madrid`.
- Tarde: fotos entre las 16:00 y las 21:00 sin lugar singular.
  Carpeta `Tardes/<Evento> en <Ciudad>`.
- La hora viene del EXIF o, en WhatsApp, del nombre del archivo.

## Navidad
- Del 24 de diciembre al 6 de enero va a `<año>/Navidad`.
  El año es el de la fecha de inicio (24 dic 2026 -> `2026/Navidad`).

## Cumpleaños
- Lee `profiles/<usuario>/cumpleanos.yaml` (nombre, día, mes, relación).
- Un grupo dentro de ±1 día del cumpleaños, o del fin de semana más
  cercano si hay etiquetas de celebración (tarta, velas),
  va a `<año>/Cumpleaños/<Nombre>`.
- Si hay dudas entre cumpleaños y otro criterio, explica la duda en la
  justificación y baja la confianza.
```

### `profiles/german/profile.yaml` (criterios de usuario)

```yaml
idioma_carpetas: es
casa: Madrid
viaje:
  distancia_minima_km: 100
  dias_minimos: 2
calendario:
  pais: ES
  region: MD
franjas:
  noche: ["21:00", "06:00"]
  tarde: ["16:00", "21:00"]
navidad:
  inicio: "12-24"
  fin: "01-06"
whatsapp_sin_ubicacion:
  accion: asignar_por_fecha   # o: pendientes
  margen_dias: 1
estructura: "{año}/{criterio}/{nombre}"
capturas:
  dentro_de_viaje: quedarse_en_viaje   # o: otros
  fuera_de_viaje: "Otros/Capturas"
```

## Riesgos y ampliaciones

El mayor riesgo es de datos, no de código: los metadatos desaparecen por el camino y el LLM puede ser inconsistente entre ejecuciones.

| Riesgo | Mitigación |
| --- | --- |
| Las fotos pierden el EXIF al pasar por WhatsApp u otras apps | Probar siempre con originales copiados por USB; recuperar metadatos del original por similitud (fase 4); enviar como «documento» conserva el EXIF. |
| Fecha de WhatsApp posterior a la real (ej.: foto del 25 nov recibida el 2 dic) | La fecha del nombre se asume aproximada (el retraso suele ser de pocos días); ventanas con ±1 día de margen y, si contradice a las fotos vecinas con EXIF, prevalecen estas. |
| Nombres de archivo distintos (`IMG_`, `WhatsApp Image`, solo números) | No depender solo del nombre; tratar los números largos como confianza baja. |
| El LLM nombra distinto la misma carpeta entre ejecuciones | Salida en JSON, temperatura baja, convenciones de nombres en las reglas, caché de grupos resueltos y trazas en Langfuse para comparar ejecuciones. |
| El LLM identifica mal un lugar poco conocido | Responder «no sé» y enviar a `Pendientes`; reconocer solo monumentos famosos. |
| Privacidad: son fotos personales | Procesar en local lo posible, reducir las imágenes enviadas al LLM, no subir nada sin revisarlo y no guardar imágenes en las trazas (módulo 13). |
| Pérdida de archivos | Solo se copia; plan aprobado antes de ejecutar; registro de cada movimiento. |

**Ampliaciones, a tu ritmo:** eliminación de duplicados con dos umbrales (seguro y dudoso) y cuarentena `_duplicados`; vídeos.

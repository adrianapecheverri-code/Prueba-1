# Dashboard automático desde Excel

Plantilla del curso **Estud-IA · Sesión 8**. Es una herramienta web hecha con [Streamlit](https://streamlit.io): subes un archivo de Excel (.xlsx) o CSV (.csv) y arma un tablero con indicadores, avisos de calidad de datos y gráficos.

La idea de la sesión: **la IA te ayuda a construir la herramienta; la herramienta funciona sola.** La app no se conecta a ninguna IA ni usa claves.

## Qué hay en este repositorio

| Archivo | Para qué sirve |
| --- | --- |
| `app.py` | El código de la herramienta. Esta versión ya funciona. |
| `requirements.txt` | Las librerías que Streamlit debe instalar: `streamlit`, `pandas` y `openpyxl` (sin esta última no lee archivos de Excel). |
| `datos_de_prueba/` | Cinco archivos ficticios para probar la herramienta. |

## Paso a paso

### 1. Crea tu copia del repositorio
1. Entra a GitHub con tu cuenta. Si no tienes, en github.com elige **Sign up** o **Continue with Google** y verifica tu correo.
2. En esta página, pulsa **Use this template** y luego **Create a new repository**.
3. Ponle un nombre (por ejemplo, `mi-dashboard`), déjalo **Public** y pulsa **Create repository**.

### 2. Publica la app en Streamlit
1. Entra a [share.streamlit.io](https://share.streamlit.io) y elige continuar con GitHub. Autoriza a Streamlit.
2. Pulsa **Create app** y elige publicar desde un repositorio de GitHub.
3. Elige tu repositorio, la rama `main` y el archivo `app.py`.
4. Pulsa **Deploy**. En unos minutos tendrás un enlace a tu herramienta.
5. Prueba la app con los archivos de `datos_de_prueba`.

### 3. Mejora la app con tu IA
1. Pídele a tu IA una versión nueva de `app.py` (abajo hay un prompt de ejemplo).
2. En GitHub, abre `app.py`, pulsa el lápiz (**Edit**), borra el contenido y pega el código nuevo.
3. Pulsa **Commit changes** y escribe qué cambiaste (por ejemplo: «agrega promedio por categoría»).
4. Streamlit actualiza la app sola. Si algo falla, en el historial de `app.py` (**History**) puedes volver a la versión anterior.

## Cómo sabe Streamlit qué mostrar

Streamlit hace exactamente lo que dice `app.py`: lo lee de arriba hacia abajo y cada línea que empieza con `st.` dibuja algo en la página (`st.title` un título, `st.file_uploader` el botón para subir archivos, `st.metric` un indicador, `st.bar_chart` un gráfico). Cuando alguien sube un archivo o cambia una opción, vuelve a leerlo todo con los datos nuevos. Para cambiar lo que muestra la app, pide el cambio a tu IA y guarda la versión nueva en GitHub.

## Crear una herramienta nueva desde cero

1. En GitHub: **New** > escribe un nombre > **Public** > marca **Add a README** > **Create repository**.
2. Pide a tu IA el plan y el código (adapta el prompt de ejemplo a tu problema y a las columnas de tu archivo).
3. En el repositorio: **Add file** > **Create new file** > nombre `app.py` > pega el código > **Commit changes**. Repite con `requirements.txt` (las librerías, una por línea).
4. Publica en share.streamlit.io como en el paso 2 de arriba.
5. Prueba con un archivo ficticio cuyos resultados hayas calculado antes en Excel.

## Si la app se duerme

Si nadie usa la app en 12 horas, Streamlit la pone a dormir. Al abrirla aparece un botón para despertarla: púlsalo y espera un momento.

## Prompt de ejemplo

> Eres un desarrollador que explica a principiantes. Escribe una app de Streamlit en un solo archivo llamado app.py. La app debe tener un botón para subir un archivo .xlsx o .csv, mostrar el número de filas, celdas vacías y filas duplicadas, mostrar un gráfico de barras de una columna numérica agrupada por una columna de texto y un filtro en la barra lateral. Usa solo streamlit, pandas y openpyxl. No uses claves ni servicios externos. Antes de escribir el código, explica en pasos qué hará la app. Después entrega el código completo.

## Reglas

- **Solo datos ficticios.** El repositorio y la app son públicos: cualquiera con el enlace puede verlos.
- **Nunca pegues contraseñas ni claves** en el código.
- **Prueba antes de confiar.** Compara los totales del tablero con totales que ya conozcas. Que el código lo haya escrito una IA no significa que esté bien.

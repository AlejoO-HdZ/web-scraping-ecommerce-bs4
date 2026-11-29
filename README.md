# Proyecto: Web Scrapping en Comercio Electrónico Tiendas Branchos - Documentación Técnica

---

---

## INTRODUCCION. Descripción General del Proyecto

Este repositorio documenta la integración del ciclo de vida analítico **CRISP-DM** con prácticas de **DevOps** para el análisis de catálogos de comercio electrónico (*e-commerce*), enfocado específicamente en camisetas de mujeres en Tienda E-Commerce. El proyecto es una propuesta de solucion de software a la brecha operativa entre la extracción no invasiva (web srapping), la gestión formal de configuración de entornos locales y remotos, control de versiones (Git-GitHub), CI (GitHub Actions-Workflows) y CD (GitHub Pages).
El proyecto desarrollado, integra una edición y sincronización local en IntelliJ IDEA, para validar la estructura y flujo del pipeline CI, un control de versiones (Git /GitHub), ejecución automatizada en la nube mediante GitHub Actions, validación de calidad de datos y artefactos con “pytest” y finalmente como resultado de toda las evidencias, una publicación continua en GitHub Pages (index.html) en nube. De este modo, cada actualización y cada paso del flujo de trabajo mantiene sincronizados los archivos CSV, el jupyter (.ipynb) de análisis, la suite de pruebas de calidad y la presentación visual continua y automatizada con las métricas y datos obtenidos.

El proyecto es realizado por fases/etapas, las cuales se describiran a continuacion:

---

---

## EA1 - FASE 1. Descripción del Método de Extracción Web Scrapping

En esta fase se implemenento el método de extracción, el cual se basa en una estrategia de **Web Scraping No Invasivo** utilizando metadatos estructurados **JSON-LD** (*JavaScript Object Notation for Linked Data*). En lugar de depender de selectores CSS frágiles que se rompen frecuentemente ante actualizaciones o cambios visuales en el diseño del sitio web, el script en Python localiza, parsea e interpreta los bloques de metadatos oficiales inyectados directamente en el código fuente de la página. Esto permite capturar de manera limpia y estandarizada referencias comerciales, precios y marcas, evitando saturar la infraestructura del servidor de origen y garantizando un conjunto de datos tabular consistente y de alta calidad para su posterior análisis. 

Se emplean practicas eticas como tiempos de pausa estrictos (Rate Limiting) de 3.0 sdegundos, validacion previa del archivo robots.txt y se usa la cabecera de Identificación (User-Agent) para transparencia del script. Esto con el fin de no saturar el servidor y de respeto al sitio web.


### Tecnologías, Librerías y Versiones
| Componente / Herramienta | Versión | Propósito Técnico |
| :--- | :--- | :--- |
| **Python** | 3.10+ | Entorno de ejecución para los scripts de minería y análisis de datos. |
| **IntelliJ IDEA** | Latest | Entorno de desarrollo para gestión visual y terminal integrada. |
| **Git Bash (MINGW64)** | 2.x | Interfaz de línea de comandos para control de versiones local. |
| **GitHub** | Cloud | Alojamiento del repositorio oficial (`origin/main`) y flujos CI/CD. |
| **`beautifulsoup4`** | v4.12.x | Análisis sintáctico de documentos HTML para extracción de metadatos. |
| **`requests`** | v2.31.x | Ejecución de peticiones GET seguras hacia el portal web. |
| **`pandas`** | v2.1.x | Limpieza, transformación y exportación de datos tabulares a CSV. |
| **`json` (Nativo)** | Python | Parseo y validación de estructuras JSON-LD. |
| **`ipykernel`** | v6.x | Núcleo de Jupyter integrado para la ejecución interactiva del código estructurado por celdas. |

---

## Prácticas Éticas y Manejo de JSON-LD
* **Acceso No Invasivo:** Las peticiones al servidor se realizan de forma controlada y espaciada para evitar la saturación de la infraestructura de origen.
* **Uso Exclusivo de Datos Públicos:** Extracción limitada a la información abierta del catálogo (precios, marcas y referencias), omitiendo credenciales o áreas privadas.
* **Estrategia JSON-LD (*JavaScript Object Notation for Linked Data*):** En lugar de depender de selectores CSS frágiles que se rompen ante cambios de diseño, el sistema extrae metadatos estructurados oficiales inyectados en el código fuente. Esto garantiza la integridad y estandarización del *dataset* resultante.

---

---

## EA2 - FASE 2 - Versionamiento y Estructura CI para GitHub Actions

En esta fase 2 se Implementa una solución de software basada en prácticas DevOps y control de
versiones Git y GitHub, mediante la refactorización del Script de extracción de datos, la gestión de
alojamiento, commits y sincronización en GitHub, y la estructuración base de flujos de
automatización, para asegurar un desarrollo estable, escalable y reproducible, encaminado el proceso y flujo a la integracion continua con GitHub Actions y Workflows.

### Estructura Preliminar del Repositorio
```text
/
├── .github/
│   └── workflows/
│       └── main.yml        # Esqueleto base para Pipeline de Integración Continua (CI/CD) (fase 3)
├── Melo_Luis_EA2_camisetas_mujeres_analytics.csv                # Dataset exportado obtenido del script srapping
├── Melo_Luis_EA2_Analizando-Integracion-Scrapping-Github.ipynb  # Script principal de Web Scraping 
└── README.md               # Documentación técnica del proyecto

```
---

---
## EA3 - FASE 3 (FINAL) - Automatizado y Presentacion del Web Scrapping - Tiendas Branchos

En esta fase final se configura e implementa el Pipeline de **Web Scraping, Analítica de Precios e Integración Continua (CI/CD)** construido en Python 3.13 y automatizado con **GitHub Actions** para rastrear el catálogo de camisetas para mujer en Tiendas Branchos, detectar variaciones de precios y publicar un tablero analítico estático (`index.html`) en GitHub Pages.

### NOTA: Continuidad de la Nomenclatura (EA2) para Etapa 3

Para gestionar la Trazabilidad de artefactos (EA2), se decide conservar los nombres con el prefijo EA2 en el cuaderno y los archivos CSV: `Melo_Luis_EA2_Analizando-Integracion-Scrapping-Github.ipynb`, `Melo_Luis_EA2_camisetas_mujeres_analytics.csv` y `Melo_Luis_EA2_camisetas_mujeres_anterior.csv` por continuidad técnica y trazabilidad.
Estos archivos constituyen la base analítica heredada sobre la que se integra el pipeline CI/CD y el reporte index.html basándome en el Script implementado desde la EA1, por tanto, en esta FASE 3; mantener la nomenclatura como EA2, evita romper referencias de ruta en notebook, main.yml o pytest, y previene desajustes al sincronizar cambios con el repositorio remoto. Ademas, el Control de cambios en rama “main” con commits manuales realizados desde IntelliJ IDEA y commits automatizados firmados por `github-actions[bot]`, no tendrán conflictos de nombre, caso contrario si cambiaran. Con este contexto, la estructura final del repositorio remoto `“web-scraping-ecommerce-bs4”` para el flujo del GitHub Actions y GitHub Pages quedaría finamente así:

### Estructura Final del Proyecto

| Archivo / Carpeta                                             | Descripción |
|:--------------------------------------------------------------| :--- |
| `Melo_Luis_EA2_Analizando-Integracion-Scrapping-Github.ipynb` | Cuaderno principal con el flujo de extracción, limpieza, comparación histórica y generación del reporte HTML. |
| `Melo_Luis_EA2_camisetas_mujeres_analytics.csv`                         | Dataset procesado de la ejecución más reciente. |
| `Melo_Luis_EA2_camisetas_mujeres_anterior.csv`                          | Respaldo histórico utilizado para calcular productos nuevos, faltantes y movimientos de precios. |
| `index.html`                                                  | Reporte visual interactivo con métricas comparativas, gráficos, marca líder, variaciones de precio por MPN y buscador. |
| `tests/test_webscrapping.py`                                  | Suite de pruebas automatizadas con `pytest` para validar calidad de datos y estructura de salida. |
| `requirements.txt`                                            | Dependencias de Python necesarias para ejecutar el pipeline. |
| `.github/workflows/main.yml`                                  | Definición del flujo de CI/CD en GitHub Actions. |
| `.gitignore`                                                  | Reglas de exclusión para evitar versionar datos crudos (`ea1_...csv`) y artefactos temporales. |

### Estructura Final en Repositorio
```text
├── .github/
│   └── workflows/
│       └── main.yml                                   # Pipeline completo de CI/CD para scraping, reporte y despliegue
├── tests/
│   └── test_webscrapping.py                           # Pruebas automatizadas de validación del web scraping
├── Melo_Luis_EA2_camisetas_mujeres_analytics.csv                # Dataset exportado obtenido del script de scraping
├── Melo_Luis_EA2_camisetas_mujeres_anterior.csv                 # Dataset histórico/anterior de referencia del EA2
├── Melo_Luis_EA2_Analizando-Integracion-Scrapping-Github.ipynb  # Script principal de Web Scraping y análisis
├── index.html                                         # Reporte visual generado automáticamente y publicado en GitHub Pages
├── README.md                                          # Documentación técnica del proyecto
└── requirements.txt                                   # Dependencias de Python necesarias para el entorno y el workflow

```
### Funcionamiento del Pipeline CI/CD

El flujo de trabajo definido en `.github/workflows/main.yml` se ejecuta bajo tres modalidades:
1. **Integración Continua (`push` a `main`):** Se activa automáticamente ante cambios en el código o pruebas, ignorando modificaciones exclusivas en `index.html` y los archivos `.csv` (`paths-ignore`) para evitar bucles de ejecución.
2. **Ejecución Programada (`schedule`):** Corre todos los domingos a las **12:00 UTC (07:00 AM hora Colombia)**.
3. **Ejecución Manual (`workflow_dispatch`):** Puede lanzarse bajo demanda desde la pestaña **Actions > Run workflow** en GitHub.

### Etapas de ejecución
1. Configura un entorno limpio en `ubuntu-latest` con **Python 3.13**.
2. Instala dependencias desde `requirements.txt`.
3. Ejecuta el cuaderno mediante `jupyter nbconvert` generando una copia temporal (`EA2_ejecutado.ipynb`) sin alterar el cuaderno original.
4. Corre las pruebas de calidad (`pytest -v tests/test_webscrapping.py`). Si alguna prueba falla, el pipeline se detiene y no publica datos corruptos.
5. Verifica si hubo cambios en `Melo_Luis_EA2_camisetas_mujeres_analytics.csv`, `Melo_Luis_EA2_camisetas_mujeres_anterior.csv` o `index.html`; de existir cambios, registra un commit automático firmado por `github-actions[bot]`.

### Pruebas Automatizadas (`tests/test_webscrapping.py`)

El proyecto incluye una suite de pruebas con `pytest` para validar la existencia, estructura y calidad de los datos y artefactos generados por el pipeline de Tiendas Branchos:

* **`test_csv_existe_y_tiene_datos`:** Verifica que `Melo_Luis_EA2_camisetas_mujeres_analytics.csv` exista en la raíz, se lea con separador `;` y codificación `utf-8-sig`, y contenga al menos un registro.
* **`test_columnas_criticas_sin_nulos`:** Comprueba que existan las columnas `Nombre del Producto`, `Precio_Numerico` y `Marca`, sin valores nulos en esas columnas ni filas duplicadas en el dataset.
* **`test_precios_numericos_validos`:** Valida que `Precio_Numerico` contenga valores convertibles a numérico y estrictamente mayores a `0`.
* **`test_cuaderno_y_reporte_existen`:** Confirma que `Melo_Luis_EA2_Analizando-Integracion-Scrapping-Github.ipynb` tenga formato válido (`nbformat` v4) con celdas de código y que `index.html` exista y no esté vacío.

### Cómo se ejecutan las pruebas

Las pruebas se automatizaron con GitHub Actions y el workflows, dentro del pipeline del workflow se valida que pasen todas y el flujo sea de calidad. Para entornos locales se deben ejecutar desde la raíz del proyecto (en la terminal de IntelliJ IDEA o en entornos locales) de la siguiente forma desde la terminal:

```bash
pytest -v tests/test_webscrapping.py
```
---

---
### INSTALACION y USO. 

El proceso general de instalación y configuración del proyecto consta de las siguientes etapas:

1. **Obtención del Código Fuente:** Se descarga o clona el repositorio oficial del proyecto en la máquina de trabajo utilizando Git y la terminal (por ejemplo, Git Bash), ubicándolo en una ruta local de trabajo.
2. **Aislamiento y Dependencias del Entorno:** Se crea un entorno virtual de Python y se instalan las librerías declaradas en `requirements.txt` (`pandas`, `beautifulsoup4`, `requests`, `numpy`, `matplotlib`, `nbformat`, `jupyter`, `nbconvert` y `pytest`), junto con `ipykernel` para la ejecución y lectura interactiva del código estructurado por celdas en el entorno de desarrollo elegido (Jupyter Lab, Jupyter Notebook o VS Code).
3. **Configuración de Identidad y Autenticación en Git:** Se configuran los parámetros básicos de usuario en Git asociando una identidad segura y protegida —se sugiere emplear el correo privado (`noreply`) provisto por GitHub para mantener la trazabilidad de los commits—, dejando la elección de credenciales o tokens de acceso (PAT o SSH) a criterio de cada integrante.
4. **Ejecución, Validación y Sincronización con el Workflow:** Se ejecuta el notebook de web scraping y análisis, se validan los resultados con `pytest` y se sincronizan los cambios con GitHub para activar el pipeline en `.github/workflows/main.yml`.

---

### Paso a Paso de Instalación y Uso

#### 1. Clonar el repositorio y entrar al directorio
Desde Git Bash o tu terminal preferida, clona el repositorio y accede a la carpeta del proyecto:

```bash
git clone https://github.com/AlejoO-HdZ/web-scraping-ecommerce-bs4.git
cd TU_REPOSITORIO
```

#### 2. Configurar la identidad de Git
   Establece tu nombre y correo electrónico (se recomienda usar tu dirección ID+usuario@users.noreply.github.com de GitHub) antes de realizar commits:
```bash
git config --global user.name "Tu Nombre"
git config --global user.email "TU_ID+TU_USUARIO@users.noreply.github.com"
```

#### 3. Crear y activar el entorno virtual (opcional)
Genera un entorno virtual aislado en la raíz del repositorio (recomendado Python 3.10 o superior):

```bash
python -m venv .venv

```

#### 4. Instalar dependencias y registrar el kernel de Jupyter
Con el entorno .venv activo, instala todos los paquetes del requirements.txt y vincula el kernel para ejecutar las celdas del notebook:

```bash
pip install --upgrade pip
pip install -r requirements.txt
python -m ipykernel install --user --name=webscraping-env --display-name="Python (WebScraping)"

```

#### 5. Ejecutar el notebook de web scraping y análisis
Puedes abrir el proyecto en modo interactivo o ejecutarlo directamente desde la consola:

```bash
jupyter nbconvert --to notebook --execute Melo_Luis_EA2_Analizando-Integracion-Scrapping-Github.ipynb --output EA2_ejecutado.ipynb --ExecutePreprocessor.timeout=600

```
#### 6. Validar con pruebas automatizadas
Ejecuta la suite de pruebas con pytest para verificar el correcto funcionamiento del scraping, la estructura del CSV y las reglas de validación del proyecto:

```bash
pytest -v tests/test_webscrapping.py

```
#### 7. Sincronizar cambios y disparar el workflow de GitHub Actions
Sube tus cambios al repositorio remoto para activar automáticamente el pipeline configurado en .github/workflows/main.yml (pruebas con pytest, generación del reporte index.html y despliegue en GitHub Pages):

---

## AUTOMATIZACION - Flujo de Trabajo CI/CD (Integracion CRISP-DM + DevOps)

- **1. Comprensión del Negocio y Datos:** Análisis inicial del problema de comercio electrónico, identificando la distribución heterogénea de precios y la necesidad de consolidar información de camisetas en Tiendas Branchos (CRISP-DM Fases 1-2).
- **2. Extracción No Invasiva JSON-LD:** Ejecución del script en Python utilizando `requests` y `beautifulsoup4` para capturar metadatos JSON-LD estructurados sin comprometer los servidores del portal.
- **3. Versionamiento Local:** Gestión y procesamiento de la información mediante celdas con `ipykernel`, organizando el código y asegurando la trazabilidad local con el flujo híbrido de IntelliJ IDEA y Git Bash, empleando identidades protegidas (`@users.noreply.github.com`).
- **4. Repositorio Remoto y Sincronización:** Consolidación y envío de los cambios mediante *commits* y *push* hacia la rama principal (`origin/main`) en GitHub utilizando autenticación segura.
- **5. Integración Continua y Despliegue Automatizado (GitHub Pages):** Ejecución automática de validaciones con `pytest`, actualización de datos y publicación continua de `index.html` como presentación web con los datos y métricas del análisis en **GitHub Pages**, orquestada desde `.github/workflows/main.yml`.

---

## DESPLIEGUE - Presentación de Resultados Finales - Reporte en vivo (GitHub Pages)

El despliegue continuo (**CD**) se realiza de forma automática aprovechando **GitHub Pages**, sirviendo el archivo `index.html` actualizado desde la rama `main` tras la ejecución exitosa del *workflow* en **GitHub Actions**. Una vez que el *pipeline* publica `index.html` y los archivos `.csv` actualizados en `main`, la publicación se mantiene sincronizada con el entorno local mediante los siguientes pasos:

### Configuración del Servicio, Permisos y Variables/Secretos

1. **Habilitación de GitHub Pages:** Tras una ejecución exitosa del *pipeline* en **GitHub Actions**, se entra al repositorio en GitHub, y en  **Settings → Pages** se habilita **Build and deployment** apuntando a la rama `main` y a la carpeta raíz `/` (donde se genera y reside `index.html`).
2. **Permisos automáticos con `GITHUB_TOKEN`:** El *workflow* en `.github/workflows/main.yml` utiliza el `GITHUB_TOKEN` automático de GitHub Actions con permiso de escritura en el repositorio (`contents: write`), evitando exponer credenciales personales. Esto permite que `github-actions[bot]` realice *commit* y *push* automáticos hacia `main` y alimente el despliegue en GitHub Pages tras cada ejecución.
3. **Secretos y variables de entorno:** Por ahora el proyecto no requiere variables o claves adicionales; si más adelante se necesitan, se registran en **Settings → Secrets and variables → Actions** y se inyectan en el paso correspondiente del *workflow*.

### Flujo de Despliegue y Sincronización

1. **Sincronización local (IntelliJ IDEA):** Realiza los ajustes y *push* correspondientes, y utiliza **Git → Update Project** (con *Merge*) para traer al entorno local los últimos cambios generados por `github-actions[bot]` en `main`.
2. **Ejecución en GitHub Actions:** Al hacer *push* a `main` (o disparar el *workflow* manualmente), el *runner* instala las dependencias de `requirements.txt`, ejecuta el *web scraping* y actualiza los archivos `.csv` y `index.html`.
3. **Zona horaria:** Ten en cuenta que los *runners* de GitHub Actions operan en **UTC**, lo que representa una diferencia de **-5 horas** respecto a la hora de Colombia (`UTC-5`).
4. **Publicación en GitHub Pages:** GitHub Pages publica y sirve automáticamente el `index.html` actualizado desde la rama `main` tras cada *push* automático del bot.

---
### RESULTADO DEL DESPLIEGUE
Consultar el dashboard comparativo actualizado automáticamente aquí:
- Ver reporte en GitHub Pages (Visit site): https://alejoo-hdz.github.io/web-scraping-ecommerce-bs4/

---

---

### Autor y Proposito

Proyecto desarrollado como práctica académica y se realiza exclusivamente con fines académicos e investigativos bajo los lineamientos institucionales y metodológicos establecidos, garantizando la transparencia, reproducibilidad y buenas prácticas en la ingeniería de software y análisis de datos.

---

# 🏀 Dinastías y Dependencia: Análisis Estratégico NBA

Proyecto de análisis de datos enfocado en evaluar la evolución histórica y actual de las franquicias de la NBA, el rendimiento individual de los jugadores y el impacto de su ausencia en los resultados del equipo (**Delta de Victoria**) para respaldar decisiones estratégicas de plantilla.

---

## 🚀 Actualización del Pipeline (Datos en Tiempo Real)
Originalmente desarrollado con datasets históricos estáticos (temporadas 2020-2022), el proyecto fue refactorizado para incorporar un **flujo ETL automatizado en Python** conectado directamente a la **API oficial de la NBA (`nba_api`)**, permitiendo integrar estadísticas y partidos recientes (temporadas **2025-26** y **2026-27**) de forma incremental.

### Flujo de Arquitectura
`nba_api (stats.nba.com)` ➔ `Python / Pandas (Extracción y Limpieza)` ➔ `SQL Server (DB_NBA)` ➔ `Power BI Dashboard`

---

## 👥 Equipo
* **Gonzalo Arratia** - Data Analyst
* **Jeimy Camargo** - Data Analyst
* **Melanie Lopez** - Data Analyst
* **Celia Vargas** - Data Analyst

## ☁️ Arquitectura Cloud & Despliegue
Hemos seleccionado **Microsoft Azure** como nuestra infraestructura en la nube debido a su integración nativa con nuestro stack tecnológico (SQL Server + Power BI).
> En el siguiente **Diagrama de Arquitectura**, se detalla el flujo ETL implementado en la nube para la ingesta, limpieza y visualización de estadísticas de la NBA.

[Arquitectura del Proyecto](docs/ArquitecturaDeDatosNBA.png)

## 🏀 Modelo de Datos – NBA
Para estructurar correctamente la información histórica de la NBA, se diseñó un modelo Entidad-Relación (ER) que organiza jugadores, equipos, estadísticas y temporadas, permitiendo realizar consultas analíticas eficientes y escalables.
Este modelo garantiza consistencia en los datos y facilita el análisis exploratorio y la construcción de métricas avanzadas.  
  
📌 Visualizar diagrama completo:
[Ver Diagrama ER](docs/Diagram_ER_DB_NBA.PNG)

### 🏗️ Componentes de la Solución
* **Almacenamiento (PaaS):** Migración de la base de datos local a **Azure SQL Database** (Capa Basic/Serverless). Esto garantiza escalabilidad y alta disponibilidad de los datos históricos.
* **Orquestación (ETL):** Implementación de scripts de Python en **Azure Functions** con *Time Triggers*.
  * *Objetivo:* Ejecución automática diaria (6:00 AM) para la ingesta de nuevos resultados de partidos y actualización de estadísticas.
* **Visualización:** Conexión directa mediante **Power BI Service** con actualización programada, eliminando la dependencia de servidores locales.

### 🔐 Seguridad y Gobernanza
Simulamos un entorno empresarial utilizando **Azure Active Directory (Entra ID)** para la gestión de roles:
* **Rol Data Engineer:** Acceso de escritura/lectura a la BD para mantenimiento del ETL.
* **Rol Scout/Analista:** Acceso de solo lectura a los reportes de Power BI para evitar alteraciones accidentales de los datos.

## 📂 Estructura del Repositorio
* `/data`: Archivos CSV crudos y procesados listos para ingesta.
* `/sql`: Scripts DDL de creación de base de datos, tablas y claves foráneas.
* **`/src`**: Scripts del pipeline ETL automatizado y notebooks históricos.
  * `01_extraccion_api.py`: Descarga equipos, estadísticas por partido de jugadores activos, catálogo biográfico y listado de partidos oficiales desde `nba_api`.
  * `02_extraccion_partidos_detalle.py`: Extracción incremental con guardado por lotes de resúmenes de partidos, marcadores por cuarto (`LineScore`) y jugadores inactivos (`BoxScoreSummaryV3`).
  * `03_limpieza_datos.py`: Normalización de tipos de datos, conversión de unidades métricas (altura/peso), estandarización de temporadas y cruce de claves.
  * `04_carga_sql.py`: Inserción automatizada e idempotente (evitando duplicados) en las 6 tablas relacionales de SQL Server (`Team`, `Players`, `Game_Summary`, `Line_Score`, `Inactive_Players`, `Player_Stats`).
* `/dashboard`: Archivo de Power BI (`informe_final_NBA.pbix`) con el modelo relacional, medidas DAX y visualizaciones interactivas.
* `/docs`: Documentación de arquitectura y diccionario de datos.
* `/eda`: Archivos Análisis Exploratorio de Datos en Python.
* `/informe`: Archivo del informe del proyecto.

## 🛠 Tecnologías
* **Lenguajes:** Python 3, `nba_api`, `pandas`, `pyodbc`.
* **Base de Datos:** Microsoft SQL Server (`SQLEXPRESS`)
* **Cloud:** Microsoft Azure (SQL Database, Functions).
* **Visualización:** Power BI Desktop & Service.
* **Entorno:** Jupyter Notebooks, VS Code, SSMS.
* **Control de Versiones:** Git & GitHub

---
## ⚙️ Cómo ejecutar la actualización de datos

1. **Clonar el repositorio y activar el entorno virtual:**
   ```bash
   git clone [https://github.com/Mel-Lopez21/NBA_Analisis_PFinal.git](https://github.com/Mel-Lopez21/NBA_Analisis_PFinal.git)
   cd NBA_Analisis_PFinal
   python -m venv venv
   source venv/Scripts/activate  # En Windows Git Bash
   pip install nba_api pandas pyodbc

2. **Ejecutar el pipeline ETL en orden:**
  python src/01_extraccion_api.py
  python src/02_extraccion_partidos_detalle.py
  python src/03_limpieza_datos.py
  python src/04_carga_sql.py

3. **Refrescar el Dashboard:**
  Abrir dashboard/informe_final_NBA.pbix en Power BI Desktop y presionar Actualizar.
---

## 🚀 Demo

Podés visualizar la presentación interactiva del proyecto en el siguiente enlace:

🔗 [Ver Demo Online](https://view.genially.com/698a8e223d5eb58322dad872/interactive-content-analisis-de-la-evolucion-de-franquicias-y-el-impacto-critico-de-jugadores-en-la-nba)

---

## 📄 Informe Técnico

El informe completo del proyecto, incluyendo metodología y conclusiones, se encuentra disponible aquí:

📑 [Ver Informe Completo](Informe/README.md)

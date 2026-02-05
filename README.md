# 📊 Análisis de Perfil de Clientes - Proyecto de Data Visualization

## 🎯 Descripción del proyecto

Proyecto de análisis de datos end-to-end enfocado en segmentación de clientes, desarrollado como proyecto final del **módulo de Data Visualization**  del Bootcamp Data Driven Decision Specialist

Este proyecto demuestra un flujo completo de análisis de datos: desde el análisis exploratorio (EDA) y limpieza de datos en Python, 
hasta la creación de dashboards interactivos en Power BI para comunicación con stakeholders de negocio.

---

## 🛠️ Tecnologías utilizadas

- **Python 3.x**
  - pandas (manipulación de datos)
  - numpy (operaciones numéricas)
  - matplotlib & seaborn (visualizaciones)
  - squarify (gráficos treemap)
  
- **Power BI Desktop**
  - Dashboards interactivos
  - Medidas DAX
  - Modelado de datos

---


## 🔍 Flujo de trabajo del análisis

### 1️⃣  **Análisis Exploratorio de Datos (Python)**

**Dataset:** 2,205 clientes × 39 variables

**Pasos realizados:**
- ✅ Evaluación de calidad e integridad de datos
- ✅ Detección y eliminación de duplicados (8% duplicados encontrados - 184 registros)
- ✅ Corrección de tipos de datos (variables monetarias convertidas a numérico)
- ✅ Detección y tratamiento de valores atípicos (valores negativos en categorías de gasto)
- ✅ Análisis e imputación de valores faltantes
- ✅ Ingeniería de características para segmentación de clientes

**Hallazgos principales del EDA:**
- **Problemas de Integridad:** 8% de registros duplicados que requirieron limpieza inmediata
- **Corrección de Tipos:** Variables de gasto (Mnt*) e Income almacenadas como strings
- **Valores Atípicos:** Valores negativos en MntRegularProds, alta cantidad de outliers en variables Response y AcceptedCamp
- **Reconstrucción de Variables:** Variables categóricas requirieron recodificación para mejor análisis

### 2️⃣ **Procesamiento de datos**
- Reconstrucción de variables categóricas
- Tratamiento de valores inválidos
- Validación final y controles de calidad

### 3️⃣ **Dashboard interactivo (Power BI)**

**Componentes del dashboard:**

**Página 1 - Dashboard:**
- 📌 6 Tarjetas KPI (métricas clave)
- 🎚️ 3 Segmentadores interactivos (filtros)
- 📊 Gráfico de barras (análisis por categoría)
- 🍩 Gráfico de donut (distribución)
- 📈 Gráfico de dispersión (análisis de correlación)
- 🗺️ Treemap (datos jerárquicos)

**Página 2 - Informe:**
- Resumen ejecutivo con insights clave
- Narrativa visual para stakeholders

**Variables clave analizadas:**
- **Demográficas:** Education, Marital_Status, Perfil familiar
- **Comportamiento de compra:** dulces, frutas, carnes, productos de oro/lujo
- **Métricas financieras:** Income, MntTotal
- **Segmentación de clientes:** Perfiles personalizados basados en patrones de comportamiento

---

## 💡 Insights principales

1. **Segmentación de clientes:** Se identificaron perfiles distintivos de clientes basados en patrones de gasto y demografía
2. **Preferencias de Productos:** Surgieron preferencias claras entre diferentes segmentos de clientes
3. **Correlación con ingresos:** Relación fuerte entre niveles de ingreso y compra de productos de lujo
4. **Calidad de datos:** Se implementó un pipeline robusto de limpieza mejorando la confiabilidad del dataset en 8%

---

## 📊 Previsualización


**Vista del dashboard:**       
![Dashboard](imagenes/dashboard.png)

**Reporte de insights:**       
![Insights](imagenes/informe.png)

---

## 📈 Habilidades demostradas

- ✅ **Limpieza y preprocesamiento de datos:** Manejo de duplicados, outliers, conversión de tipos
- ✅ **Análisis exploratorio de datos:** Análisis estadístico e identificación de patrones
- ✅ **Visualización de datos:** Python (matplotlib/seaborn) + Power BI
- ✅ **Business intelligence:** Diseño de dashboards para comunicación con stakeholders
- ✅ **Analítica de clientes:** Segmentación y análisis de comportamiento
- ✅ **DAX:** Medidas calculadas y KPIs en Power BI

---

## 🎓 Contexto académico

**Bootcamp:** Data Driven Decision Specialist  
**Módulo:** Data Visualization  
**Tipo de Proyecto:** Proyecto final de módulo     
**Fecha de finalización:** Enero 2026

---

## 📧 Contacto

**Jamilette Ramírez Marcillo**  
[LinkedIn](https://www.linkedin.com/in/jamilette-ramirez-marcillo) | [Email](mailto:jamilette.ramirezm@gmail.com) | [Portafolio](https://github.com/JamiletteRamirez)

---

## 📝 Licencia

Este proyecto es parte de un bootcamp académico. Siéntete libre de usarlo como referencia para propósitos de aprendizaje.

---

## 🙏 Agradecimientos

- Instructores y mentores del Bootcamp Data Driven Decision Specialist
- Compañeros del grupo por la colaboración

---

⭐ **Si este proyecto te resulta útil, considera darle una estrella!**
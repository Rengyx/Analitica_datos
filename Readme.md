# Instituto Tecnológico Metropolitano
**Departamento:** Sistemas  
**Carrera:** Ingeniería de Sistemas  
**Curso:** Análisis de Datos  
**Estudiante:** Juan Felipe Muñoz Rengifo  
**Semestre:** 2025-2  

---

# Fase 1: Exploración de bases de datos

---

## 📊 COCO Dataset (Common Objects in Context)

### 1. Fuente y Tipo de Datos
- **Fuente:** Creado por un consorcio de investigadores de Microsoft, Stanford y otras instituciones.  
- **Tipo de Datos:** Fuente primaria (los datos fueron recolectados y anotados por los propios autores con un fin específico de investigación).  

### 2. Características Básicas
- **Número de registros (imágenes):**
  - Entrenamiento (Train): ~118,000 imágenes  
  - Validación (Val): ~5,000 imágenes  
  - Test: ~40,000 imágenes (las anotaciones no son públicas)  
  - **Total:** ~163,000 imágenes  

- **Atributos (anotaciones):**
  - Detección de Objetos: *Bounding boxes* por objeto  
  - Segmentación: Máscaras a nivel de píxel  
  - Etiquetado: 80 categorías de objetos comunes (persona, coche, taza, etc.)  
  - Descripciones textuales: 5 *captions* por imagen  

- **Tamaño:** ~25 GB (imágenes + anotaciones).  

### 3. Nivel de Documentación y Aplicaciones
- **Documentación:** Excelente, disponible en [cocodataset.org](http://cocodataset.org).  
- **Aplicaciones:**
  - Detección de objetos  
  - Segmentación de instancias y semántica  
  - Generación de descripciones de imágenes (*Image Captioning*)  

---

## 📊 ImageNet

### 1. Fuente y Tipo de Datos
- **Fuente:** Imágenes recopiladas automáticamente desde Internet (ej. Flickr, motores de búsqueda).  
- **Tipo de Datos:** Secundaria (las imágenes no fueron capturadas por los autores, solo curadas y organizadas).  

### 2. Características Básicas
- **Número de registros (imágenes):**
  - Total: +14 millones  
  - Subconjunto ILSVRC: ~1.2 millones de imágenes en 1,000 categorías  

- **Atributos (anotaciones):**
  - Clasificación de imágenes según **WordNet** (+20,000 categorías)  
  - Subconjunto con *bounding boxes* (~500,000 imágenes)  

- **Tamaño:** Dataset completo >150 GB, ILSVRC ~150 GB.  

### 3. Nivel de Documentación y Aplicaciones
- **Documentación:** Buena, aunque más académica. Disponible en [image-net.org](http://image-net.org).  
- **Aplicaciones:**
  - Clasificación de imágenes (*benchmark* histórico del Deep Learning)  
  - Transfer Learning (modelos preentrenados: ResNet, VGG, etc.)  
  - Extracción de características (*Feature Extraction*)  

---

## 📊 Titanic

### 1. Fuente y Tipo de Datos
- **Fuente:** British Board of Trade (1912), adaptado y publicado posteriormente (ej. Kaggle).  
- **Tipo de Datos:** Secundaria.  

### 2. Características Básicas
- **Número de registros:**
  - Train: 891 pasajeros  
  - Test: 418 pasajeros  

- **Número de atributos:** 12 columnas (ej. Survived, Pclass, Sex, Age, Fare, Embarked, etc.)  
- **Tamaño:** ~60 KB.  

### 3. Nivel de Documentación y Aplicaciones
- **Documentación:** Muy completa, ampliamente trabajada en Kaggle y material educativo.  
- **Aplicaciones:**
  - Limpieza de datos (ej. imputación de Age, Cabin)  
  - Análisis exploratorio (outliers, correlaciones, distribuciones)  
  - Modelado predictivo (clasificación binaria: sobrevivió / no sobrevivió)  
  - Dataset didáctico en Machine Learning  

---

## 📊 House Prices (Ames Housing)

### 1. Fuente y Tipo de Datos
- **Fuente:** Ames Housing Dataset (Dean De Cock, Iowa State University).  
- **Tipo de Datos:** Primaria en su origen, secundaria en su distribución por Kaggle.  

### 2. Características Básicas
- **Número de registros:**
  - Train: 1,460 casas  
  - Test: 1,459 casas  

- **Número de atributos:** +80 variables (numéricas y categóricas) relacionadas con tamaño, calidad, ubicación y materiales.  
- **Tamaño:** ~500 KB.  

### 3. Nivel de Documentación y Aplicaciones
- **Documentación:** Buena, incluye *data dictionary* oficial.  
- **Aplicaciones:**
  - Limpieza de valores faltantes (ej. PoolQC, Fence, LotFrontage)  
  - EDA avanzado (correlaciones, multicolinealidad, categóricas vs numéricas)  
  - Modelado predictivo (regresión: `SalePrice`)  
  - Feature engineering (transformaciones, interacciones)  
  - Enseñanza de modelos de regresión y boosting  

---

# 📌 Conclusión
Se selecciona el dataset **House Prices** para el desarrollo del curso porque:  
- Presenta **muchos valores faltantes** que permiten practicar imputación.  
- Contiene **datos numéricos ricos** para histogramas, boxplots y análisis de distribuciones.  
- Ofrece **buenas variables categóricas** para codificación y análisis multivariado.  
- Posee **documentación completa**, lo que facilita su comprensión y uso en proyectos académicos.  

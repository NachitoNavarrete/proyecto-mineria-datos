# Proyecto Minería de Datos

Aplicación web desarrollada con **Python y Flask** para subir, validar, limpiar y analizar archivos CSV mediante árboles de decisión y reglas de asociación. Incluye visualizaciones interactivas y gestión de modelos entrenados.

## Tecnologías

- **Backend:** Python 3, Flask
- **Procesamiento de datos:** Pandas, NumPy
- **Machine Learning:** Scikit-learn
- **Visualización:** Matplotlib
- **Frontend:** HTML5, Jinja2, Bootstrap
- **Persistencia:** JSON

## Características principales

- Carga de archivos CSV desde el navegador.
- Validación de estructura y tipos de datos.
- Vista previa del conjunto de datos.
- Limpieza automática:
  - Eliminación de duplicados.
  - Tratamiento de valores nulos.
  - Identificación y manejo de valores atípicos.
  - Normalización o preparación de variables según sea necesario.
- Entrenamiento de árboles de decisión.
- Cálculo de métricas de clasificación.
- Visualización del modelo generado.
- Generación de reglas de asociación.
- Guardado, listado y eliminación de modelos.
- Generación de informes y dashboards.

## Vista general del proyecto

```text
Proyecto Minería de Datos/
├── app.py
├── requirements.txt.txt
├── README.md
├── Analisis/
│   ├── __init__.py
│   ├── algoritmos/
│   │   ├── arbol_decision.py
│   │   └── asociacion.py
│   ├── preprocesamiento/
│   │   └── limpieza.py
│   └── visualizacion/
│       └── dashboard.py
├── Data/
│   ├── Uploads/
│   │   └── Archivos CSV subidos
│   └── modelos.json
├── Web/
│   ├── Static/
│   │   ├── css/
│   │   └── js/
│   └── Templates/
│       ├── arbol/
│       │   ├── arbol.html
│       │   └── arbol_resultado.html
│       ├── asociacion/
│       │   └── asociacion.html
│       ├── dashboard/
│       │   └── dashboard.html
│       ├── datos/
│       │   ├── index.html
│       │   └── preview.html
│       ├── informes/
│       │   └── informe.html
│       ├── modelos/
│       │   └── modelos.html
│       └── base.html
```

## Flujo de funcionamiento

1. El usuario carga un archivo CSV.
2. La aplicación valida el archivo y muestra una vista previa.
3. El usuario selecciona las opciones de limpieza.
4. Los datos se transforman y preparan para el análisis.
5. Se entrena el modelo de minería seleccionado.
6. Se generan métricas, gráficos y resultados.
7. El modelo puede guardarse y consultarse posteriormente.

## Instalación

### Requisitos previos

- Python 3.10 o superior.
- Entorno virtual recomendado.
- Navegador web actualizado.

### Windows

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt.txt
python app.py
```

### Linux o macOS

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt.txt
python app.py
```

Una vez iniciado el servidor, accede a:

```text
http://127.0.0.1:5000
```

## Uso

1. Abre la aplicación en el navegador.
2. Sube un archivo CSV.
3. Revisa su estructura y los datos disponibles.
4. Ejecuta la limpieza automática.
5. Selecciona la variable objetivo y las variables predictoras.
6. Entrena el modelo de árbol de decisión.
7. Consulta las métricas y visualizaciones.
8. Guarda o elimina modelos desde la sección correspondiente.

## Resultados disponibles

- Vista previa del conjunto de datos.
- Conteo de valores nulos y duplicados.
- Estadísticas descriptivas.
- Matriz de entrenamiento y prueba.
- Métricas del modelo.
- Árbol de decisión generado.
- Reglas de asociación.
- Informes y dashboards.

## Archivos cargados

Los CSV subidos se almacenan en:

```text
Data/Uploads/
```

La información de los modelos guardados se mantiene en:

```text
Data/modelos.json
```

## Estado del proyecto

- [x] Carga y validación de CSV.
- [x] Vista previa de datos.
- [x] Limpieza automática de nulos.
- [x] Eliminación de registros duplicados.
- [x] Manejo de valores atípicos.
- [x] Entrenamiento de árboles de decisión.
- [x] Cálculo y presentación de métricas.
- [x] Visualización de resultados.
- [x] Reglas de asociación.
- [x] Gestión de modelos: guardar, listar y eliminar.
- [x] Dashboard e informes.

## Posibles mejoras futuras

- Autenticación de usuarios.
- Exportación de modelos y resultados.
- Comparación entre diferentes algoritmos.
- Optimización automática de hiperparámetros.
- Validación cruzada.
- Contenedorización con Docker.
- Compatibilidad con bases de datos.
- Pruebas automáticas y despliegue continuo.
- Procesamiento asincrónico para archivos grandes.

## Licencia

Pendiente de definir.

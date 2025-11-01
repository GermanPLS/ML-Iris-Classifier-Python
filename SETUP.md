# Configuración del Entorno

Siga estos pasos para configurar su entorno de desarrollo y ejecutar el proyecto.

## 1. Crear un Entorno Virtual

Es una buena práctica crear un entorno virtual para aislar las dependencias de su proyecto.

```bash
python3 -m venv venv
```

## 2. Activar el Entorno Virtual

### En macOS y Linux:

```bash
source venv/bin/activate
```

### En Windows:

```bash
.\venv\Scripts\activate
```

## 3. Instalar las Dependencias

Instale todas las librerías necesarias utilizando el archivo `requirements.txt`.

```bash
pip install -r requirements.txt
```

## 4. Iniciar Jupyter Notebook

Una vez que las dependencias estén instaladas, puede iniciar Jupyter Notebook.

```bash
jupyter notebook
```

Esto abrirá una nueva pestaña en su navegador web con el entorno de Jupyter. Desde allí, puede abrir y ejecutar el archivo `iris_classifier_argentina.ipynb`.

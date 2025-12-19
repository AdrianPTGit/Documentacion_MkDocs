## 1️⃣ Requisitos previos

> MkDocs está hecho en Python, así que necesitas:

- Python 3.8 o superior

- pip (normalmente viene con Python)

- Comprueba que lo tienes instalado:

```bash
python --version
pip --version
```

## 2️⃣ Instalar MkDocs

- Instálalo de forma global o en un entorno virtual:
```bash
pip install mkdocs
```

- Comprueba la instalación:

```bash
mkdocs --version
```

## 3️⃣ Crear un nuevo proyecto MkDocs

- Sitúate en la carpeta donde quieras crear el proyecto y ejecuta:

```bash
mkdocs new mi_documentacion
```

> Esto crea la estructura básica:

```text
mi_documentacion/
├── docs/
│   └── index.md
└── mkdocs.yml
```

##  4️⃣ Estructura del proyecto
- 📁 docs/

> Aquí van todos los archivos Markdown (.md):

```text

docs/
├── index.md
├── instalacion.md
├── uso.md
└── api.md

```

### 📄 `mkdocs.yml`

Archivo de configuración principal.

Ejemplo básico:

```yaml
site_name: Mi Documentación
site_description: Documentación del proyecto
theme:
  name: mkdocs

```

## 5️⃣ Ejecutar el servidor local

Desde la carpeta del proyecto:

```bash
mkdocs serve
```
Abre en el navegador:

```bash
http://127.0.0.1:8000
```
> Cada vez que guardes un `.md`, la página se actualiza sola 🔄
## 6️⃣ Añadir navegación

- Edita mkdocs.yml:
```yaml
site_name: Mi Documentación

nav:
  - Inicio: index.md
  - Instalación: instalacion.md
  - Uso: uso.md
  - API: api.md

theme:
  name: mkdocs
```
## 7️⃣ Usar un tema moderno (recomendado)

El más popular es Material for MkDocs:

```bash
pip install mkdocs-material

```
- Configura el tema:
```yaml
site_name: Mi Documentación

theme:
  name: material
  language: es

```
## 8️⃣ Generar la documentación final (HTML)

- Para crear la web estática:

```bash
mkdocs build
```

- Se genera la carpeta:

```bash
site/

```

## 9️⃣ Despliegue rápido en GitHub Pages

```bash
mkdocs gh-deploy
```
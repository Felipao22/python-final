# Hoy vamos a hacer actividad en Python en un día como programadores:

## En este caso vamos a hacer lo que hace PyCharm por nosotros, ahora podemos hacer esto, si quieres saber más, investiga utilizando el tutor de IA, para que crezcas en tus conocimientos del entorno virtual de Python.

---

### 1. Abrir la terminal de Git Bash o terminal en Linux, debe ser como administrador en Window

### 2. Creamos una carpeta o directorio:

```bash
mkdir python-final
```

### 3. Entramos en ella:

```bash
cd python-final
```

### 4. Iniciamos el repositorio:

```bash
git init
```

### 5. Creamos un archivo:

```bash
touch finales.py
```

### 6. Abrimos VSC:

```bash
code .
```

### 7. En terminal ingresamos el comando para saber la versión de Python que tenemos instalada:

```bash
python -V
```

```bash
python3 -V
```

### 8. Creamos el entorno virtual en Python:

```bash
python3 -m venv venv #Creamos el entorno virtual
```

### 9. Activamos el entorno virtual:

```bash
source venv/bin/activate #Activamos el entorno virtual en Linux
```

```bash
venv/scripts/activate #En windows
```

### 10. Hacemos actualización del pip de Python

```bash
python3 -m pip install --upgrade pip #Actualizamos el pip
```

### 11. Investigar ¿Qué es el pip y porque lo actualizamos?

Pip (acrónimo de _Pip Installs Packages_) es el gestor de paquetes oficial de Python. Su función principal es automatizar la búsqueda, descarga, instalación y actualización de bibliotecas de código de terceros que no vienen incluidas de forma nativa en la instalación estándar de Python.

La herramienta funciona mediante la línea de comandos y se conecta directamente a PyPI (_Python Package Index_), el repositorio central que alberga cientos de miles de módulos creados por la comunidad global de programadores. Gracias a Pip, un desarrollador puede integrar soluciones complejas (como herramientas de análisis de datos, desarrollo web o inteligencia artificial) en su propio proyecto utilizando comandos muy sencillos de una sola línea.

Además de la instalación básica, Pip es fundamental para la gestión de dependencias, lo que significa que si una librería necesita de otras para funcionar correctamente, Pip las detecta y las instala de forma automática, garantizando la compatibilidad del software.

Actualizamos Pip para obtener mejoras de rendimiento, correcciones de errores, nuevas funcionalidades y una mejor compatibilidad con los paquetes más recientes disponibles en PyPI.

### 12. Hacer al primer commit de este trabajo y unirlo al repositorio remoto.

### 13. Enviar el enlace del repositorio remoto donde tiene que tener un README.md con todos los detalles de lo que les fui mostrando en comandos, y las respuesta del punto 11 de más arriba.

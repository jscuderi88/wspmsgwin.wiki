Welcome to the wspmsgwin wiki!

Luego de clonar un repositorio o hacer un pull:

# Creación de entorno .venv:

#Crear entorno<br>

- python -m venv .venv

#Activar entorno<br>

- .\\.venv\Scripts\Activate.ps1

#Instalar dependencias<br>

- pip install -r requirements.txt


# # Compilación con pyinstaller

- pyinstaller tu_script.py

Esto creará una carpeta llamada dist donde encontrarás tu archivo ejecutable.

Opciones útiles: PyInstaller tiene algunas opciones que pueden ser útiles al compilar:

Un solo archivo ejecutable: Si quieres que PyInstaller cree un único archivo .exe (en lugar de varios archivos y carpetas), usa la opción --onefile:

- pyinstaller --onefile tu_script.py

Ventana sin consola: Si tu programa es una aplicación gráfica (GUI) y no necesita consola, usa la opción --noconsole para ocultar la ventana de la terminal:

- pyinstaller --onefile --noconsole tu_script.py

Una vez que el proceso termine, encontrarás tu ejecutable en la carpeta dist. Simplemente copia ese archivo .exe a otra máquina y ejecuta el programa sin necesidad de instalar Python.

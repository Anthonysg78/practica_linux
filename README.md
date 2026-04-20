1. Titulo
Administración de Procesos y Automatización de Archivos mediante la Interfaz de Línea de Comandos (CLI).

2. Tiempo de duración
60 minutos.

3. Fundamentos:
La interfaz de línea de comandos (CLI) es el método de interacción más potente entre un usuario y el sistema operativo. En el contexto de la administración de servidores, la CLI permite una comunicación directa con el Shell, que actúa como intérprete de comandos enviando instrucciones al Kernel. A diferencia de las interfaces gráficas, la CLI consume menos recursos y permite la ejecución de tareas masivas de forma casi instantánea.

Un concepto clave en esta práctica es el Redireccionamiento de Flujo. Los sistemas operativos tipo Unix, como Linux, manejan tres canales estándar: entrada (stdin), salida (stdout) y error (stderr). El operador > permite redirigir la salida estándar hacia un archivo físico, sobrescribiendo su contenido previo. Por otro lado, el operador >> es fundamental para el manejo de logs y registros, ya que permite anexar información al final de un archivo sin destruir los datos existentes.

La gestión jerárquica de archivos es otro pilar fundamental. Organizar directorios mediante comandos como mkdir -p permite crear rutas complejas de manera segura. En ingeniería, la manipulación de archivos (copiar con cp, mover con mv y eliminar con rm) debe realizarse con precisión, ya que un comando mal ejecutado puede afectar la estabilidad del sistema. Finalmente, el uso de comandos de auditoría como history garantiza la trazabilidad del trabajo realizado, permitiendo a otros administradores auditar las configuraciones aplicadas en un entorno de producción.

4. Conocimientos previos.
Comandos básicos de navegación (cd, ls).

Manejo de terminal Git Bash.

Redireccionamiento de flujos de datos.

5. Objetivos a alcanzar
Implementar una estructura jerárquica de directorios funcional.

Manipular archivos de texto mediante comandos de edición rápida.

Generar un reporte técnico mediante la exportación del historial de comandos.

6. Equipo necesario:
Computador con Windows 11.

Git Bash (MINGW64).

Cuenta en GitHub.

7. Material de apoyo.
Guía de la asignatura: Práctica No. 1.

Cheat sheet de comandos Linux.

8. Procedimiento
Paso 1: Creación de directorios documentos, imagenes y scripts con mkdir -p.

Paso 2: Generación del archivo notas.txt con contenido técnico usando echo >.

Paso 3: Gestión de archivos: copia a scripts y movimiento a imagenes.

Paso 4: Creación de resumen.txt y uso del operador >> para anexar registros.

Paso 5: Limpieza del entorno (rm/rmdir) y generación del historial final con history.



9. Resultados esperados:
Se obtuvo un repositorio organizado con toda la evidencia de la práctica, demostrando el dominio de la Shell para tareas de administración.

10. Bibliografía
Shotts, W. (2019). The Linux Command Line. No Starch Press.

Sobell, M. G. (2015). A Practical Guide to Linux Commands. Prentice Hall.
# Sistema de Administración de Citas
## Acerca de
Este proyecto es una aplicación de escritorio desarrollada en Java que permite la gestión de citas médicas en un consultorio. Ofrece funcionalidades para dar de alta doctores y pacientes, crear citas y relacionarlas con un doctor y un paciente específicos. Además, cuenta con un sistema de control de acceso mediante administradores.
# Guías
## Configurar el entorno de desarrollo
Requisitos previos

* Java Development Kit (JDK) 11 o superior
* MySQL Server
* Conector JDBC para MySQL
* Entorno de Desarrollo Integrado (IDE) como IntelliJ IDEA, Eclipse o NetBeans
* Sistema de Control de Versiones Git

Instalación y configuración

### Java Development Kit (JDK)

Descargue e instale el JDK desde el sitio oficial de Oracle: https://www.oracle.com/java/technologies/javase-jdk11-downloads.html
Configure la variable de entorno JAVA_HOME para apuntar al directorio de instalación del JDK.


### MySQL Server

* Descargue e instale MySQL Server desde el sitio oficial: https://dev.mysql.com/downloads/mysql/
* Durante la instalación, configure una contraseña de root para acceder al servidor MySQL.


### Conector JDBC para MySQL

* Descargue el conector JDBC para MySQL desde el sitio oficial: https://dev.mysql.com/downloads/connector/j/
* Coloque el archivo JAR del conector en el directorio de bibliotecas del proyecto.


### Entorno de Desarrollo Integrado (IDE)

* Descargue e instale su IDE preferido (IntelliJ IDEA, Eclipse o NetBeans).
* Configure el IDE para trabajar con Java y el sistema de control de versiones Git.


### Sistema de Control de Versiones Git

* Descargue e instale Git desde el sitio oficial: https://git-scm.com/downloads



## Ejecutar el programa

1. Clonar el repositorio desde GitHub:
`git clone https://github.com/camm53/Evidencia_java.git`


2. Importar el proyecto en tu IDE.
3. Configurar la conexión a la base de datos MySQL:

* Crea una nueva base de datos en MySQL.
* Actualiza las credenciales de conexión en el archivo DatabaseManager.java con los detalles de tu base de datos.


4. Compilar y ejecutar el programa desde el IDE o la línea de comandos:

* En el IDE, busca la clase ClinicaApp y ejecútala.
* En la línea de comandos, navega al directorio del proyecto y ejecuta:
`javac *.java`
`java ClinicaApp`


## Crear un archivo JAR ejecutable
Un archivo JAR (Java Archive) es un paquete de archivos comprimidos que contiene todo el código fuente, las bibliotecas y los recursos necesarios para ejecutar una aplicación Java.

1. Compila todos los archivos .java del proyecto:
`javac *.java`

2. Crea un archivo manifest.txt con el siguiente contenido:
`Main-Class: ClinicaApp`

3. Crea el archivo JAR ejecutable:
`jar cvfm ClinicaApp.jar manifest.txt *.class`

4. Ejecuta el archivo JAR:
`java -jar ClinicaApp.jar`


## Estructura del proyecto

* src/: Contiene todos los archivos fuente Java.
* README.md: Archivo de documentación general del proyecto.

## Paquetes y clases principales

* ClinicaApp: Clase principal que contiene el método main y maneja la lógica principal del programa.
* DatabaseManager: Maneja la conexión a la base de datos MySQL y la creación de la base de datos y las tablas necesarias.
* AdminManager: Maneja las operaciones CRUD relacionadas con los administradores del sistema.
* CitaManager: Maneja las operaciones CRUD relacionadas con las citas médicas.
* PacienteManager: Maneja las operaciones CRUD relacionadas con los pacientes.
* DoctorManager: Maneja las operaciones CRUD relacionadas con los doctores.

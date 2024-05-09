# Sistema de Administración de Citas
## Acerca de
La aplicación “ClinicaApp” tiene como propósito principal facilitar la gestión de una clínica médica. Con ella, los usuarios pueden realizar diversas operaciones relacionadas con pacientes, doctores, citas y administradores de manera eficiente y organizada.
Funciona como un sistema integral que permite:
* Registrar nuevos pacientes en la base de datos, incluyendo su nombre, edad y dirección.
* Registrar nuevos doctores, indicando su nombre y especialidad.
* Programar citas entre pacientes y doctores, especificando la fecha y hora.
* Administrar usuarios con privilegios de administrador, lo que incluye la creación, lectura, actualización y eliminación de registros.

En resumen, “ClinicaApp” ofrece una solución completa para la gestión de una clínica médica, permitiendo a los usuarios llevar un control detallado de los pacientes, doctores, citas y administradores, contribuyendo así a una administración más efectiva y eficiente de la clínica.


## Diagrama de flujo:

![diagrama de flujo java evidencia](https://github.com/camm53/Evidencia_java/assets/117491792/37d47c5e-28e0-4beb-97de-346c2311cc2a)


Descripción cada una de las clases incluidas, su propósito y descripción de sus métodos y variables


### ClinicaApp
* Propósito: Esta es la clase principal que contiene el método main y maneja la lógica principal del programa.
* Variables:
  * conn: Objeto Connection para la conexión a la base de datos MySQL.
  * stmt: Objeto Statement para ejecutar consultas SQL.
  * scanner: Objeto Scanner para leer la entrada del usuario.
* Métodos:
  * main(String[] args): Método principal que se ejecuta al iniciar el programa. Establece la conexión con la base de datos, crea la base de datos y las tablas si no existen, inicia la sesión del administrador y muestra el menú principal.
  * displayMenu(): Imprime el menú principal con las opciones disponibles.
### CitaManager
* Propósito: Esta clase maneja las operaciones CRUD (Crear, Leer, Actualizar, Eliminar) relacionadas con las citas médicas.
* Variables:
  * scanner: Objeto Scanner para leer la entrada del usuario.
* Métodos:
  * createCita(): Permite al usuario crear una nueva cita ingresando los IDs del paciente y del doctor, la fecha y la hora.
  * readCitas(): Muestra todas las citas existentes en la base de datos, incluyendo información del paciente y del doctor.
  * updateCita(): Permite al usuario actualizar una cita existente ingresando su ID y los nuevos datos (ID del paciente, ID del doctor, fecha y hora).
  * deleteCita(): Permite al usuario eliminar una cita existente ingresando su ID.
### DatabaseManager
* Propósito: Esta clase maneja la conexión a la base de datos MySQL y la creación de la base de datos y las tablas necesarias.
* Variables:
  * DB_URL: URL de la base de datos MySQL.
  * DB_NAME: Nombre de la base de datos.
  * conn: Objeto Connection para la conexión a la base de datos MySQL.
  * stmt: Objeto Statement para ejecutar consultas SQL.
* Métodos:
  * connectToDatabase(): Establece la conexión con la base de datos MySQL.
  * checkDatabaseExists(): Verifica si la base de datos especificada existe.
  * createDatabaseAndTables(boolean existe): Crea la base de datos y las tablas necesarias si no existen. Además, inserta datos predeterminados si la base de datos está vacía.
  * closeResources(): Cierra los recursos (conexión y objetos Statement) utilizados.
### AdminManager
* Propósito: Esta clase maneja las operaciones CRUD relacionadas con los administradores del sistema.
* Variables:
  * scanner: Objeto Scanner para leer la entrada del usuario.
* Métodos:
  * loginAdmin(): Permite al usuario iniciar sesión como administrador ingresando un nombre de usuario y contraseña válidos.
  * createAdmin(): Permite al usuario crear un nuevo administrador ingresando un nombre de usuario y una contraseña.
  * readAdmins(): Muestra todos los administradores existentes en la base de datos.
  * updateAdmin(): Permite al usuario actualizar un administrador existente ingresando su ID y los nuevos datos (nombre de usuario y contraseña).
  * deleteAdmin(): Permite al usuario eliminar un administrador existente ingresando su ID.
### DoctorManager
* Propósito: Esta clase maneja las operaciones CRUD relacionadas con los doctores del sistema.
* Variables:
  * scanner: Objeto Scanner para leer la entrada del usuario.
* Métodos:
  * createDoctor(): Permite al usuario crear un nuevo doctor ingresando su nombre y especialidad.
  * readDoctores(): Muestra todos los doctores existentes en la base de datos.
  * updateDoctor(): Permite al usuario actualizar un doctor existente ingresando su ID y los nuevos datos (nombre y especialidad).
  * deleteDoctor(): Permite al usuario eliminar un doctor existente ingresando su ID. Además, elimina todas las citas asociadas a ese doctor.
### PacienteManager
* Propósito: Esta clase maneja las operaciones CRUD relacionadas con los pacientes del sistema.
* Variables:
  * scanner: Objeto Scanner para leer la entrada del usuario.
* Métodos:
  * createPaciente(): Permite al usuario crear un nuevo paciente ingresando su nombre, edad y dirección.
  * readPacientes(): Muestra todos los pacientes existentes en la base de datos.
  * updatePaciente(): Permite al usuario actualizar un paciente existente ingresando su ID y los nuevos datos (nombre, edad y dirección).
  * deletePaciente(): Permite al usuario eliminar un paciente existente ingresando su ID. Además, elimina todas las citas asociadas a ese paciente.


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

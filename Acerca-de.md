**** Acerca de - Explicación breve de la aplicación. ****

El programa creado simulará un sistema de administración de citas para un consultorio clínico. 
La funcionalidades del programa son:
* Dar de alta doctores.
* Dar de alta pacientes.
* Crear una cita con fecha y hora.
* Relacionar una cita con un doctor y un paciente.
* Tener control de acceso mediante administradores, esto es, solo ciertos usuarios podrán acceder al sistema mediante un identificador y una contraseña.

**** Proyecto -  Diagrama de flujo y explicación. ****
* Link de diagrama de flujo: 
https://www.canva.com/design/DAF9WpAyS1s/Xc14s33cyVXtbJVESgaS5g/edit

Descripción de  cada una de las clases incluidas en el programa:

* SistemaCitas: Esta clase representa el sistema en sí y contiene la listas de doctores, pacientes y citas. Cuenta con métodos para el inicio de sesión, agregar doctores, agregar pacientes y crear citas.
* Doctor: Esta clase representa la alta de un doctor con atributos como id, nombre y especialidad, y cuenta con métodos para obtener estos atributos mencionados.
* Paciente: Esta clase representa el alta de un paciente con atributos como id y nombre, y cuenta con métodos para obtener estos atributos mencionados.
* Cita: Esta clase representa la creación de una cita con atributos como id, fecha y hora, motivo, y relaciona a un doctor y un paciente. Cuenta con  métodos para obtenerlos atributos mencionados.


****Guías: pasos para configurar, ejecutar el programa, y crea un JAR ejecutable desde el código almacenado en el repositorio.****

Como configurar y ejecutar el programa:
*  Descarga el FAT JAR desde el repositorio de GitHub.
* Decide la ubicación del FAT JAR.
* Asegúrate de tener instalada una versión compatible de Java en tu sistema para poder ejecutar el programa.
* Ejecuta el JAR.

Pasos para crear un JAR ejecutable desde el código almacenado en el repositorio:
* Clona el repositorio: Utiliza el comando git clone para clonar el repositorio en tu máquina local.
* Compilar el código fuente.
* Después de compilar el código, se generará un archivo JAR en el directorio target.
* Empaqueta el archivo  en un JAR ejecutable.
* Agrega las dependencias externas.

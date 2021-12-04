Welcome to the consultorio_clinico wiki!

ACERCA DE

El producto es un sistema de administración de citas para un consultorio médico, el cual cuenta con las siguientes funcionalidades principales:
1. Dar de alta doctores: Permitirá agregar doctores en el sistema y guardarlos con sus datos principales.
2. Dar de alta pacientes: Permitirá agregar pacientes al sistema y guardarlos con sus datos principales.
3. Crear citas: Permitirá agregar citas al sistema y guardarlos con sus datos principales. Se relacionará una cita con un paciente y un médico previamente guardado.

El programa cuenta con un control de acceso para permitir que solo ciertos autorizados usuarios accedan al sistema.
La información guardada será almacenada n archivos de texto con formato CSV que se crearán de manera automática en caso de no existir en la ubicación predeterminada.

PROYECTO
Se muestra el flujo principal del programa:

![Diagrama de flujo proyecto](https://utmedu-my.sharepoint.com/:i:/g/personal/al02915568_tecmilenio_mx/ESXsxMwmtlhJlqC8frgtp3MBcrZBiNmeErDJHSxr3MUBFg?e=0YbLWI)

Clases del proyecto:
- Main: En esta clase se hará la conexión entre las clases existentes para llamar a los métodos dentro de ellas y realizar la funcionalidad del programa. 
Primero se validará el usuario y la contraseña, seguido de esto se llama al método showMenu donde se muestran las opciones del menú principal y se retorna la opción seleccionada por el usuario. También contiene la ejecución de las opciones del menú mediante casos.

- Paciente: La clase paciente tiene el objetivo de ser la que representa a los datos de los pacientes en el sistema, tiene los atributos pacId (identificador del paciente) y pacNombre (nombre del paciente). Contiene los getterrs (obtener información del los atributos de la clase) y setters (guardar datos de los atributos en la clase).

- Cita: La clase paciente tiene el objetivo de ser la que representa a los datos de las citas en el sistema, tiene los atributos citaId (identificador de la cita), citaFecha (fecha de la cita), citaHora (hora de la cita), citaPacienteID (id de paciente con quien se relacionará la cita), citaDoctorID (id de doctor con quien se relacionará la cita, citaMotivo (descripción del motivo de la cita). Contiene los getterrs (obtener información del los atributos de la clase) y setters (guardar datos de los atributos en la clase).

- Doctores: La clase paciente tiene el objetivo de ser la que representa a los datos de los doctores en el sistema, tiene los atributos docId (identificador del doctor), docNombre (nombre del doctor) y docEspecialidad (especialidad del dosctor). Contiene los getterrs (obtener información del los atributos de la clase) y setters (guardar datos de los atributos en la clase).

- Loader: El propósito de esta clase es cargar y guardar en los archivos predeterminados la información de pacientes, citas, doctores o usuarios proporcionada. Contiene los métodos para abrir y cerrar los documentos de texto, así como métodos para verificar su existencia y reemplazar los que no existen, además realiza la lectura de estos archivos para que se encuentren disponibles en el sistema.


GUÍAS
 - El programa que se encuentra aquí se debe de desacargar en un lugar que no sea de fácil manipulación por el usuario común.
  - Los archivos csv deben estar guardados en la carpeta src/db.
  - Para la ejecución del programa se debe tener el ambiente de Java instalado.
  - Se debe agregar inicialmente los usuarios y contraseñas para acceso al archivo src/db/usuarios.csv
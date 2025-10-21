📨 README.md — Proyecto MOVI-EXPRESS

1. Descripción general

En este proyecto desarrollamos un sistema de cotización de envíos llamado MOVI-EXPRESS, implementado en Java.
El programa permite al usuario calcular el costo y el tiempo estimado de transporte de una carga utilizando diferentes tipos de vehículos, tanto terrestres como aéreos.

Diseñamos una estructura orientada a objetos donde utilizamos herencia, clases abstractas, métodos concretos y manejo de archivos para registrar las cotizaciones generadas.

2. Objetivo

Nuestro objetivo fue simular un sistema de gestión de envíos que permita:

Cotizar transportes según distancia y peso.

Mostrar diferentes medios de transporte con sus respectivos costos.

Validar la capacidad de carga de cada vehículo.

Guardar y consultar un historial de cotizaciones previas.

Con esto buscamos aplicar los principios de Programación Orientada a Objetos (POO), el uso de colecciones, y el manejo de entradas/salidas de archivos en Java.

3. Estructura del proyecto

El proyecto pertenece al paquete envios y contiene las siguientes clases principales:

Descripción de Clases
Vehiculo	Clase abstracta base que define atributos y métodos comunes para todos los vehículos.
Terrestre	Clase abstracta hija de Vehiculo que representa vehículos terrestres.
Aereo	Clase abstracta hija de Vehiculo para los vehículos aéreos.
Auto, Moto, Camion, Dron	Clases concretas que heredan de Terrestre o Aereo. Cada una implementa su propio costo y tiempo.
Menu	Clase principal que gestiona el flujo del programa, muestra opciones al usuario y maneja el registro en archivo.

4. Funcionamiento general

Inicio del programa:
Mostramos un menú principal con tres opciones:

1. Cotizar envío
2. Ver historial de cotizaciones
3. Salir


Cotización:

Solicitamos al usuario su nombre, la distancia (en km) y el peso de la carga (en kg).
Luego mostramos una tabla con los vehículos disponibles, indicando:

Capacidad máxima

Costo estimado

Tiempo estimado

Selección y validación:
El usuario elige el número del vehículo.
El sistema valida si la carga no supera la capacidad del vehículo y, si es válida, muestra un informe de envío y guarda la información en un archivo de texto.

Historial:
Al seleccionar la opción 2, leemos y mostramos el contenido del archivo cotizaciones.txt con todas las cotizaciones registradas.

5. Manejo de archivos

Implementamos la escritura y lectura mediante:

FileWriter y BufferedReader para el archivo cotizaciones.txt.

Guardamos fecha, hora, usuario, vehículo, distancia, carga, costo y tiempo estimado.

Cada registro se almacena con un formato legible y se agrega sin eliminar los anteriores.

6. Validaciones

Usamos un método leerNumero() con try-catch para manejar entradas inválidas y evitar errores por formato.

Verificamos que la carga no exceda la capacidad máxima del vehículo antes de registrar la cotización.

Validamos las opciones del menú y los números de vehículo seleccionados.

7. Principios aplicados

Durante el desarrollo aplicamos los siguientes conceptos de POO:

Herencia: para compartir atributos y métodos entre vehículos.

Polimorfismo: al sobrescribir los métodos calcularCosto() y calcularTiempo() en cada clase hija.

Encapsulamiento: mediante el uso de getters y setters.

Abstracción: a través de las clases abstractas Vehiculo, Terrestre y Aereo.

8. Ejemplo de uso

<img width="401" height="321" alt="image" src="https://github.com/user-attachments/assets/b74391b4-f851-4e0c-9d03-610a235f8ab9" />



El programa mostrará:

<img width="766" height="286" alt="image" src="https://github.com/user-attachments/assets/fdadc47c-c975-4d11-994d-d8c0d2cb9fe0" />


Luego el usuario elige un número de vehículo para confirmar y el sistema guarda la cotización.

9. Archivo generado

Ejemplo de una entrada en cotizaciones.txt:

<img width="443" height="320" alt="image" src="https://github.com/user-attachments/assets/0fc5b9d8-24dc-4528-a085-e1cebf4c1ae1" />


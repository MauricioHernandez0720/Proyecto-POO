# Proyecto-POO
# 🧾 Sistema de Cotizaciones en Java

Este proyecto es una aplicación de consola desarrollada en **Java** que permite al usuario **ingresar datos de productos o servicios**, generar una **cotización detallada**, y guardar la información en un archivo de texto llamado `cotizaciones.txt`.

---

## 🚀 Características principales

- ✅ Ingreso de datos por parte del usuario (nombre, producto, cantidad, precio, etc.).
- 💰 Cálculo automático del valor total de la cotización.
- 📋 Muestra de la cotización completa antes de confirmar.
- 💾 Almacenamiento de la cotización en un archivo de texto (`cotizaciones.txt`).
- 🧭 Menú principal desde el cual se accede a todas las opciones del programa.

---

## 🧩 Estructura del proyecto

| Archivo | Descripción |
|----------|--------------|
| `Menu.java` | Clase principal. Muestra el menú y gestiona las opciones del usuario. |
| `Cotizacion.java` | Contiene la lógica de cálculo de cotizaciones. |
| `Archivo.java` | Maneja la lectura y escritura del archivo `cotizaciones.txt`. |

---

## ⚙️ Requisitos

- **Java JDK 8** o superior  
- Un entorno de desarrollo (por ejemplo: **NetBeans**, **IntelliJ IDEA**, o **VS Code** con extensión de Java)
- Consola de comandos o terminal para ejecutar el programa

---

## ▶️ Instrucciones de ejecución

### Opción 1: Desde un entorno (como NetBeans o IntelliJ)

1. Abre el proyecto en tu entorno.
2. Compila y ejecuta la clase `Menu.java`.
3. Sigue las instrucciones en pantalla para ingresar los datos y generar una cotización.

### Opción 2: Desde la consola

1. Abre una terminal en la carpeta del proyecto.
2. Compila las clases:
   ```bash
   javac Menu.java

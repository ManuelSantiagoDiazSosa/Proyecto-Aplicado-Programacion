[![Abrir en Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ManuelSantiagoDiazSosa/Proyecto-Aplicado-Programacion/blob/main/Proyecto_Aplicado.ipynb)

Sistema Automatizado de Gestión de Inventario y Seguridad Quimica para Laboratorios

1. **Descripción del proyecto**

El Sistema Automatizado de Gestión de Inventario y Seguridad Quimica para Laboratorios es un programa desarrollado en Python que permite administrar y consultar información sobre diferentes reactivos químicos. Su propósito es facilitar el control de las cantidades disponibles, las fechas de vencimiento y la información relacionada con los peligros de cada sustancia según el Sistema Globalmente Armonizado (SGA).

El programa fue desarrollado utilizando Google Colab y Google Drive, permitiendo almacenar automáticamente la información para conservar los cambios realizados durante su utilización.

2. **Objetivo**

Desarrollar una herramienta que facilite la gestión de inventarios químicos, permitiendo registrar, consultar, modificar y eliminar reactivos, además de controlar sus cantidades disponibles y consultar información básica sobre sus peligros.

3. **Tecnologías utilizadas**

Python: lenguaje de programación utilizado para desarrollar el sistema.

Google Colab: entorno utilizado para escribir y ejecutar el código.

Google Drive: servicio utilizado para almacenar los datos del inventario.

JSON: formato utilizado para guardar y recuperar la información.

Librerías utilizadas:

json: permite guardar y cargar los datos.

os: permite comprobar si existe el archivo del inventario.

datetime: permite validar las fechas de vencimiento.

google.colab.drive: permite conectar Google Drive con Colab.

4. **Funcionalidades principales**

El sistema cuenta con las siguientes opciones:

Registrar reactivos: permite agregar nuevos productos químicos indicando su número CAS, nombre, fórmula, cantidad disponible, unidad de medida, stock mínimo y fecha de vencimiento.

Consultar y filtrar reactivos: permite visualizar el inventario completo o buscar sustancias según diferentes criterios, como nombre, número CAS, clasificación SGA y fecha de vencimiento.

Registrar consumo: permite indicar la cantidad utilizada de un reactivo y actualizar automáticamente su disponibilidad en el inventario.

Eliminar reactivos: permite retirar sustancias del inventario mediante su número CAS.

Administrar la base SGA: permite agregar nuevos compuestos o editar la información de los que ya se encuentran registrados.

Consultar información SGA: permite consultar la información de seguridad de un compuesto mediante su número CAS.

5.** Estructura del programa**

El código está organizado mediante diferentes funciones que permiten dividir las tareas del sistema:

guardar_datos(): almacena la información en el archivo JSON.

cargar_datos(): recupera los datos guardados o crea un inventario inicial.

buscar_sga(): busca información de un compuesto en la base SGA.

agregar_sga(): agrega o modifica información de la base SGA.

fecha_valida(): comprueba que las fechas tengan un formato válido.

registrar(): incorpora nuevos reactivos al inventario.

filtrar(): realiza búsquedas según los criterios seleccionados.

mostrar(): presenta la información de los reactivos.

gastar(): registra el consumo y actualiza las cantidades disponibles.

eliminar(): retira un reactivo del inventario.

menu(): permite interactuar con las diferentes opciones del programa.

6. **Instalación y ejecución**

El proyecto se ejecuta directamente desde Google Colab, por lo que no requiere instalar Python localmente.

Para utilizarlo se deben seguir estos pasos:

Ingresar a Google Colab.

Abrir el cuaderno de Google Colab correspondiente al proyecto.

Ejecutar las celdas del programa en orden.

Autorizar la conexión con Google Drive cuando el sistema lo solicite.

Una vez conectado, el programa cargará los datos existentes o creará un inventario inicial si es la primera ejecución.

Utilizar el menú principal para acceder a las diferentes funcionalidades.

7.** Almacenamiento de información**

El sistema utiliza un archivo JSON llamado inventario_quimico.json, ubicado en la carpeta principal de Google Drive:

MyDrive/inventario_quimico.json

En este archivo se almacenan dos elementos principales:

La base de datos de sustancias químicas y su información SGA.

El inventario con las cantidades disponibles, unidades de medida, stocks mínimos y fechas de vencimiento.

Los cambios se guardan automáticamente cuando se realizan operaciones que modifican la información. De esta manera, los datos pueden recuperarse en futuras ejecuciones del programa.

8. **Consideraciones**

Es necesario contar con una cuenta de Google para utilizar Google Colab y Google Drive.

Se debe autorizar el acceso a Google Drive para permitir el almacenamiento de información.

El archivo JSON debe conservarse en la ubicación indicada para recuperar los datos anteriores.

La información SGA incluida en el programa es de carácter informativo y debe complementarse con las fichas de datos de seguridad oficiales de cada sustancia.

9.** Autores**

Integrantes del proyecto:

Manuel Santiago Díaz Sosa 1030581664
Kevin Adrian burbano Bravo 1028865420

Proyecto académico: Sistema de Inventario y Seguridad Química.

Entorno de desarrollo: Google Colab.

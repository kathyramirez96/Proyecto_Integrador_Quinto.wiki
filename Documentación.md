# UNIVERSIDAD POLITÉCNICA SALESIANA

# INGENIERÍA EN CIENCIAS DE LA COMPUTACIÓN

# PROYECTO INTEGRADOR QUINTO NIVEL

# NACIMIENTOS Y DEFUNCIONES

![](https://photos.google.com/photo/AF1QipO9i1anKEhK8pvTdiEGZmBj4t2czfSJoO4rHNzc)

# INTEGRANTES:

# PIZARRO ANTHONY

# PONCE ANDRES

# RAMIREZ KATHERINE

# AÑO:

# 2020-2020

ÍNDICE

1. INTRODUCCIÓN……………………………………………………………………………………………………………3

1. OBJETIVOS……………………………………………………………………………………………………………………3

  1. GENERAL……………………………………………………………………………………………………………….3

  1. ESPECÍFICOS ………………………………………………………………………………………………………….3

5. FASE DE ELABORACIÓN ………………………………………………………………………………………………..6

5.1 DIAGRAMA DE CLASES……………………………………………………………………………………………6

5.2 DIAGRAMA DE CASOS DE USO……………………………………………………………………………….6

5.3 DIAGRAMA COMPONENTES………………………………………………………………………………….7

5.4 DIAGRAMA DESPLIEGUE………………………………………………………………………………….7

5.5 BASE DE DATOS ………………………………………………………………………………….7

REQUERIMIENTOS PENDENTES………………………………………………………………...8,9,10,11

**1 OBJETIVOS**

**OBJETIVO GENERAL**

Elaborar un sistema web que se conecte a una base de datos Postgres SQL y mediante el ingreso de los tipos de usuario gestionar o consultar la base de datos de nacimientos y defunciones, la obtención de datos para el sistema será desde la base de datos que enviara a reportes mediante un programa en eclipse y Servicios del año 2014 en el estado ecuatoriano.

**OBJETIVO ESPECÍFICO**

Se realizará el análisis de mujeres empleadas, hombres empleados, publicidad, alquiler de locales y edificios, remuneraciones y fondos de reserva a fin de establecer un marco de información necesaria que permita analizar la estructura del sector de hoteles, restaurantes y servicios facilitando su diagnóstico y planificación.

El administrador podrá gestionar y consultar usuarios, podrá habilitar e inhabilitar su ingreso o eliminarlos, también podrá gestionar la base de datos de hoteles, restaurantes y servicios.

**5. FASE DE ELABORACIÓN**

5.1 DIAGRAMA DE CLASES

5.2 DIAGRAMA DE CASOS DE USO

CASOS DE USO GENERAL

![](RackMultipart20200804-4-87m5kp_html_9a20647e0b7bf6eb.png)

DIAGRAMA DE COMPONENTES

![](RackMultipart20200804-4-87m5kp_html_7540d8938a7a7b18.png)

DIAGRAMA DE DESPLIEGUE

![](RackMultipart20200804-4-87m5kp_html_4bb971daea2c26b4.png)

5.5 BASE DE DATOS

**6 FASE CONSTRUCCIÓN**

En esta Fase se plantean los requerimientos del Sistema implementándolos en el mismo y se realizan algunos cambios.

6.1 REQUERIMIENTOS NO FUNCIONALES

![](RackMultipart20200804-4-87m5kp_html_40823e217f713161.png)

![](RackMultipart20200804-4-87m5kp_html_2834eb33e5009e24.png)

![](RackMultipart20200804-4-87m5kp_html_734a0bfb978ddbea.png)

![](RackMultipart20200804-4-87m5kp_html_cafde3cb8a095ff5.png) ![](RackMultipart20200804-4-87m5kp_html_64651512a4748701.png)

![](RackMultipart20200804-4-87m5kp_html_f24b3c5edc678b8c.png)

![](RackMultipart20200804-4-87m5kp_html_ff7b7364e13781f9.png)

**7 FASE DE TRANSICIÓN**

Durante esta fase de transición se busca garantizar que el producto este bien preparado para sí entrega al usuario. Es una fase que puede tener muchos cambios a la hora de la entrega

| **SegPrgm- 01** |
# Regreso de pagina
 |
| --- | --- |
|
# Descripción
 | Prueba de seguridad de finalización de sesiones. |
| **Precondición** | El usuario debe haber iniciado sesión en el programa. |
| **Secuencia**
# Normal
 | **Paso** | **Acción** |
| 1 | El usuario inicia sesión. |
| 2 | El usuario finaliza la sesión actual. |
| 4 | El usuario solicita al sistema regresar una página hacia atrás. |
| 5 | El sistema regresa a la página anterior con los datos del usuario. |
| **Postcondición** | El solicitante debe ser un usuario registrado. |
| **solución** | Se implemento la librería httpsessions para controlar la finalización de la sesión de un usuario |

| **SegPrgm- 02** |
# Conexión a base de datos
 |
| --- | --- |
|
# Descripción
 | Prueba de seguridad de conexión con BDD PostgreQSL |
| **Precondición** | Deben estar activos los servicios de la base de datos en el servidor. |
| **Secuencia**
# Normal
 | **Paso** | **Acción** |
| 1 | Se hace un ataque de diccionario para descifrar la clave de la base de datos. |
| 2 | Se logra ingresar con la clave 1234 |
| **Postcondición** | El solicitante debe ser un usuario registrado. |
| **solución** | Se implementa una contraseña de tipo robusta (Caracteres y números) |
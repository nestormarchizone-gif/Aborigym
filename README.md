# 🏋️ AboriGym – Sistema de Gestión de Gimnasio

Sistema de gestión integral para gimnasios, desarrollado en **Java**, utilizando **NetBeans** y **MariaDB** como sistema de administración de bases de datos.

El proyecto permite administrar las principales operaciones de un gimnasio mediante una interfaz gráfica de escritorio, facilitando el control de socios, entrenadores, clases, membresías, pases y asistencias.

## 🚀 Tecnologías utilizadas

- **Java:** lenguaje de programación.
- **Java Swing:** desarrollo de interfaces gráficas.
- **Apache NetBeans:** entorno de desarrollo integrado (IDE).
- **MariaDB:** sistema de gestión de bases de datos relacional.
- **SQL:** consultas y operaciones sobre la base de datos.
- **Git y GitHub:** control de versiones y alojamiento del código fuente.

## ⚙️ Funcionalidades principales

### 👤 Gestión de socios
- Registro de nuevos socios.
- Modificación de datos.
- Eliminación de registros.
- Consulta y listado de socios.

### 🏋️ Gestión de entrenadores
- Alta, modificación y eliminación de entrenadores.
- Consulta de información.
- Administración de entrenadores del gimnasio.

### 📅 Gestión de clases
- Administración de disciplinas.
- Asignación de entrenadores.
- Control de horarios y capacidad de las clases.

### 💳 Gestión de membresías
- Registro y administración de membresías.
- Configuración de cantidad de clases.
- Control de duración y precios.

### 🎟️ Gestión de pases
- Administración de pases por cantidad de entradas.
- Control de entradas disponibles.
- Gestión de estados de los pases.
- Validación de vigencia.

### 📋 Gestión de asistencias
- Registro de asistencia de socios.
- Asociación de asistencias con clases y pases.
- Validación de disponibilidad de cupos.
- Control y descuento de entradas disponibles.
- Reintegro de entradas ante la eliminación de asistencias.
- Consultas y reportes de asistencia.

## 🗄️ Base de datos

El sistema utiliza MariaDB para almacenar y administrar la información.

Entre las principales tablas del proyecto se encuentran:

- `socio`
- `entrenador`
- `clasegym`
- `membresia`
- `pase`
- `asistencia`

Se implementan operaciones de consulta, inserción, modificación y eliminación de registros, además de validaciones y transacciones para mantener la integridad de los datos.

## 🖥️ Instalación y ejecución

1. Clonar el repositorio:

   ```bash
   git clone https://github.com/nestormarchizone-gif/Aborigym.git
   ```

2. Abrir el proyecto desde Apache NetBeans.

3. Configurar la conexión con MariaDB según los parámetros de la instalación local.

4. Verificar que la base de datos y sus tablas estén creadas.

5. Ejecutar el proyecto desde NetBeans.

## 🎯 Objetivo del proyecto

Desarrollar una aplicación de escritorio que permita gestionar de manera organizada las actividades administrativas y operativas de un gimnasio, aplicando conceptos de programación orientada a objetos, interfaces gráficas, persistencia de datos y gestión de bases de datos relacionales.

## 👨‍💻 Autor

**Néstor Marchizone**

Estudiante de la Tecnicatura en Desarrollo de Software.

Proyecto de desarrollo académico y portfolio personal.

## 📌 Repositorio

[GitHub – AboriGym](https://github.com/nestormarchizone-gif/Aborigym)

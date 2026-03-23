# AutoFix-JSP 🚗🔧

**AutoFix-JSP** es una solución integral de software para la gestión de talleres mecánicos, desarrollada con una arquitectura robusta basada en estándares empresariales de Java. El sistema permite administrar desde el flujo de clientes y vehículos hasta el inventario de piezas, citas y facturación.

## 🌟 Características Principales

* **Gestión de Usuarios**: Módulos específicos para Clientes y Mecánicos con Dashboards personalizados.
* **Control de Citas**: Sistema completo para solicitar, modificar y cancelar citas técnicas.
* **Inventario y Repuestos**: Gestión de piezas, pedidos a proveedores y devoluciones.
* **Módulo de Reparaciones**: Seguimiento detallado de los trabajos realizados en cada vehículo.
* **Facturación**: Generación y consulta de facturas tanto para el taller como para el cliente.
* **Notificaciones**: Servicio de correo integrado para comunicación con el cliente.
* **API REST**: Incluye un módulo de servicios externos para interoperabilidad.

## 🛠️ Stack Tecnológico

* **Framework Web**: [Struts 2](https://struts.apache.org/) (Arquitectura MVC).
* **Persistencia (ORM)**: [Hibernate 4](https://hibernate.org/) para el mapeo objeto-relacional.
* **Servicios**: JAX-RS (Servicio REST) para funcionalidades desacopladas.
* **Base de Datos**: MySQL 8.0+.
* **Frontend**: JSP, Bootstrap 3, CSS3 y JavaScript.
* **Servidor**: Apache Tomcat 9.0+.

## 📁 Estructura del Proyecto

El repositorio se divide en tres componentes principales:

* **`Trabajo_it/`**: El núcleo de la aplicación web.
    * `src/java/controlador/`: Acciones de Struts 2 que manejan la lógica de negocio.
    * `src/java/DAO/`: Objetos de Acceso a Datos para comunicación con la DB.
    * `src/java/modelo/`: Clases de entidad y archivos de mapeo Hibernate (`.hbm.xml`).
    * `web/vistas/`: Páginas JSP organizadas por módulos (Cita, Cliente, Mecánico, etc.).
* **`ServicioRest/`**: Módulo independiente que expone servicios web RESTful.
* **`Base de datos/`**: Contiene el script `taller_mecanico.sql` para la inicialización del esquema.

## ⚙️ Instalación y Configuración

### 1. Requisitos Previos
* JDK 8 o superior.
* Apache Tomcat 9.0+.
* MySQL Server.
* IDE con soporte para proyectos Ant (NetBeans recomendado por los archivos `.nbproject`).

### 2. Configuración de la Base de Datos
1.  Crea una base de datos en MySQL llamada `taller_mecanico`.
2.  Importa el script ubicado en `/Base de datos/taller_mecanico.sql`.
3.  Configura las credenciales de conexión en el archivo:
    `Trabajo_it/src/java/hibernate.cfg.xml`

### 3. Despliegue
1.  Clona el repositorio:
    ```bash
    git clone [https://github.com/eLeCe2611/AutoFix-JSP.git](https://github.com/eLeCe2611/AutoFix-JSP.git)
    ```
2.  Abre el proyecto `Trabajo_it` en tu IDE.
3.  Resuelve las dependencias utilizando las librerías incluidas en la carpeta `lib/` y `libs/`.
4.  Limpia, construye y despliega en Tomcat.
5.  Accede a `http://localhost:8080/Trabajo_it`.

## 📝 Autor
* **Luis Carmona** - [eLeCe2611](https://github.com/eLeCe2611)

---
*Este proyecto fue desarrollado con fines académicos para demostrar el dominio de frameworks Java empresariales y patrones de diseño de software.*

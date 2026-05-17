# Plataforma Web Integral para AS.pe 🚀

Este proyecto consiste en el desarrollo de una plataforma web funcional, modular e integral diseñada para automatizar, centralizar y optimizar los procesos operativos y comerciales de la agencia peruana **AS.pe**, especializada en marketing y comunicación digital

El objetivo principal de la solución es eliminar la desorganización, pérdida de datos y falta de trazabilidad ocasionadas por la gestión manual exclusiva mediante WhatsApp, reemplazándola por un flujo de trabajo digital moderno, autónomo y eficiente

---

## 📋 Características Principales

* **Contratación y Visualización Autónoma de Servicios:** Permite a los clientes explorar un catálogo estructurado por categorías (E-commerce, Consultoría, Campañas BTL, Producción Audiovisual), comparar planes con sus precios y características, y procesar solicitudes y pagos directos desde la web.
* **Panel Administrativo:** Módulo centralizado para la administración interna de clientes, solicitudes de servicios, control de personal asignado y monitoreo de campañas en ejecución.
* **Trazabilidad y Reportes en Tiempo Real:** Dashboard intuitivo que muestra métricas de productividad, estado de solicitudes y generación dinámica de informes descargables en formato PDF.
* **Gestión de Comentarios y Avances:** Espacio colaborativo dentro de cada campaña para registrar mensajes, observaciones e interacciones, soportando el adjunto de evidencias mediante conversión a formato Base64.

---

## 🛠️ Arquitectura y Tecnologías Utilizadas

El sistema se fundamenta en una **arquitectura cliente-servidor por capas**, implementando el patrón **Modelo-Vista-Controlador (MVC)**, junto con principios **SOLID** y patrones complementarios como **DTO** y **DAO** para garantizar un software robusto, escalable y limpio.

### 💻 Frontend
Desarrollado de forma nativa e independiente bajo un enfoque *Mobile-First* y responsivo, garantizando una excelente usabilidad y portabilidad en PC, tablets y teléfonos móviles.
* HTML5
* CSS3
* JavaScript (ES6+)
* *Despliegue:* **Netlify** 

### ⚙️ Backend
Construido bajo una arquitectura **RESTful** que expone endpoints seguros y desacoplados para realizar operaciones CRUD completas.
* **Java (Spring Boot):** Framework principal del ecosistema backend.
* **Spring Data JPA / Hibernate:** Capa de abstracción para la persistencia de datos.
* **Spring Validation:** Integridad de datos mediante validaciones en el ingreso de solicitudes.
* **Maven:** Gestor de dependencias y estandarización del ciclo de construcción.
* **iText PDF (v5.5.13.3):** Generación dinámica de documentos e informes administrativos.
* **JavaServer Faces (JSF):** Utilizado específicamente en la capa de seguridad y autenticación estructurada para el portal administrativo interno.
* *Despliegue y Contenedores:* **Docker** sirviendo el entorno hacia **Render**.

### 🗄️ Base de Datos
* **PostgreSQL:** Almacenamiento relacional estructurado, seguro y confiable para la gestión de entidades críticas (clientes, usuarios, roles, campañas, comentarios y reportes).

---

## 📂 Estructura del Código Fuente (Backend)

El backend sigue una división clara de responsabilidades en sus paquetes bajo el estándar de Spring Boot:

```text
src/main/java/com/marketing/page/
│
├── controller/     # Intercepta solicitudes HTTP (@RestController) y expone endpoints REST.
├── service/        # Encapsula la lógica de negocio, validaciones y reglas operativas.
├── repository/     # Interfaces que heredan de JpaRepository para consultas e interacción con la BD.
├── model/          # Entidades del dominio mapeadas mediante ORM/JPA a las tablas físicas.
└── PaginaDeMarketingPagemarketingApplication.java  # Clase raíz y punto de entrada de la aplicación.

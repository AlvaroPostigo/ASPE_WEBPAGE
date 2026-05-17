# Plataforma Web Integral para AS.pe 🚀

[cite_start]Este proyecto consiste en el desarrollo de una plataforma web funcional, modular e integral diseñada para automatizar, centralizar y optimizar los procesos operativos y comerciales de la agencia peruana **AS.pe**, especializada en marketing y comunicación digital[cite: 394, 415]. 

[cite_start]El objetivo principal de la solución es eliminar la desorganización, pérdida de datos y falta de trazabilidad ocasionadas por la gestión manual exclusiva mediante WhatsApp, reemplazándola por un flujo de trabajo digital moderno, autónomo y eficiente[cite: 394, 417, 418].

---

## 📋 Características Principales

* [cite_start]**Contratación y Visualización Autónoma de Servicios:** Permite a los clientes explorar un catálogo estructurado por categorías (E-commerce, Consultoría, Campañas BTL, Producción Audiovisual), comparar planes con sus precios y características, y procesar solicitudes y pagos directos desde la web[cite: 394, 395].
* [cite_start]**Panel Administrativo:** Módulo centralizado para la administración interna de clientes, solicitudes de servicios, control de personal asignado y monitoreo de campañas en ejecución[cite: 396].
* [cite_start]**Trazabilidad y Reportes en Tiempo Real:** Dashboard intuitivo que muestra métricas de productividad, estado de solicitudes y generación dinámica de informes descargables en formato PDF[cite: 396, 441, 453].
* [cite_start]**Gestión de Comentarios y Avances:** Espacio colaborativo dentro de cada campaña para registrar mensajes, observaciones e interacciones, soportando el adjunto de evidencias mediante conversión a formato Base64[cite: 193, 197].

---

## 🛠️ Arquitectura y Tecnologías Utilizadas

[cite_start]El sistema se fundamenta en una **arquitectura cliente-servidor por capas**, implementando el patrón **Modelo-Vista-Controlador (MVC)**, junto con principios **SOLID** y patrones complementarios como **DTO** y **DAO** para garantizar un software robusto, escalable y limpio[cite: 205, 206, 208, 210, 213].

### 💻 Frontend
[cite_start]Desarrollado de forma nativa e independiente bajo un enfoque *Mobile-First* y responsivo, garantizando una excelente usabilidad y portabilidad en PC, tablets y teléfonos móviles[cite: 385, 439, 442, 451].
* HTML5
* CSS3
* JavaScript (ES6+)
* [cite_start]*Despliegue:* **Netlify** [cite: 399]

### ⚙️ Backend
[cite_start]Construido bajo una arquitectura **RESTful** que expone endpoints seguros y desacoplados para realizar operaciones CRUD completas[cite: 397].
* [cite_start]**Java (Spring Boot):** Framework principal del ecosistema backend[cite: 397, 443].
* [cite_start]**Spring Data JPA / Hibernate:** Capa de abstracción para la persistencia de datos[cite: 398, 443].
* [cite_start]**Spring Validation:** Integridad de datos mediante validaciones en el ingreso de solicitudes[cite: 452].
* [cite_start]**Maven:** Gestor de dependencias y estandarización del ciclo de construcción[cite: 443, 455].
* [cite_start]**iText PDF (v5.5.13.3):** Generación dinámica de documentos e informes administrativos.
* [cite_start]**JavaServer Faces (JSF):** Utilizado específicamente en la capa de seguridad y autenticación estructurada para el portal administrativo interno[cite: 397, 200].
* [cite_start]*Despliegue y Contenedores:* **Docker** sirviendo el entorno hacia **Render**[cite: 399].

### 🗄️ Base de Datos
* [cite_start]**PostgreSQL:** Almacenamiento relacional estructurado, seguro y confiable para la gestión de entidades críticas (clientes, usuarios, roles, campañas, comentarios y reportes)[cite: 444, 453].

---

## 📂 Estructura del Código Fuente (Backend)

[cite_start]El backend sigue una división clara de responsabilidades en sus paquetes bajo el estándar de Spring Boot[cite: 449, 450]:

```text
src/main/java/com/marketing/page/
│
├── controller/     # Intercepta solicitudes HTTP (@RestController) y expone endpoints REST [450, 451].
├── service/        # Encapsula la lógica de negocio, validaciones y reglas operativas [451, 452].
├── repository/     # Interfaces que heredan de JpaRepository para consultas e interacción con la BD [451, 452].
├── model/          # Entidades del dominio mapeadas mediante ORM/JPA a las tablas físicas [451, 452].
└── PaginaDeMarketingPagemarketingApplication.java  # Clase raíz y punto de entrada de la aplicación [452].
# 🐾 DOGTOR — Plataforma de Gestión Veterinaria Backend

## 🌟 Introducción

Dogtor es una plataforma moderna diseñada para **digitalizar y optimizar los procesos fundamentales de una clínica veterinaria**. Su objetivo es ofrecer una solución tecnológica **intuitiva, eficiente y escalable**, que permita al personal administrativo y veterinario gestionar con facilidad la información de usuarios, mascotas, servicios y citas.

Este proyecto nace con la intención de cubrir una necesidad real: **centralizar toda la operación de una clínica en un sistema confiable**, reduciendo errores, tiempos de espera y procesos manuales.

---

## 💼 ¿Qué ofrece la plataforma?

El backend de Dogtor permite administrar de forma integral los siguientes módulos:

* **👤 Usuarios y roles:** (Dueños, personal administrativo, veterinarios).
* **🐶 Mascotas:** Incluyendo toda su información clínica e historial general.
* **🗓️ Agendamiento de citas:** Con reglas para evitar cruces y gestionar la disponibilidad.
* **🩺 Consultas veterinarias:** Historial de atención y seguimiento de casos.
* **🔐 Autenticación y seguridad:** Basadas en **JWT (JSON Web Tokens)** para control de acceso.
* **📦 Servicios veterinarios:** Gestión de los servicios ofrecidos por la clínica.

Cada módulo está diseñado para ser claro, usable y fácilmente integrable con una futura interfaz web o móvil.

---

## 🧩 Arquitectura del sistema

El backend está construido bajo una **arquitectura modular y profesional** que separa las responsabilidades en capas, garantizando que el proyecto sea **mantenible, escalable y fácil de extender**.

La estructura organizada es la siguiente:

1.  **API Layer:** Controladores **REST** para la gestión de peticiones.
2.  **Application Layer:** Servicios e interfaces (lógica de negocio).
3.  **Infrastructure Layer:** Repositorios y acceso a la base de datos.
4.  **Domain Layer:** Modelos de datos y documentos de negocio.
5.  **Config & Utilities:** Seguridad, configuración de MongoDB y JWT.

---

## 🚀 Motivación del proyecto

Este backend forma parte de una entrega final diseñada para demostrar el **dominio de buenas prácticas** y la **capacidad de construir soluciones reales** en el sector de gestión veterinaria.

El proyecto es una propuesta robusta que valida:

* **Diseño de soluciones** orientadas a una necesidad específica del sector.
* **Aplicación de buenas prácticas de desarrollo** con **Spring Boot**.
* **Implementación de una arquitectura profesional** basada en capas.
* Uso adecuado de **diagramas UML** (clases, componentes, desarrollo y despliegue).
* Capacidad para construir software **modular, seguro y listo para producción**.

---

## 🐾 Tecnologías principales

| Tecnología | Propósito |
| :--- | :--- |
| **Java 21** | Lenguaje de desarrollo principal. |
| **Spring Boot** | Framework para la construcción de la aplicación. |
| **Spring Security + JWT** | Autenticación, autorización y seguridad. |
| **MongoDB (Atlas)** | Base de datos NoSQL para almacenamiento flexible. |
| **Maven** | Gestión de dependencias y construcción del proyecto. |
| **Postman / Thunder Client** | Pruebas de los endpoints de la API. |
| **PlantUML** | Generación de diagramas UML. |
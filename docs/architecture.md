# 🏗️ TaskFlow Pro - Arquitectura

## Información del proyecto

**Proyecto:** TaskFlow Pro

**Arquitectura:** Monolito Modular (Package by Feature)

**Lenguaje:** Java 21

**Framework:** Spring Boot

**Base de datos:** PostgreSQL

**Build Tool:** Maven

---

# Objetivo

TaskFlow Pro es una API REST para la gestión de tareas, proyectos y recordatorios, diseñada para ser escalable y evolucionar hacia una arquitectura de microservicios cuando el negocio lo requiera.

---

# Principios de diseño

- Alta cohesión.
- Bajo acoplamiento.
- Responsabilidad única (SRP).
- Arquitectura modular.
- Código limpio.
- Evolución progresiva (YAGNI).

---

# Arquitectura seleccionada

Se eligió una arquitectura **Monolito Modular** organizada mediante **Package by Feature**.

Esto permite mantener cada módulo independiente, facilitar el mantenimiento y preparar una futura migración a microservicios.

---

# Estructura del proyecto

```text
io.github.devju.taskflow

├── auth/
├── user/
├── project/
├── task/
├── reminder/
├── notification/
├── calendar/
│
├── config/
├── security/
├── shared/
│
└── TaskflowApplication.java
```

---

# Responsabilidad de cada módulo

## auth

Responsable de la autenticación y autorización de usuarios.

Ejemplos:

- Login
- Registro
- JWT
- Refresh Token

---

## user

Gestiona la información de los usuarios.

Ejemplos:

- Perfil
- Datos personales
- Asignación de proyectos

---

## project

Gestiona los proyectos de la aplicación.

---

## task

Gestiona las tareas.

---

## reminder

Gestiona recordatorios.

---

## notification

Gestiona el envío de notificaciones.

Ejemplos:

- Email
- Push
- WhatsApp (futuro)

---

## calendar

Gestiona la integración con Google Calendar.

---

## config

Contiene la configuración técnica de la aplicación.

Ejemplos:

- CorsConfig
- JacksonConfig
- TimeZoneConfig

---

## security

Configuración relacionada con la seguridad.

Ejemplos:

- SecurityConfig
- PasswordEncoderConfig
- JwtFilter

---

## shared

Componentes reutilizables por toda la aplicación.

Ejemplos:

- ApiResponse
- Constants
- Utilidades
- Excepciones globales

---

# Decisiones arquitectónicas

## ADR-001

Se utilizará un **Monolito Modular** en lugar de microservicios.

### Motivo

El sistema inicia con un único equipo de desarrollo y módulos altamente relacionados.

### Beneficios

- Menor complejidad.
- Despliegue sencillo.
- Fácil mantenimiento.
- Posibilidad de migración futura.

---

## ADR-002

Se utilizará **Package by Feature**.

### Motivo

Mantener alta cohesión dentro de cada módulo y facilitar el crecimiento del proyecto.

---

## ADR-003

La configuración técnica se ubicará en módulos propios (`config` y `security`) y no dentro de los módulos de negocio.

---

# Convenciones

- Cada módulo contiene únicamente su propia lógica.
- `shared` solo contendrá componentes realmente reutilizables.
- No se agregarán dependencias "por si acaso" (YAGNI).
- Cada nueva decisión importante deberá documentarse mediante un ADR.
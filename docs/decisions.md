# ADR-001 Architecture Decision Records (ADR)

## Decisión

La aplicación será un monolito modular.

## Motivo

Se espera un crecimiento gradual del sistema.
Actualmente existe un único equipo de desarrollo y los módulos tienen alta cohesión.

## Consecuencias

✔ Menor complejidad.

✔ Despliegue sencillo.

✔ Posibilidad de migrar a microservicios en el futuro.

Decisión Arquitectónica #ADR-002

TaskFlow Pro utilizará una arquitectura "Package by Feature" dentro de un Monolito Modular.

task/

    controller/

    service/

    repository/

    dto/

    entity/

    mapper/

project/

user/

notification/

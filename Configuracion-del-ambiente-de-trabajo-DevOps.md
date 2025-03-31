# Parametrizacion de integracion continua / Despliegue continuo

Contamos con los siguientes GitHub Actions:

- Integracion continua de los servicios de back-end:

[ci.yml](https://github.com/MISO-Proyecto-Final-Grupo-20/ProyectoIntegrador2/blob/main/.github/workflows/ci.yml) - Realiza la compilacion de los servicios, ejecuta las pruebas unitarias y genera un reporte de los resultados de las pruebas.

- Integracion continua de los servicios del Front-End:

[ci_ui.yml](https://github.com/MISO-Proyecto-Final-Grupo-20/ProyectoIntegrador2/blob/main/.github/workflows/ci_ui.yml) - Realiza la compilacion del front-end, ejecuta las pruebas unitarias y genera un reporte de los resultados de las pruebas.

- Despliegue continuo

[cd.yml](https://github.com/MISO-Proyecto-Final-Grupo-20/ProyectoIntegrador2/blob/main/.github/workflows/cd.yml) - Configura las imagenes de docker de nuestros servicios, establece los valores de las variables de entorno, compilas las imagenes y las publica en el "Container registry" de GitHub

# Spring Backlog y asignacion

[Backlog](https://github.com/orgs/MISO-Proyecto-Final-Grupo-20/projects/5)

# Pull Request

[Pull request](https://github.com/MISO-Proyecto-Final-Grupo-20/ProyectoIntegrador2/pulls?q=is%3Apr+is%3Aclosed)


# Flujo de trabajo y versionamiento

Usamos GitHub Flow porque es un proceso sencillo y eficiente para gestionar el desarrollo de software. La idea principal es trabajar siempre sobre ramas derivadas de la rama principal (por convención, llamada master o main), y una vez completados los cambios, integrarlos nuevamente a esta rama a través de un Pull Request (PR) con revisión de código.

![image](https://github.com/user-attachments/assets/ec4d74ee-7e2f-4fb6-a14d-39e2e9c0efaf)


- Rama principal (main - en Azul): Es la rama estable desde la que se generan todas las ramas de trabajo y a la que se integran los cambios validados.

- Ramas de trabajo (feature/bugfix): Cada nueva característica o corrección de errores se desarrolla en una rama propia, creada a partir de la rama principal.

- Commits y Pull Requests: Se realizan los cambios y se van registrando con commits. Cuando se considera que la rama está lista, se abre un Pull Request para revisión.

- Revisión de código y fusión (merge): Uno o más revisores validan el código. Si todo está correcto, se hace merge a la rama principal.

- Despliegue: Una vez fusionados los cambios en la rama principal, se despliegan en producción.

# Ejecucion de pruebas

Los github actions de integracion continua ejecutan de manera automatica las pruebas y generan un reporte de las mismas.

[Resultados de las pruebas Back-End](https://github.com/MISO-Proyecto-Final-Grupo-20/ProyectoIntegrador2/actions/workflows/ci.yml)


[Resultados de las pruebas Front-End](https://github.com/MISO-Proyecto-Final-Grupo-20/ProyectoIntegrador1/actions/runs/14158204390)


# Peer Review

Configuracion del repositorio para requerir aprobacion de los pull-request y de la compilacion y ejecucion de las pruebas de manera exitosa

[Configuracion](https://github.com/MISO-Proyecto-Final-Grupo-20/ProyectoIntegrador2/settings/rules/4468572)

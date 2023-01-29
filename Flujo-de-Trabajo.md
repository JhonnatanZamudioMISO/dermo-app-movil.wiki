## Contexto:
La aplicación de flujos de trabajo automatiza la secuencia de acciones, actividades o tareas utilizadas en un proceso. Aportando beneficios a un conjunto de colaboradores que trabajan en un mismo repositorio de datos generando entidades asociadas al trabajo particular que se verá reflejado en un trabajo común de forma organizada.
## Beneficios:
● Reflejar, mecanizar y automatizar los métodos y organización en el sistema de
información.

● Establecer mecanismos de control y seguimiento.

● Independizar el flujo de trabajo de las personas que hacen parte del proceso.

● Soportar procesos de reingeniería.

● Mejorar la gestión del conocimiento
## GitFlow:
Es ideal para proyectos que tienen un ciclo de publicación programado, con este flujo hace que el manejo del repositorio y sus ramas sea mucho más lógico
reduciendo considerablemente los conflictos generados entre el código de los desarrolladores y al ser tanto podrían generar pérdidas de código o que terminen generando desperdicios de tiempo y reproceso. Además es considerada una buena práctica empleada en metodologías ágiles en desarrollo de software.
![GitFlow](https://user-images.githubusercontent.com/66227619/121931458-43279780-cd09-11eb-96ad-0bfa471b2d15.png)
## Flujo de trabajo propuesto:
### *Repositorios*
---

|Nombre   |Ubicación (url/directorio)   |Propósito   |
|---|---|---|
|dermo-app-movil|https://github.com/JhonnatanZamudioMISO/dermo-app-movil  | Contiene código fuente de la aplicación móvil DermoApp |

  
### *Ramas*
---
  
| Nombre | Propósito |
| ------------- | ------------- |
| main (permanente)  | Es la rama principal del proyecto, donde va el código para generar la aplicación en entornos de producción. Sobre ella no se debe desarrollar. |
| develop (permanente)   | Esta rama se crea a partir de la rama master e incluye todas las nuevas funcionalidades antes de pasar a release se deben integrar en esta rama. |
| feature  | Esta rama se genera a partir de la rama develop y sobre ella se harán los desarrollos de nuevas funcionalidades. Cuando el desarrollo esté completo se debe integrar con develop para que los cambios queden sincronizados. |
| release | Esta rama se utiliza para validar las entregas antes de pasar a producción, su propósito es propender por la calidad de la entrega y garantizar el funcionamiento de las nuevas características. |
| hotfix  | Este tipo de rama se crea a partir del master para dar solución de incidentes cuando la aplicación ya se encuentra en producción y se debe resolver de forma inmediata. |
| bugfix  | Este tipo de rama se crea a partir de develop para dar solución de incidentes cuando la aplicación se encuentra en fases de prueba en calidad o ambientes funcionales. |

### *Acuerdos de trabajo*
---

1. Para desarrollos con el IDE Android Studio se recomienda instalar el plugin Git Flow Integration for Intellij versión 0.7.10 o superior de Rubin Carter.
2. A cada uno de los desarrolladores el líder técnico debe asignar el issues que contiene la información general de la Historia de Usuario o Definición Funcional de la nueva característica.
3. Cada desarrollador que compone el “Team Development” debe tener una copia local del repositorio remoto.
4. Para resolver cada Historia de Usuario o Definición Funcional, el desarrollador debe actualizar la rama develop.
5. En el repositorio local debe crear una rama feature/xxxxxxxxxxx cuyo nombre esta relacionado a la característica funcional a desarrollar, cabe resaltar que esta rama se crea a partir de la rama develop.
6. El desarrollador debe implementar el código para cumplir los requisitos indicados en la historia de usuario o definición funcional, aplicando buenas prácticas de codificación, calidad del código, pruebas unitarias y realizar commits dando trazabilidad al desarrollo.
7. Después de haber realizado las pruebas unitarias y haber pasado la totalidad de los test satisfactoriamente, debe realizar una validación funcional pequeña con el fin de detectar fallos en la lógica implementada y corregirlos.
8. Al concluir satisfactoriamente el paso anterior, el desarrollador debe hacer un publish al feature/xxxxxx con el fin de que sea alojada la información en el repositorio remoto. (En caso que el desarrollo sea mayor a un día, el desarrollador debe subir los commits realizados al finalizar la jornada laboral)
9. Seguidamente el desarrollador debe realizar una solicitud de merge a la rama develop por medio de un Pull-Request o Merge-Request, con la siguiente información: Titulo es el nombre de la rama y la Descripción general de la funcionalidad implementada y la palabra Closes #xx donde el xx corresponde al ID del issue, labels debe ser obligatorio "automerge", project es el que esta disponible para la aplicacion y Milestone corresponde al módulo del desarrollo que se especifica en la historia de usuario.
10. Este proyecto tiene integrado un proceso de CI (Continuos integration) con varios Jobs, a continuación se mencionan cada uno:
    * 10.1. lint-analysis: Está encargado de validar que el proyecto compile de forma correcta y que no tenga errores en el análisis de la herramienta lint de android.
    * 10.2. unit-test: Está encargado de ejecutar todas las pruebas unitarias para validar que este funcionando correctamente todo el proyecto.
    * 10.3. static-code-analysis: Está encargado de ejecutar validaciones de forma estática garantizando la calidad del software.
    * 10.4. auto-merge: En este pipeline se encarga de realizar el merge de forma automática siempre y cuando los items anteriores se cumplan a satisfacción.
11. Después de realizar el merge de forma automática el sistema le informará al líder técnico para que inicie con el proceso de pruebas y valide si tiene la aplicación bugs o no, adicionalmente el líder técnico se encargará de dar cierre al issue.
12. Al finalizar cada semana el líder técnico debe generar un versión de publicación (Release) con el fin de que sea evaluada por el equipo funcional o QA y se obtenga una retroalimentación. En caso de que se encuentre algún bug o error en la aplicación se debe informar en un sistema de reporte de incidencias, para que el líder técnico realice la creación del Bug report en el repositorio y sea asignado al desarrollador correspondiente. El desarrollador debe crear la rama bugfix/xxxxxxx para solucionar el incidente reportado, cumpliendo los pasos reportados en el ítem 6 al 12.
13. Hasta que se resuelvan todas las incidencias reportadas o en caso de no tener incidencias en el primer release, el líder técnico debe generar la unificación del código en la rama develop y en la rama master con el fin de manejar homogeneidad en el repositorio.
14. Después de generar la unificación a la rama master se debe proceder a generar un TAG de la versión en formato Release indicando las características funcionales que contiene esta versión y se procede a generar el apk para ambientes de producción y se realiza el proceso de despliegue de la aplicación.
15. El cliente realiza sus validaciones y en caso de tener una incidencia se debe reportar al gerente del proyecto con el fin de que se maneje un sistema centralizado de incidencias y el líder técnico pueda asignar al desarrollador correspondiente y se debe generar la rama hotfix/xxxx implementado esta solución al problema de forma inmediata y se debe repetir el mismo proceso de publicación en el repositorio ítem 6 al 14 y se genera una aplicación para realizar pruebas funcionales y QA y posteriormente cuando se soluciona completamente el bug o error se procede a enviar el APK al cliente en producción.
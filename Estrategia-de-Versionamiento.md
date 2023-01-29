## Contexto:
De acuerdo al Flujo de trabajo definido existe en paralelo una estrategia de versionamiento cuyo propósito principal es indicarnos como utilizar los niveles o subniveles cuando una nueva versión de la aplicación móvil sale a producción y de esta forma poder tener una trazabilidad cuando en producción se generan nuevas funcionalidades, modificaciones o controles de cambio.
## Estrategia de versionamiento propuesta:
### Descripción:
El nombramiento o cambio de versión se debe realizar en dos escenarios:
1. Cada vez que la rama develop sea unificada con la rama master de producción después de haber aprobado correctamente su funcionamiento el equipo de QA cuando se agregan funcionalidades
2. Cada vez que la rama develop sea unificada con la rama master de producción después de haber aprobado correctamente su funcionamiento el equipo de QA cuando se corrigen hotfix encontrados en producción.

A continuación se especifica como debe cambiar el atributo según corresponda el caso:

#### *Código de versión*
---

En este campo o atributo se debe incrementar automáticamente en un número ya que este campo es de carácter numérico e indicara cada vez que exista un cambio en la versión de la aplicación móvil DermoApp

#### *Nombre de la versión*
---

En este campo o atributo se debe es una cadena de tipo string la cual maneja tres (3) niveles:
1. En el primer nivel debe ser cambiado cuando es entregado a negocio un cambio grande o denominado inclusión de módulo nuevo.
2. En el segundo nivel debe ser cambiado cuando es entregado a negocio una adición, modificación o eliminación de features asociados a un módulo existente.
3. En el tercer nivel debe ser cambiado cuando es entregado a negocio una corrección de un hotfix reportado por los clientes o usuario de la aplicación.

Este proyecto tiene integrado un proceso de CI (Continuos integration) con varios Jobs, a continuación, se mencionan cada uno:​
* _**​lint-analysis:**_ Está encargado de validar que el proyecto compile de forma correcta y que no tenga errores en el análisis de la herramienta lint de android.​

* _**unit-test:**_ Está encargado de ejecutar todas las pruebas unitarias para validar que esté funcionando correctamente todo el proyecto.​

* _**static-code-analysis:**_ Está encargado de ejecutar validaciones de forma estática garantizando la calidad del software.​

* _**auto-merge:**_ En este pipeline se encarga de realizar el merge de forma automática siempre y cuando los items anteriores se cumplan a satisfacción.
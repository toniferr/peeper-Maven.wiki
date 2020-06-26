Unit Testing is completed by the Maven Surefire Plugin.

Integration Testing is completed by the Maven Failsafe Plugin.
Surefire / Failsafe support:
- POJO tests
- JUnit versions 3 -5
- TestNG 

Los proveedores están disponibles por la inclusión de las dependencias apropiadas (i.e., junit:junit or junit:junit-dep for JUnit4, junit-jupiter-engine or junit-vintage-engine for JUnit5 and org.testng:testng 4.7+ for TestNG). Dado que esto es necesario para compilar las clases de prueba de todos modos, no se requiere configuración adicional.

- **Test unitario** es completado por el **Maven Surefire Plugin**.
- **Test de integración** es completado con el **Maven Failsafe Plugin**.

Soporte Surefire/Failsafe por diferentes proveedores de pruebas:
- POJO tests
- JUnit versions 3 -5
- TestNG 

Los proveedores están disponibles por la inclusión de las dependencias apropiadas (i.e., junit:junit or junit:junit-dep for JUnit4, junit-jupiter-engine or junit-vintage-engine for JUnit5 and org.testng:testng 4.7+ for TestNG). Dado que esto es necesario para compilar las clases de prueba de todos modos, no se requiere configuración adicional.

Tenga en cuenta que cualquier integración normal de Surefire funciona de manera idéntica sin importar qué proveedores estén en uso, por lo que aún puede producir un informe Cobertura y un informe de resultados Surefire en el sitio web de su proyecto para sus pruebas TestNG, por ejemplo.

**POJO**
El proveedor POJO anterior le permite escribir pruebas que no dependen de JUnit y TestNG. Se comporta de la misma manera, ejecutando todos los métodos **test*** que son públicos en la clase, pero no se requiere la dependencia de la API. Para realizar aserciones, se puede usar la palabra clave assert.

Todos los proveedores admiten las configuraciones de parámetros de Surefire Plugin. Sin embargo, hay opciones adicionales disponibles si está ejecutando pruebas TestNG (incluso si está usando TestNG para ejecutar sus pruebas JUnit, lo que ocurre de manera predeterminada si ambas están presentes en Surefire).

## Maven Failsafe Plugin
Para usar el complemento Failsafe, debe agregar la siguiente configuración a su pom.xml:
```
  <build>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-failsafe-plugin</artifactId>
        <version>3.0.0-M5</version>
        <executions>
          <execution>
            <goals>
              <goal>integration-test</goal>
              <goal>verify</goal>
            </goals>
          </execution>
        </executions>
      </plugin>
    </plugins>
  </build>
```
El complemento Failsafe se puede invocar llamando a la verifyfase del ciclo de vida de la compilación.
```
mvn verify`
```
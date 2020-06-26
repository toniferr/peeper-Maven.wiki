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
mvn verify
```

### Inclusiones y exclusiones de pruebas
### Inclusiones
De manera predeterminada, el complemento Failsafe incluirá automáticamente todas las clases de prueba con los siguientes patrones comodín:

- "**/IT*.java" - incluye todos sus subdirectorios y todos los nombres de archivos Java que comienzan con "IT".
- "**/*IT.java" - incluye todos sus subdirectorios y todos los nombres de archivos Java que terminan con "IT".
- "**/*ITCase.java" - incluye todos sus subdirectorios y todos los nombres de archivos Java que terminan con "ITCase".

Si las clases de prueba no siguen ninguna de estas convenciones de nomenclatura, configure el complemento Failsafe y especifique las pruebas que desea incluir.

```
  <build>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-failsafe-plugin</artifactId>
        <version>3.0.0-M5</version>
        <configuration>
          <includes>
            <include>Sample.java</include>
          </includes>
        </configuration>
      </plugin>
    </plugins>
  </build>
```

### Exclusiones
Hay ciertos momentos en que algunas pruebas hacen que la compilación falle. Excluirlos es una de las mejores soluciones para continuar con la compilación. Se pueden hacer exclusiones configurando la propiedad excludes del complemento.

```
  <build>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-failsafe-plugin</artifactId>
        <version>3.0.0-M5</version>
        <configuration>
          <includes>
            <include>%regex[.*(Cat|Dog).*Test.*]</include>
          </includes>
        </configuration>
      </plugin>
    </plugins>
  </build>
```

Tenga en cuenta la sintaxis %regex[expr], donde exprestá la expresión real y el resto es solo envoltura. También tenga en cuenta lo siguiente sobre el uso de expresiones regulares:

- Las coincidencias de expresiones regulares se realizan sobre *.classarchivos y no sobre *.javaarchivos
- Las coincidencias de expresiones regulares se realizan a través de rutas que usan barras diagonales (" /") y no nombres de paquetes que usan puntos (" ."), por lo que " ." en pkg.*Slow.*.classes un metacarácter de expresiones regulares, que coincide con cualquier carácter, especialmente las barras diagonales (" /") que componen el camino. Las barras aquí están hacia adelante , incluso en Windows
- El final .classse interpreta literalmente, y no como una expresión regular (" \.class" no funciona aquí)

## JaCoCo Maven Plugin
El complemento JaCoCo Maven requiere

- Maven 3.0 o superior y
- Java 1.5 o superior (para ambos, el tiempo de ejecución de Maven y el ejecutor de prueba).

El complemento Maven se puede incluir en su compilación con la siguiente declaración. 

```
<plugin>
  <groupId>org.jacoco</groupId>
  <artifactId>jacoco-maven-plugin</artifactId>
  <version>0.8.6-SNAPSHOT</version>
</plugin>
```

El complemento Enforcer proporciona objetivos para controlar ciertas restricciones ambientales, como la versión Maven, la versión JDK y la familia del sistema operativo, junto con muchas más reglas integradas y reglas creadas por el usuario.

## El mojo enforcer:enforce

Este objetivo está destinado a estar vinculado a una fase del ciclo de vida y configurado en su pom.xml . Los ejecutores ejecutan las reglas configuradas para verificar ciertas restricciones. Las reglas incorporadas disponibles se describen aquí . Además de las reglas para ejecutar, estos objetivos admiten tres opciones:

- skip: una forma rápida de omitir las comprobaciones a través de un perfil o utilizando -Denforcer.skip = true desde la línea de comandos.
- fail : si el objetivo falla la construcción cuando falla una regla. El valor predeterminado es verdadero . Si es falso, los errores se registrarán como advertencias.
- failFast : si el objetivo debe dejar de comprobarse después del primer fallo. El valor predeterminado es falso .
Cada regla que se ejecutará debe agregarse al elemento de reglas junto con la configuración específica para esa regla.

A partir de la versión 1.4, puede agregar un elemento de nivel a las reglas. Los valores válidos son WARN y ERROR . Cuando se especifica el nivel WARN , la regla solo emitirá una advertencia pero no fallará la compilación.

Configuración de complemento de muestra:

```
<project>
  [...]
  <build>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-enforcer-plugin</artifactId>
        <version>3.0.0-M3</version>
        <executions>
          <execution>
            <id>enforce-versions</id>
            <goals>
              <goal>enforce</goal>
            </goals>
            <configuration>
              <rules>
                <bannedPlugins>
                  <!-- will only display a warning but does not fail the build. -->
                  <level>WARN</level>
                  <excludes>
                    <exclude>org.apache.maven.plugins:maven-verifier-plugin</exclude>
                  </excludes>
                  <message>Please consider using the maven-invoker-plugin (http://maven.apache.org/plugins/maven-invoker-plugin/)!</message>
                </bannedPlugins>
                <requireMavenVersion>
                  <version>2.0.6</version>
                </requireMavenVersion>
                <requireJavaVersion>
                  <version>1.5</version>
                </requireJavaVersion>
                <requireOS>
                  <family>unix</family>
                </requireOS>
              </rules>
            </configuration>
          </execution>
        </executions>
      </plugin>
    </plugins>
  </build>
  [...]
</project>
```

## El mojo enforcer:display-info

Este objetivo se utiliza para determinar la información actual detectada por las reglas estándar:
```
mvn enforcer:display-info
```
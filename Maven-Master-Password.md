Maven admite el cifrado de contraseña del servidor:

- varios usuarios comparten la misma máquina de compilación (servidor, cuadro CI)
- algunos usuarios tienen el privilegio de desplegar artefactos Maven en repositorios, otros no.
- Esto se aplica a cualquier operación del servidor, que requiere autorización, no solo la implementación
- settings.xml se comparte entre usuarios


La solución implementada agrega las siguientes capacidades:

- los usuarios autorizados tienen un archivo adicional settings-security.xml en ${user.home}/.m2
  - este archivo contiene una contraseña maestra cifrada , que se usa para cifrar otras contraseñas
  - o puede contener una reubicación: una referencia a otro archivo, posiblemente en almacenamiento extraíble
  - esta contraseña se crea primero a través de CLI por ahora
- las entradas del servidor en settings.xml tienen contraseñas y/o frases de contraseña del almacén de claves cifradas
  - por ahora: esto se realiza a través de la CLI después de que la contraseña maestra se haya creado y almacenado en la ubicación adecuada

## Creación de master password 

```
mvn --encrypt-master-password <password>
```
Nota: desde Maven 3.2.1, el argumento de la contraseña ya no se debe usar. Maven le pedirá la contraseña. Las versiones anteriores de Maven no solicitarán una contraseña, por lo que debe escribirse en la línea de comandos en texto sin formato.

Este comando producirá una versión encriptada de la contraseña, algo así como

**{jSMOWnoPFgsHVpMvz5VrIt5kRbzGpI8u + 9EF1iFQyJQ =}**

Almacene esta contraseña en el ${user.home}/.m2/settings-security.xml; debería verse como:

```
<settingsSecurity>
  <master>{jSMOWnoPFgsHVpMvz5VrIt5kRbzGpI8u+9EF1iFQyJQ=}</master>
</settingsSecurity>
```

## Configuracion server
Usar la siguiente línea de comando:
```
mvn --encrypt-password <password>
```
Nota: al igual que --encrypt-master-passwor del argumento de la contraseña ya no se debe usar desde Maven 3.2.1.

Este comando produce una versión encriptada, algo así como:
**{COQLCE6DU6GtcS5P =}**
Cópielo y péguelo en la sección de servidores de su settings.xmlarchivo. Esto se verá así:
```
<settings>
...
  <servers>
...
    <server>
      <id>my.server</id>
      <username>foo</username>
      <password>{COQLCE6DU6GtcS5P=}</password>
    </server>
...
  </servers>
...
</settings>
```
Tenga en cuenta que la contraseña puede contener cualquier información fuera de las llaves, de modo que lo siguiente seguirá funcionando:
```
<settings>
...
  <servers>
...
    <server>
      <id>my.server</id>
      <username>foo</username>
      <password>Oleg reset this password on 2009-03-11, expires on 2009-04-11 {COQLCE6DU6GtcS5P=}</password>
    </server>
...
  </servers>
...
</settings>
```

Luego puede usar, desplegar plugin, para escribir en este servidor:
```
mvn deploy:deploy-file -Durl=https://maven.corp.com/repo \
                       -DrepositoryId=my.server \
                       -Dfile=your-artifact-1.0.jar \
```
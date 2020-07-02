- Los perfiles de compilación de Maven le permiten especificar un conjunto de valores de configuración de compilación
- Los valores que puede especificar son en gran medida los mismos elementos de datos que se encuentran en el POM
- Valores establecidos en perfiles de compilación:
  - Puede ser adicional a lo que hay en el proyecto POM
  - O se usa para anular los valores de POM
- Se puede configurar más de un perfil como activo a la vez
- Precaución: no hay prioridad disponible para múltiples perfiles activos.
  - La resolución de propiedad duplicada es aleatoria
- Los Perfiles de construcción son una característica muy poderosa que le permite dar forma al comportamiento de su construcción
- El comportamiento de construcción se puede cambiar:
  - Según el resultado deseado de la compilación
  - Basado automáticamente en el entorno de tiempo de ejecución
  - Adoptar automáticamente a diferentes sistemas operativos.
  - Para activar opcionalmente complementos específicos
  - Para proporcionar valores de configuración de tiempo de construcción alternativos

## Declaración de perfiles
- Por proyecto
  - Definido en pom.xml
  - Por línea de comando
```
mvn package -S <path to settings file>
```
- Por usuario
  - Definido en <user home>/.m2/settings.xml
- Global
  - Definido en <Maven Home>/conf/settings.xml
- Profile Descriptor
  - Definido en profiles.xml
  - No soportado en Maven 3.0 (Released in 2010)

## Cual usar?
- Usar en POM del proyecto cuando:
  - Tu build necesita ser portable a otros equipos (CI server, other developers..)
  - Cuando otros deban o no deban necesitar características build
- Usa Settings.xml cuando:
  - Tu quieres el profile disponible en varios proyectos
  - Usado frecuentemente por administradores de repositorios
  - Protección de claves
  - Valores de configuración de entorno

¿Puede definir valores de perfil en POM y settings.xml para el mismo perfil? Si, pero no recomendado

## Activación de profile
- En la configuración de Perfil bajo el atributo de activación:
  - establecer la propiedad activeByDefault en true
  - activación predeterminada para SO, versiones JDK
  - existencia de propiedades del sistema
  - valores específicos de las propiedades del sistema
  - faltan archivos (es decir, el artefacto de compilación no está en el directorio de destino)
- Línea de comando: mvn package -P <perfil1>, <perfil-2>
- En el archivo settings.xml - sección activeProfiles

## Desactivación de profile
- Los perfiles se pueden desactivar desde la línea de comando:
````
mvn package -P !<profile-1>,!<profile-2>
```
```
mvn package -P -<profile-1>,-<profile-2>
```

## Elementos POM en Profile
- repositories
- pluginRespositories
- dependencies
- plugins
- properties
- modules
- reporting
- dependencyManagement
- distributionManagement

- Build Element: (Solo)
  - defaultGoal
  - resources
  - testResources
  - finalName

## Vista de Profiles activos
- Command: 
```
mvn help:active-profiles
```
- Note should be used with relevant CLI options
```
mvn help:active-profiles -P <profile-1>
```
- would show profile-1 active
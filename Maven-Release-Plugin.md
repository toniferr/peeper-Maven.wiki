- El Maven Release Plugin puede ser usado para release versiones en tu proyecto:
- Procesos de release:
  1. Version 1.0.0-SNAPSHOT
  2. Version 1.0.0
  3. Version 1.0.1-SNAPSHOT


**Snapshots** 
- Son considerados versiones de desarrollo y los cambios en la fuente no se siguen de cerca


**Releases** 
- Son release formales de un proyecto software
  - Código fuente debería ser tracked
  - Auditores en algunas industrias requerirán código fuente de un release para ser tracked
  - Debería poder volver a crear el artefacto lanzado desde su SCM
  - Mejores prácticas es un tag SCM con release
    - Le permite saber definitivamente qué hay en la "versión"

```
mvn release:prepare
```
Crea tag y publica versión
```
mvn release:perform
```
Publica versión en repositorio
```
mvn release:prepare -DdryRun=true
```
Muestra como queda el proyecto con el release (no realiza el prepare)
```
mvn release:clean
```
Limpia acción realizada


## Maven Release Plugin Goals

**Prepare Release**
- Comprueba cambios no comiteados
- Comprueba no snapshots
- Actualiza la release version
- Corre Tests
- Etiqueta en SCM
- Próxima Snapshot version
- Commit

**Perform Release**
- Comprobación de SCM con SCM tag
- Corre release goals
- default deploy site deploy
- Elimina los archivos release
- Comprobación de SCM master

## Release Rollback
- Típicamente utilizada si se han producido errores en release:prepare goal
  - Revertirá POMs back a un estado pre-release
  - SCM Tag será removed
    - La eliminación de etiquetas no está completamente implementada (depende de SCM)
    - SourceTree es una herramienta para GIT
  - No funcionará si goal release:clean ha sido utilizado

## Clean Release
- Limpia archivos de release
  - elimina release.properties
  - elimina cualquier backup POMs
- Normalmente eliminado con release:perform

## Actualizar versiones POM 
- Objetivo puede ser usado para actualizar versiones POM en proyectos multi-modulos
- Herramienta práctica si el proceso de lanzamiento predeterminado no satisface sus necesidades
```
mvn release:update-versions -DautoVersionSubmodules=true
```

## Maven SCM Plugin
- **SCM**: gestión de configuración de software o gestión de control de fuente
- Se está utilizando para interactuar con el SCM del proyecto
- Admite la mayoría de los SCM principales
- EEs compatible con: Git, CVS, Subversion, TFS, Mercurial, Perforce y otros.
- Las habilidades exactas varían según el SCM
- El SCM se define en la sección SCM del POM
- El elemento "connection" define la URL leída
- El elemento "developerConnection" define la url de escritura.
- La URL tiene el prefijo ‘scm: [proveedor scm]: [URL SCM]’
- Ejemplo: scm: git: git@github.com:toniferr/eurosnovos.git
- El elemento de etiqueta define que el proyecto de etiqueta está debajo (predeterminado en HEAD)
- El elemento url define la URL del repositorio público.

### Git Hub Authentication
- Depende de como clonas desde GitHub - HTTPS or SSH
  - HTTPS:
    - Introducir propiedad ‘project.scm.id'
    - Instalar las credenciales del servidor en settings.xml
  - SSH:
    - Ninguna coknfiguración necesaria, credenciales SSH serán usadas
    - Note: SSH está solo disponible OSX, Linux, and Windows ‘bash’ environments
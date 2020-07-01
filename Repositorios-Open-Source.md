## Maven Central

Establecido en 2002. Considerado elpadre de los repositorios Maven:
- Repositorio por defecto por Apache Maven, sbt, y otros.
- Sobre 3.3M de jars indexados
- URL: https://repo.maven.apache.org/maven2/

## Sonatype

Sonatype - Repositorio almacén utilizado para publicar artefactos a Maven Central
- De compañía sonatype
- Tipicamente no usado directamente
- 2M+ de jar indexados
- URL: https://oss.sonatype.org/content/repositories/releases/

## JCenter
- Tiene artefactos de Maven Central y más
- Por defecto para Android Studio y Gradle
- Tiene soporte para HTTPS
- Utiliza CDN diferentes que Maven Central. Puede ser más eficiente en diferentes países.
- Depende de la ubicación geográfica de la ubicación
- URL: https://jcenter.bintray.com/

## JBoss
- Artefactos para el JBoss community
- Tiene repositorios para releases, third party releases, y snapshots
- URL: https://repository.jboss.org/nexus/content/repositories/releases/

## Atlassian
- De Atlassian (Jira, Confluence, etc)
- Artefactos para Atlassian Plugin Developers
- URL: https://packages.atlassian.com/maven-internal/
- Snapshot URL: https://packages.atlassian.com/maven/public-snapshot

## Oracle
- De Oracle Corporation
- Provee jars para productos de Oracle, y Oracle JDBC jars.
- Requiere registro
- URL: https://maven.oracle.com/

Oracle aloja un repositorio Maven para artefactos relacionados con Oracle
- El repositorio de Oracle Maven requiere autenticación
- Se necesita una cuenta Oracle

https://docs.oracle.com/middleware/1213/core/MAVEN/config_maven_repo.htm#MAVEN9010

### Configuracion
- Introducir Maven Master Password
- Encriptar la contraseña de la cuenta Oracle
- Configurar las configuraciones de Oracle de seguridad en settings.xml
- Maven Wagon - Documentación Oracle se refiere a usar Maven Wagon 2.8 o más alto
  - Pasos no son requeridos con Maven 3.2.5 o más alto

## Spring Framework
- De Pivotal, compañía que da soporte a Spring Framework
- Provee Releases, Milestone Releases, y Snapshots
- Útil para el desarrollo contra versiones de vanguardia de componentes de Spring Framework
- Releases son publicados a Maven Central
- URL: https://repo.spring.io
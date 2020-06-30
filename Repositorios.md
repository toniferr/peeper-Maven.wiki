## Resolución de un artifact
1. Comprueba en el respositorio local(aka cache) localizado en <user home>/.m2/repository/
2. Comprueba en Maven Central
3. Comprueba en repositorios alternativos configurados


## Mirrors de repositorio
- Se utilizan para anular los valores de repositorio definidos por el proyecto.
- Se configuran en settings.xml.
- La ubicación predeterminada está en el directorio <user home>/.m2
- Anulará la URL del repositorio
- Se puede utilizar para mejorar el rendimiento dirigiéndose a servidores regionales o para redirigir al administrador de repositorio interno
- Los valores establecidos en settings.xml se aplicarán a todos los proyectos de Maven ejecutados en el sistema

## Definición de repositorios remotos adicionales
- Los repositorios se pueden definir en el elemento repository del POM o en el elemento repository del archivo settings.xml.
- Las definiciones de POM serán específicas para el proyecto Maven
- Las definiciones de settings.xml son de todo el sistema

## Elemento repository
- id - Único valor requerido
- name - Nombre legible
- url - URL del repositorio
- layout - legacy or default
- releases - Repository Policy for handling downloading of releases
- snapshots - Repository Policy for handling downloading of snapshots


## Repository Policy
Se utiliza para elementos release y snapshots de definiciones de repositorio
- enable: true / false
- updatePolicy: always, daily (default), interval:XXX (xxx in minutes), never
- checksumPolicy: qué hacer si falla la verificación del artefacto
  - values: ignore, fail, warn
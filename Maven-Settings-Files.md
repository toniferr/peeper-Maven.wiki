## User Settings

- Mantenido en <user home>/.m2/settings.xml
- Puede ser sobreescrito con el parámetro de línea de comandos -s <path / filename>
- Normalmente sobreescrito en builds de CI

## Global Settings

- Mantenido en Maven home/conf/settings.xml
- Aplica a todos los ususarios usando Maven desde el directorio
- Puede ser sobreescrito con el parámetro de línea de comandos -gs <path / filename>
- Raramente usado, user settings tipicamente utilizado en su lugar

## Elementos de Settings
- localRepository - le permite anular la ubicación del repositorio local de Maven
- interactiveMode - Le permite configurar el modo interactivo / por lotes. Por defecto es interactivo.
- usePluginRegistry - Maven 2.0, ya no se usa en Maven 3.0
- offline -el valor predeterminado es false, si es true, Maven no intentará conectarse a repositorios remotos
- pluginGroups - Lista de identificadores de grupo de complementos, para permitir objetivos abreviados de complementos
- servers - element le permite establecer credenciales de usuario para servidores a los que Maven se conecta
- mirrors - Le permite configurar mirror para repositorios
- proxies - Define información de network proxy
- profiles - Define profiles de build
- activeProfiles - define profiles activos de build
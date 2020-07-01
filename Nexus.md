- Nombre oficial es Nexus Repository OSS (también conocido como Nexus)
  - Aplicación de código abierto escrita principalmente en Java, por Sonatype
  - Utilizado por 10 millones de desarrolladores en todo el mundo.
  - Nexus es de uso gratuito y comúnmente utilizado por las compañías para artefactos internos de Maven
  - Nexus Repository Pro es una versión comercialmente compatible de Nexus Repository OSS
- Sonatype comenzó como contribuyentes principales de Apache Maven y alojan Maven Central
  - Maven central es el repositorio predeterminado utilizado por Maven para localizar artefactos de código abierto.

## Nexus Features

Nexus admite mucho más que solo artefactos Java:
- Formatos adicionales: npm, NuGet, RubyGems, Docker, P2, OBR, APT, Yum

- Funciones de Nexus para Maven:
  - Proxy para repositorios Maven
    - Popular entre las compañías por aspectos de desempeño, auditoría y cumplimiento
  - Objetivo de publicación de artefactos internos de Maven
  - Credenciales de usuario

## Maven Repository Format

Maven 2: el formato más popular: utilizado por todas las versiones actuales de Maven, Apache Ivy, Gradle, sbt, Eclipse Aether y Leiningen. (también, el formato utilizado por Maven Central)
- Política de versión:
  - **Release**: se espera que los artefactos sean versiones de lanzamiento (es decir, que no cambien)
  - **Instantánea**: los artefactos son versiones de desarrollo y se espera que cambien
  - **Mixto**: combinación de lanzamiento e instantánea

## Repository Layout Policy
- La política de diseño se refiere a la estructura del directorio y las convenciones de nomenclatura.
- Algunas herramientas de compilación utilizan diseños no tradicionales
- Política de diseño
  - Permissive: permite infracciones. Habilítelo si las herramientas de compilación (sbt) lo requieren.
  - Strict: exigir que el repositorio siga las convenciones de Apache Maven.
    - Esta es la configuración recomendada para usar con Apache Maven

## Proxying Maven Repositories

- Nexus tiene la capacidad de representar a otros repositorios Maven.
- Comúnmente utilizado por las empresas para configurar un repositorio interno que refleja los repositorios externos.
- Puede ser más rápido si la red corporativa es más eficiente que el acceso a internet
- Puede ser necesario para el cumplimiento en algunas industrias que requieren auditoría o aprobación de terceros bibliotecas
- También puede ser útil si el repositorio requiere registro

## Proxying Repositories
1. Cuando Nexus recibe una solicitud de un artefacto, primero verificará su propia estructura interna de archivos para
El artefacto.
2. Si no se encuentra, el artefacto se obtiene del control remoto y se almacena en caché en Nexus
3. Las versiones se verifican una vez, las instantáneas se monitorean en busca de actualizaciones

Nota: Nexus puede agrupar repositorios
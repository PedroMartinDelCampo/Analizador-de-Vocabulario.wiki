# Instalación

Para colaborar en la aplicación se tienen los siguientes requerimientos:
* Java 8 o mayor [Descargar](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) (Añadir a la variable PATH y JAVA_HOME en windows o guardar en usr/bin en sistemas unix)
* Maven [Descargar](https://maven.apache.org/install.html) (Añadir a la variable PATH en windows o guardar en usr/bin en sistemas unix)
* Navegador Chrome [Descargar](https://www.google.com/chrome/browser/desktop/index.html)
* Chrome Driver 2.21 [Descargar](https://sites.google.com/a/chromium.org/chromedriver/downloads) (Añadir a la variable PATH en windows o guardar en usr/bin en sistemas unix)

Una vez instalados los requerimientos, se deben seguir las siguientes instrucciones:
* Abrir la linea de comandos y navegar al directorio Implementación usando el comando cd
* Ejecutar el comando mvn install
* Ejecutar el comando mvn spring-boot:run
* Abrir una nueva ventana de linea de comandos
* Ejecutar mvn test
* Si todo se hizo correctamente, se abrirá una página de verificación en el navegador Chrome
* Si no, intentar acceder a la ruta localhost:8080/instalacion (En éste caso, el único problema es la instalación ChromeDriver)
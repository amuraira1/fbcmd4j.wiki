### Acerca de: 
 fbcmd4j es un cliente de Facebook en línea de comando desarrollado por alejandor muraira vargas

Utiliza la librería Facebook4J para realizar la conexión con el API de Facebook 

### Proyecto:
diagram : ![file:///C:/Users/locotromom12/Desktop/mapa.png](file:///C:/Users/locotromom12/Desktop/mapa.png)

clases:
org.fbcmd4j.Main :Clase principal 

Variables:
-Logger logger Instancia de la clase de Log4j2.
-org.fbcmd4j.utils.Utils - Clase encargada de llevar a cabo la conexión con el API de Facebook.

Métodos:
-void main(String[] args) Método principal que se encarga de la interacción con el usuario.
-Facebook configFacebook(Properties props) Método que se encarga de inicializar la conexión con Facebook utilizando las propiedades dentro del archivo de configuración.


### guia : 
copiar :https://github.com/luisagalva/fbcmd4j.git

1-Configuración de las propiedades
Dentro del archivo fbcmd4j.properties 
-oauth.appId Id de la aplicación, generado por Facebook.
-oauth.appSecret Clave secreta de la aplicación, generado por Facebook.
-oauth.permissions Permisos que necesita la aplicación para acceder a cierta información de Facebook.
-oauth.accessToken Token de acceso del usuario.


2-Exportar .jar
-Dar clic derecho al proyecto 


3-Ejecutar .jar

-Abrir la terminal (utilizar privilegios de administrador en Windows).
-Navegar a la carpeta fbcmd4j/bin donde se encuentra el archivo fbcmd4j.jar.







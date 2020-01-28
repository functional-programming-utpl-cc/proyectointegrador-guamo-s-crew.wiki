<h1 align="center"> Proyecto Integrador de Saberes</h1>
<h2 align="center">Analisis Exploratorio de Datos</h2>
<h3><b>Realizado por:</b><br>Edgar Guamo M. <br> Brandon Vega S.</h3>

<p>Como parte de la educación y formación de estudiantes el Proyecto Integrador de Saberes (PIS) tiene como finalidad
    agrupar los conocimientos más importantes dados y simular un entorno de trabajo plaucible. De esta manera el
    estudiante puede acostumbrarse a trabajar en equipo y vincular conocimientos</p>

<h3>Herramientas empleadas</h3>

<p>Para poder tratar la dataSet por medio de algoritmos se decidio emplear el Lenguaje de
    Programación Funcional Scala, puesto que, fue el estudiado en el presente ciclo, por otro
    lado, el entorno de desarrollo escogido
    fue el paquete de herramientas Intellij, ya que la Universidad Técnica
    Particular de Loja tiene un convenio con la empresa permitiendo un uso total
    de las aplicaciones.
</p>
<h3>Librerias Necesarias:</h3>
<p>
    Para poder acceder y tratar con archivos formato csv Scala
    necesita las siguientes librerías
    <br><br>
    <b>Java.io.File:</b> Al usar la misma máquina virtual que java (JDK) Scala puede
    puede hacer uso de las librerías diseñadas para este. La librería File
    cumple con el rol de obtener la información sobre archivos y directorios facilitando la
    búsqueda del archivo ods.csv.
    <br><br>
    <b>Java.time.LocalDateTime/Formater:</b> Librerías de Java que permiten establecer y modificar
    el formato en como el algoritmo entiende el tiempo, además de poder aislar parte de esa
    información. En este proyecto se optó por usar el formato “dd/MM/yyyy HH:mm:ss" el cual
    fue aprendido en clases.
    <br><br>
    <b>Kantan.csv:</b> Librería de análisis y serialización de archivos csv con capacidad de lectura
    de estructura json desarrollada en el lenguaje de Scala. Puesto que el código es abierto
    sufre de actualizaciones frecuentes y de una comunidad activa.
    <br>
    Al ser una libería externa se debe descargar sus dependencias en el archivo build.sbt
    La versión usada para este proyecto es 0.0.6 y fue escogida por ser la más reciente y
    poder trabajar con la versión de Scala empleada (2.13).
    <br><br>
    <b>Scala.util.try/success/failure:</b> Librerias propias de scala las cuales cumplen la función
    de realizar una acción/función y en consecuencia responder según las especificaciones del
    usuario, enviando como respuesta datos boleanos según la estructura establecida. Su uso
    permite controlar las salidas de un algoritmo sin la obligación de editar excepciones o
    crear funciones extra.  Como dato a destacar existe la función nativa Either cumple una
    acción similar, pero de manera más limitada.
    <br><br>
</p>

<h3>Algoritmo</h3>

<p>
    Para comenzar con el desarrollo del proyecto es necesario descargar las librerias
    previamente nombradas
    <br><br>
    Luego de las importaciones se genera una variable cuyo contenido especifíca la ruta de
    acceso a la DataSe y otra variable para definir la estructura de la fecha

</p>
<h3>Solucion del ejercicio 9</h3>

<p>
    Para el noveno ejercicio se pidió la actividad del usuario, es decir, su nombre de usuario, su número de seguidores, su 
    número de amigos, los tweets realizados y los retweets realizados. Para encontrar estos datos se siguieron los 
    siguientes pasos: 

    1. En primer lugar, se creó una nueva clase llamada UserTweet, la cual con tiene los datos: username el cual será un 
       string, text que igualmente será un string y por último isRt el cual es de tipo boolean. Esta clase será utilizada 
       más adelante para la obtención de los datos de tweets y retweets de cada usuario. 

    2. En segundo lugar, se creó una función para obtener el promedio de amigos y seguidores de cada usuario, la razón por 
       la que se decidió obtener el promedio es porque el número de amigos y seguidores de un usuario que aparece varias 
       veces dentro de archivo csv varía casi siempre. Para la función primero se especificaron los tipos de datos que 
       recibirá esta función, en este caso serán dos datos el primero es de tipo List[Tuple3[String, Double, Double]], es 
       decir una lista de tuplas. Cada una de las tuplas contendrá tres datos los cuales son string, double y una vez más 
       double. El segundo dato que recibirá la función fue de tipo Boolean. 
    3. Dentro de la función, se creó una función lambda, la cual sirve para calcular el promedio de estudiantes y 
       seguidores, se especifica que recibirá una lista de Doubles, y que debe sumar cada uno de los datos de la lista y 
       dividirlos para el tamaño de esta. 

    4. Seguido a esto se creó un valor el cual contiene una lista de tuplas, dentro de las tuplas existirán dos datos, el 
       primero será el número de seguidores que tiene un usuario y el segundo será el número de amigos. 

    5. Ahora se debe utilizar el dato Boolean que se especificó en la creación de la función, en caso de ser verdadero 
       significa que es un seguidor, por lo que se utilizara el valor de la columna uno de la lista de tuplas creada en el 
       paso anterior, se envían los datos de esta columna a una lista y por último a esta lista se la envía a la función 
       lambda creada en el paso número tres. En caso de que el dato Boolean sea falso significa que es un amigo y no un 
       seguidor, se sigue la misma lógica, pero se utilizara la segunda columna de la lista de tuplas ya que esta contiene 
       los amigos del usuario. 

    6. Después de crear la función que obtendrá el promedio de amigos y seguidores de cada usuario ahora se debe crear una 
       función que separe los tweets de los retweets. Esta función solo recibirá un dato tipo String. A este dato tipo 
       String se le pondrán los comandos toLowerCase para convertirlo en minúsculas y luego el comando startsWith y “rt” 
       entre paréntesis, de esta manera si cumple con esta condición significa que es un retweet y en caso de que no se 
       cumpla significa que es un tweet. 

    7. Se creo un valor que contiene un mapa que tiene como llave un dato con esta estructura (usuario, true) o en su 
       defecto (usuario, false) y como llave el número de veces que se repite esta estructura lo que se puede traducir en 
       el número de tweets y retweets de un usuario. Para explicar esto de una mejor manera se siguen los siguientes pasos:
 
       7.1. Ahora se utiliza la clase creada en el primer paso, se utiliza el comando map y se piden tres datos, el nombre 
            de usuario, sus tweets y una vez más los tweets, pero ejecutado la función creada en el paso seis. 

       7.2. Actualmente tenemos una lista de tuplas que tiene tres columnas, usuario, tweets y un dato Boolean que puede 
            ser true o false. Si es true significa que es un retweets si es false es un tweet. 

       7.3. Utilizando groupBy se agruparon los datos por el nombre de usuario y un dato Boolean. Ahora se tiene un mapa 
            que como llave se tiene la estructura (usuario, true) o (usuario, false) y como llave los tweets que cumplen 
            con esta llave. 

       7.4. Por último, se utiliza map para recorrer cada uno de los datos del mapa y utilizando length se obtiene un mapa 
            que tiene como llave la estructura especificada en el paso anterior y como valor un número que contiene cuantas 
            veces se repitió esta estructura. 

    8. Por último, para crear una lista de tuplas, las cuales contengan los datos requeridos por el problema, para empezar, 
       se utiliza map para traer los datos del usuario, seguidores y amigos. Utilizando groupBy se utiliza se agrupa estos 
       datos por el nombre de usuario de esta manera se crea un mapa que tiene como llave el usuario y como valor una tupla 
       de tres datos con el nombre de usuario, el número de seguidores y el número de amigos. Una vez más utiliza map para 
       crear una lista con el primer dato el nombre de usuario, para el segundo dato se envía la tupla y true a la función 
       del paso dos para obtener el promedio de numero de amigos, para el tercer dato se utiliza una vez más la función de 
       paso dos, pero esta vez se le envía false en lugar de true. Para el cuarto dato se utiliza get para del mapa creado 
       en el paso siete y se pide el valor que cumpla con la estructura (usuario, false) y en caso de que no existe 
       devuelva cero. De la misma manera para el quinto dato, pero la estructura que se pide será (usuario, true).
</p>
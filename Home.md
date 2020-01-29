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
```scala
scala.util.{Try, Success, Failure}
```
<h3>Algoritmo</h3>

<p>
    Para comenzar con el desarrollo del proyecto es necesario descargar las librerias
    previamente nombradas
    <br><br>
    Luego de las importaciones se genera una variable cuyo contenido especifíca la ruta de
    acceso a la DataSet y otra variable para definir la estructura de la fecha
    <br><br>
    Para tener un mejor manejo y organización de la información se crea la case class <b>Tweet</b>
    la cual esta compuesta de 18 listas
    <br><br>
    Posteriormente se modifica la estructura por defecto que tiene la libreria localDateTime por
    la establecida anteriormente y se puebla tweet por lectura de csv.
<br><br>
    Como todo dataset no toda la información se encuentra en una condición optima para trabajar
    o en un formato semejante al resto de la información, es por eso que cuando se realiza
    la lectura de datos se generan dos casos, el primero right en donde se almacena la información
    que cumple con las condiciones y left el cual contiene la información fallida.
    <br><br>
    Para poder acceder al caso right se debe emplear el método <i>collect</i> el cual tiene
    como lógica tomar una función parcial como parámetro y aplicarlo a una colección de datos,
    creando asi otra colección de datos pero con la información que cumple el parametro.
</p>

<h2>Solución de Ejercicios</h2>

<h3>Ejercicio 1</h3>
<p>
    Solución del primer ejercicio
    En el primer ejercicio se requiere obtener los tweets y Re tweets por día del mes, es
    decir, mostrar cuantos fueron enviados cada día durante un mes. En primer lugar, los
    tweets y Re tweets están ambos en la columna text de la base de datos por lo que debemos
    separarlos primero, para esto, después de un cauteloso análisis notamos que los Re tweets
    siempre comenzaban con las letras RT, por lo que gracias a esta característica fue más
    sencillo separarlos. Para esto se siguieron los siguientes pasos:<br>
    1.	Primero se creó un valor que almacene la cantidad de Re tweets con su día
    correspondiente. Se utilizo ListMap para que se almacene todo esto dentro de un
    diccionario, siendo las llaves el día y los valores correspondientes el número de
    Re tweets.<br><br>
    2.	En segundo lugar, se utilizaron los comandos filter y startsWith. El primero servirá
    para seleccionar todos aquellos valores que cumplan con cierta condición y esta condición
    será el segundo comando, el cual sirve para encontrar todos los valores que empiecen con
    una letra o palabra determinada. <br><br>
    3.	Ahora que se tienen todos los Re tweets el tercer paso será obtener el día de cada
    uno de estos para lo que se utilizaron los comandos map y getDayOfMonth. Ya que los
    Re tweets que se obtuvieron antes se almacenaron en una lista se utiliza el comando
    map para recorrer la misma y el comando getDayOfMonth para esta vez obtener el día en
    el que fueron publicados durante ese mes.<br><br>
    4.	En este punto ya se tienen los Re tweets y el día en el que fueron publicados por lo
    que el siguiente paso será asignar cada uno de ellos con su día correspondiente. Para
    esto está el comando groupBy. Este comando juntara todos los Re tweets y su día en un
    diccionario. En este las llaves serán el día y los valores una lista que contiene todos
    los Re tweets que fueron publicados ese día.<br><br>
    5.	En el quinto paso se va a contar cuantos Re tweets se tiene en las listas para de
    esta manera saber al fin cuantos Re tweets fueron publicados ese día. Se utiliza una vez
    más el comando map para recorrer cada valor del diccionario y se le pide que devuelva,
    haciendo uso del comando length, se obtiene el día y el número de valores en cada lista,
    en otras palabras, el día de publicación y el numero correspondiente de Re tweets.<br><br>
    6.	Por último, se utilizan los comandos toSeq y sortWith para ordenar los Re tweets en
    función a la hora del día<br><br>
    La segunda parte de este ejercicio es, de la misma manera, obtener todos los tweets por
    dia del mes. Para esta parte pudimos comprobar que es posible utilizar el mismo código
    con un cambio menor. Al principio del código al momento de separar los Re tweets de
    los tweets, en lugar de utilizar el comando filter (que se utilizó para obtener datos
    que cumplan una condición en específico) se utiliza el comando filterNot que, al
    contrario del anterior, filtra todos los datos que no cumplan con una condición
    especifica. Esta condición fue todos los tweets que comenzaran con las letras RT
    por lo que esta vez tomará todos los tweets en lugar de los Re tweets.
</p>

<h3>Ejercicio 2 </h3>

<p>
    En el segundo ejercicio se nos pidió obtener todos los tweets y Re tweets esta vez por
    hora del dia. La resolución de este ejercicio igual que el anterior pero solo realizando
    un cambio por lo que se lo explicara de manera resumida.<br><br>
    Tomando la resolución del anterior ejercicio en el paso número tres se utilizó el comando
    getDayOfMonth para obtener el dia del mes en el que se publicó el Re tweets. En lugar de
    utilizar este comando se lo sustituirá por getHour, su función es parecida, pero este
    extraerá la hora del dia en el que fue publicado el Re tweet y no el día del mes.
<br><br>
    En la segunda parte del ejercicio para obtener la hora y el número de tweets publicados,
    una vez más la resolución será la misma que en el primer ejercicio. Se reemplaza el
    comando filter por filterNot para obtener los tweets en lugar de los Re tweets y el
    comando getDayOfMonth por getHour para obtener la hora del dia en lugar del día del
    mes.
</p>

<h3>Ejercicio 3</h3>

<p>
    El tercer ejercicio solicita enlistar las aplicaciones con las que se realizo los tweets,
    al momento de aplicar la lógica del segundo ejercicio con la sustitución de
    tweet.tieme.getHour por tweet.source puesto que la información necesaria se encuentra en
    la columna source, se reconoció la existencia de una url dentro del String<br><br>
    Para solventar este contratiempo se procedió a dividir la lista con el método <i>Split</i> ,
    el cual separa un String en arreglos en función de un carácter el cual establece el
    usuario, en este caso “>”. Una vez separado los datos la lista pasa a convertir en un
    arreglo por lo que se puede acceder a la posición (1), el cual contiene el nombre de la
    aplicación que se uso para publicar el tweet más el carácter “</a>”, para eliminar los
    caracteres sobrantes se empleó el método <i>replace</i> el cual cambia una serie de
    caracteres por otro en este caso un espacio vacío.
</p>

<h3>Ejercicio 4</h3>
<p>
    En el problema número cuatro se requería obtener la distribución de hashtags, es decir,
    cuantos tweets tienen un hashtag, cuantos tienen dos, etc. Estos datos se pueden obtener
    de la columna llamada entities_str del archivo ods.csv. En esta columna se encuentran
    datos en formato json y contiene los datos de cada tweet, sus hashtags, si existió una
    mención, si contuvo fotos y/o videos o si habían urls. Para solucionar este problema se
    siguió la siguiente ruta:<br><br>
    1.	Para empezar, se necesitan obtener los hashtags existentes en la columna entities_str
    por lo que se utiliza el comando map para recorrer los datos de la lista de tuplas llamada
    values que contiene todos los datos del archivo csv, se utiliza ujson.read y entre
    paréntesis entitiesStr para de esta manera especificar que se necesitan los datos
    de esta columna y que están en formato json.<br><br>
    2.	Ahora que se accedió a la columna entitiesStr se utiliza obj y entre paréntesis
    “hashtags” con esto se obtienen los datos del objeto “hashtags” dentro de cada json, es
    decir, con esto se obtiene cada hashtag existente en cada tweet.<br><br>
    3.	Una vez que se obtuvieron los hashtags de cada tweet se utiliza el comando arr para
    que todos los hashtags se almacenen en un arreglo y se utiliza length para contar el
    tamaño de cada arreglo. A través esto se lograron obtener el número de hashtags que
    existen en cada uno de los tweets.<br><br>
    4.	El siguiente paso fue los tweets en función de la cantidad de hashtags que posee,
    para esto, se utilizó primero el comando groupBy para enviar todos los datos a un
    diccionario, el cual contiene como llave el número de hashtags que pueden contener los
    tweets y como valor una lista con los tweets que cumplen con esa cantidad de hashtags.
    <br><br>
    5.	Por último, se utiliza los comandos map y length, utilizando el map para recorrer
    el diccionario se obtiene la llave (que contiene el número de hashtags que contiene cada
    tweet) y como valor en lugar de la lista que contenía los tweets, se utiliza length para
    obtener el tamaño de dicha lista.<br><br>
</p>
<h3> Ejercicio 5, 6 y 7</h3>
<p>
    Para los siguiente tres ejercicios los cuales son: la distribución de menciones,
    distribución de urls y distribución de menciones, se puede utilizar la misma lógica del
    cuarto ejercicio (la distribución de hashtags) lo que va a diferir de un problema a otro
    va a ser el objeto que se va a llamar. En el paso numero dos se especifica que se utiliza
    el comendo obj y se escribió “hashtags” entre paréntesis, en el caso de la distribución
    de menciones en lugar de escribir<br><br>
    hashtags se lo reemplazará por “user_mentions”, en el caso de los urls se lo sustituirá
    por “urls” y por último en el caso de la distribución de media se utilizará “media”.
    <br><br>
    Cabe recalcar que en la distribución de media existe una particularidad, el objeto
    no pertenece a la estructura por defecto del json y solo existe cuando es utilizado,
    por lo que obtenemos una excepción de scala, para resolver esto se utilizar las
    librerías: Try, Success y Failure, las cuales existen específicamente para resolver
    excepciones. Para implementar esto se utilizó la siguiente ruta:<br><br>
    1. Se escribió Try seguido de llaves encerrando todo desde ujson hasta length, para de
    esta manera obtener una lista con Success y Failure.<br><br>
    2. En segundo lugar, se utiliza map y case, para de esta manera especificarle al programa
    que en caso de recibir un Success devuelva el dato que se obtuvo y en caso de obtener un
    Failure devuelva un 0, ya que esto significaría que el tweet no contiene media.<br><br>
</p>
<h3>Ejercicio 8</h3>
<p>
    El coeficiente de correlación de Pearson es una prueba que identifica la relación entre
    dos entidades y se mide mediante los valores de -1 a 1, los cuales pueden ser
    interpretados como:<br><br>
    R= 0 no existe una relación<br><br>
    0< r <0.25: La relación es minúscula o insignificante<br><br>
    0.25< r <0,50: La relación es débil<br><br>
    0,50< r <0,75 la relación es media<br><br>
    0.75< r <1 La relación es fuerte<br><br>
    R= 1 La relación es perfecta<br><br>
    Para poder realizar esta prueba, primero se debe determinar las variables a validar,
    en este caso se quiere saber que correlación existe entre los seguidores que tiene un
    usuario (Followers) y sus amigos (Friends). Una vez hallado esto se procede a obtener
    los datos marginales que son la suma de todos los miembros de las columnas por separado
    y divididas por el tamaño de la columna<br><br>
    Como se puede ver en la ilustración se procedió a hacer un mapeo del dataset en las
    columnas userFriendsCount y userFollowersCount los cuales contienen la cantidad de
    amigos y seguidores que tienen los usuarios con el fin de sumarlos, luego se procedió
    a dividirlos por la longitud total de la tabla la cual se puede obtener con la
    sentencia values.length. Finalmente, la sentencia toDouble se usa para transformar
    los resultados de enteros a decimales con el fin de no alterar la ecuación. Si no se
    usa esto, el resultado se redondearía a un entero, perdiendo precisión en la formula.
    <br><br>
    Una vez obtenidos los marginales se procede a calcular la desviación de cada columna,
    para esto se aplica la siguiente lógica:<br><br>
    Primero se realiza un mapeo de las columnas para elevar al cuadrado todos sus valores y
    sumarlos con la sentencia <i>values.map(tweet =>math.pow(tweet.nombreColumna,2).sum)</i>
    , el resultado de esta operación pasará a llamarse numerador con el fin facilitar la
    explicación del ejercicio. Luego se obtiene la longitud de la tabla y se le resta el
    cuadrado del marginal correspondiente con el código
    <i>values.length.toDouble – math.pow(marginal,2)</i>, el valor obtenido se llamará denominador.
    Después se procederá a dividir el numerador con el denominador y el resultado se le
    aplica una raíz cuadrada con la herramienta math.sqrt.<br><br>
    Seguidamente, es necesario saber la variación conjunta de las variables aleatorias con
    respecto a sus medias, es decir, la covarianza, para esto se procede a realizar un map
    con la intención de multiplicar cada valor de la columna userFriendsCount con la columna
    userFollowersCount y sumar los resultados para posteriormente dividirla por el tamaño de
    la tabla a la cual se le resta el producto de los marginas<br><br>
    Finalmente, para encontrar el coeficiente de correlación de Pearson se divide la
    covarianza por el producto de las desviaciones.
</p>

<h3>Ejercicio 9</h3>

<p>
    Para el noveno ejercicio se pidió la actividad del usuario, es decir, su nombre de usuario, su número de seguidores, su <br>
    número de amigos, los tweets realizados y los retweets realizados. Para encontrar estos datos se siguieron los
    siguientes pasos:
    <br><br>
    1. En primer lugar, se creó una nueva clase llamada UserTweet, la cual con tiene los datos: username el cual será un
    string, text que igualmente será un string y por último isRt el cual es de tipo boolean. Esta clase será utilizada
    más adelante para la obtención de los datos de tweets y retweets de cada usuario.
    <br><br>
    2. En segundo lugar, se creó una función para obtener el promedio de amigos y seguidores de cada usuario, la razón por
    la que se decidió obtener el promedio es porque el número de amigos y seguidores de un usuario que aparece varias
    veces dentro de archivo csv varía casi siempre. Para la función primero se especificaron los tipos de datos que
    recibirá esta función, en este caso serán dos datos el primero es de tipo List[Tuple3[String, Double, Double]], es
    decir una lista de tuplas. Cada una de las tuplas contendrá tres datos los cuales son string, double y una vez más
    double. El segundo dato que recibirá la función fue de tipo Boolean.
    3. Dentro de la función, se creó una función lambda, la cual sirve para calcular el promedio de estudiantes y
    seguidores, se especifica que recibirá una lista de Doubles, y que debe sumar cada uno de los datos de la lista y
    dividirlos para el tamaño de esta.
    <br><br>
    4. Seguido a esto se creó un valor el cual contiene una lista de tuplas, dentro de las tuplas existirán dos datos, el
    primero será el número de seguidores que tiene un usuario y el segundo será el número de amigos.
    <br><br>
    5. Ahora se debe utilizar el dato Boolean que se especificó en la creación de la función, en caso de ser verdadero
    significa que es un seguidor, por lo que se utilizara el valor de la columna uno de la lista de tuplas creada en el
    paso anterior, se envían los datos de esta columna a una lista y por último a esta lista se la envía a la función
    lambda creada en el paso número tres. En caso de que el dato Boolean sea falso significa que es un amigo y no un
    seguidor, se sigue la misma lógica, pero se utilizara la segunda columna de la lista de tuplas ya que esta contiene
    los amigos del usuario.
    <br><br>
    6. Después de crear la función que obtendrá el promedio de amigos y seguidores de cada usuario ahora se debe crear una
    función que separe los tweets de los retweets. Esta función solo recibirá un dato tipo String. A este dato tipo
    String se le pondrán los comandos toLowerCase para convertirlo en minúsculas y luego el comando startsWith y “rt”
    entre paréntesis, de esta manera si cumple con esta condición significa que es un retweet y en caso de que no se
    cumpla significa que es un tweet.
    <br><br>
    7. Se creo un valor que contiene un mapa que tiene como llave un dato con esta estructura (usuario, true) o en su
    defecto (usuario, false) y como llave el número de veces que se repite esta estructura lo que se puede traducir en
    el número de tweets y retweets de un usuario. Para explicar esto de una mejor manera se siguen los siguientes pasos:
    <br><br>
    7.1. Ahora se utiliza la clase creada en el primer paso, se utiliza el comando map y se piden tres datos, el nombre
    de usuario, sus tweets y una vez más los tweets, pero ejecutado la función creada en el paso seis.
    <br><br>
    7.2. Actualmente tenemos una lista de tuplas que tiene tres columnas, usuario, tweets y un dato Boolean que puede
    ser true o false. Si es true significa que es un retweets si es false es un tweet.
    <br><br>
    7.3. Utilizando groupBy se agruparon los datos por el nombre de usuario y un dato Boolean. Ahora se tiene un mapa
    que como llave se tiene la estructura (usuario, true) o (usuario, false) y como llave los tweets que cumplen
    con esta llave.
    <br><br>
    7.4. Por último, se utiliza map para recorrer cada uno de los datos del mapa y utilizando length se obtiene un mapa
    que tiene como llave la estructura especificada en el paso anterior y como valor un número que contiene cuantas <br>
    veces se repitió esta estructura.
    <br><br>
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

<h3>Ejercicio 10</h3>
<p>
    El décimo ejercicio pide obtener el número de veces que un usuario haya sido mencionado 
    en un tweet. Para esto es necesario usar el método flatmap el cual combina el 
    funcionamiento de un método map con el método flatten, con esto se procede 
    a realizar una lectura del json utilizando la lógica de los ejercicios 4 al 6 
    hasta la conversión a arreglo llamando<br><br>
    al objeto “user_mentions” . Se procede a realizar otro map para poder convertir el 
    arreglo en un objeto, acceder al objeto “screen_name”, agrupar los datos según este, 
    convirtiéndolo en un diccionario y crear un archivo temporal en el que se encuentre la 
    llave del diccionario y su longitud
</p>
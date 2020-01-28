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

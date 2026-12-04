# Ejercicio-4-Proyecto-EDA-con-Python-Enrique-Villanueva
Ejercicio 4: "Proyecto EDA con Python" para el curso de Data Analysht de "ThePower"
PROYECTO 4: ANÁLISIS EDA CON PYTHON.

En este readme se detallan las especificaciones, pasos y análisis del proyecto relativo al Tema 8, se analizan dos bases de datos, una sobre una campaña de captación de clientes de un banco y la segunda información demográfica de los clientes de la citada sucursal.

ELEMENTOS DE LA CARPETA:
En la carpeta encontraran los siguientes elementos:
	-Carpeta con los citados archivos en bruto
	-Los archivos anteriores tras un proceso de limpieza y análisis
	-Archivo Jupyter Notebook con el proceso paso a paso
	-Archivo Python con el proceso anterior de manera genérica (Necesario tener instalado Python 3.14.7 para abrirlo)
	-Archivo README con las especificaciones y pasos del proyecto
  -Archivo PDF con el análisis descriptivo del proyecto, lo adjunto en PDF ya que en el README no me deja insertar los gráficos como imagen.

MEDIOS USADOS:
Se ha usado el programa Visual Studio Code, utilizando en este “Jupyther Notebook” con las librerías “Panda”, “Numpy” y “Matplotlib”. Para una visión más cómoda de los datos he usado una herramienta integrada en “Jupyther”, llamada “Data Wrangler”, así puedo abrir los datos en una pestaña adicional sin que se me llene las salidas del documento original y tener que scrolear mucho para ver el código anterior y posterior.
Para corregir errores en el código me he ayudado de la IA implementada en el programa, “Copilot” y para buscar información y documentación sobre la librería “Matplotlib” y su uso para generar gráficos, ya que no venía explicado en el temario del curso, he usado “Gemini”.

PASOS SEGUIDOS:
-Primero importamos las librerías PANDAS y NUMPY, necesarias para la manipulación de los datos
-Importaremos los archivos, primero el CSV que recibirá el nombre de "df_campaña", en el cual usaremos la primera fila como encabezado de la tabla y la columna 23, relativa al ID, como índice y posteriormente el excell, el cual al ser 3 hojas dentro de un libro deberemos especificar que queremos importarlas todas, colocaremos la columna de ID del cliente como índice, la primera fila como encabezado de la tabla y recibirá el nombre de "df_clientes".

LIMPIEZA
Archivo “bank-additional.csv”
-Empezaremos con el archivo de la campaña de captación, para hacernos una idea de los datos que tenemos comprobaremos cuantas filas y columnas tiene (43000 filas y 23 columnas) a la vez que miraremos el tipo de datos que contiene cada una (Unnamed: 0 int64,  age float64, job str ,marital str,  education str,  default float64, housing float64, loan float64, contact str, duration int64, campaign int64, pdays int64, previous int64, poutcome str, emp.var.rate float64, cons.price.idx str, cons.conf.idx str, euribor3m str, nr.employed str, y str, date str, latitude float64, longitude float64, dtype: object). Teniendo en cuenta los tipos de datos que hay en cada columna, antes de iniciar el análisis vamos a hacer varias acciones de limpieza y conversión.
	-Borraremos la columna “Unnamed:0”, ya que se nos ha autogenerado al tener el CSV un espacio al principio y no nos aporta información alguna ya que ya tenemos el índice con el .
	-Cambiaremos la columna “age” a números enteros, porque en la edad no hay decimales. Lo mismo haremos para “default”, “housing” y “loan” ya que estos son codificaciones booleanas para sí o no usando 0 o 1.
	-Cambiaremos las columnas “cons.price.idx”, “cons.conf.idx” y “Euribor” a número decimal, ya que habla de precios y aparece como texto y después nos será más complicado hacer las operaciones aritméticas. Para esto al principio me ha dado error ya que el decimal estaba expresado con una coma “,” y Pandas lo reconoce cuando hay un punto “.”, es por tanto que he tenido que cambiar las comas por puntos y después convertirlo a “float64”.
	-Tras los cambios las columnas quedarían de la siguiente manera: age Int64, job str, marital str, education str, default Int64, housing Int64, loan Int64, contact str, duration int64, campaign int64, pdays int64, previous int64, poutcome str, emp.var.rate float64, cons.price.idx float64, cons.conf.idx float64, euribor3m float64, nr.employed str, y str date str, latitude float64, longitude float64. El “nr.employed” no lo cambiamos porque entendemos que es el número del empleado que ha contactado con el cliente y por tanto lo entenderíamos como nombre.
- Las columnas finales en las que salen Latitud y Longitud las vamos a unir en una misma que sea “Ubicación”, para tener una visión más clara con menos columnas. Tras unirlas en forma de Tupla en una columna recién creada, eliminamos las independientes.
-Calculamos también los datos faltantes y obtenemos lo siguiente: age 5120, job 345, marital 85, education 1807, default 8981, housing 1026, loan 1026, contact 0, duration 0, campaign 0, pdays 0, previous 0, poutcome 0, emp.var.rate 0, cons.price.idx 471, cons.conf.idx 0, euribor3m 9256, nr.employed 0, y 0, date 248 y  location 0. 
-Y por último hemos calculado si había alguna fila repetida, pero hemos podido comprobar que no hay ninguna.

Archivo “customer-details.xlsx”
-En segundo lugar, tras haber cargado las 3 hojas del archivo Excell sobre los datos demográficos de los clientes de la entidad bancaria, lo primero que haré será convertir cada una de las hojas en sendos Dataframes y ver su contenido.
-Viendo que las columnas son iguales para los 3 Dataframes, para facilitarnos la limpieza y análisis lo que haré antes de empezar será unirlas de manera vertical. Lo he hecho con el método “.concat”.
-Tras esto he eliminado la columna “Unnamed:0”, ya que como en el archivo anterior se ha generado sola al haber un vacío y por tanto no nos aporta ninguna información. A parte de que como índice tenemos el ID del cliente, que nos han dicho que es personal.
-Con este archivo repetimos lo mismo que hicimos con el anterior, primero usando el “.shape”, para conocer el alcance de la base de datos que tenemos (43.170 filas y 5 columnas) y posteriormente el “.dtypes” para conocer el tipo de datos que hay en cada columna (Income int64, Kidhome int64, Teenhome int64, Dt_Customer datetime64[us], NumWebVisitsMonth int64 y dtype: object). En este caso están todos en su formato correcto.
-Obtendremos también el total de valores nulos (no se encuentran) y los duplicados (tampoco los hay).
-Podría haber combinado los dos archivos, los datos de la campaña y los datos de los clientes, para hacer un análisis más profundo sobre los clientes del banco, pero no tendría mucho sentido ya que los datos son de los años 2012, 2013 y 2014 y la campaña se realizo entre 2016 y 2019. Entonces no iba a haber datos compartidos y si hubiera alguna ID repetida no sería real y por tanto nos conduciría a un análisis erróneo.

ANÁLISIS
Archivo “bank-additional.csv”
-Una vez habiendo limpiado todos los datos, vamos a comenzar con el análisis del primer documento. Para ello lo primero que hacemos para tener una visión general es extraer los principales estadísticos. Usando “.describe().T” he obtenido estos y con esta información ya he empezado a sacar conclusiones.
-Con respecto a la distribución por edad de las personas llamadas, primero he realizado un reparto en 9 grupos de edad con porcentajes ya que son conteos desiguales y es más visual en el conjunto de datos. Tras esto he usado la información obtenida para generar un gráfico de barras, con “.plot”.
-He hecho lo mismo descrito anteriormente para saber la cantidad de gente que ha suscrito algún servicio o no, lo he calculado en porcentaje y he generado un gráfico en este caso circular debido ha que solo había dos variables cualitativas.
- Ya sabiendo la media en general de la duración de las llamadas, he usado el “.groupby” para saber cuál era la media de las llamadas cuando un cliente compraba algún producto o cuando lo rechazaba, viendo gran diferencia en esta.
-Usando el método descrito en el párrafo anterior he calculado también la media de cuantas veces se le ha contacto a un mismo cliente hasta saber su resultado final, si contrataba o no algún producto.
-Siguiendo con los agrupamientos he calculado el conteo en porcentajes, ya que no todos habían hecho el mismo número de llamadas, del rendimiento de los comerciales. Consiguiendo saber el porcentaje de ventas o rechazos y la duración media de sus llamadas.
-Con la información anterior he generado un gráfico más complejo, de barras con una línea de tendencia, para ilustrar los datos anteriores de manera conjunta.
Archivo “customer-details.xlsx”
-En este caso no hemos tenido que limpiar muchos los datos, ya que la base estaba bastante bien, entonces comenzamos el análisis con el “.describe().T”, para conocer de un vistazo los mayores estadísticos de los valores con los que trabajamos.
-Ya que tenemos el número de clientes totales, con “.shape”, obtenemos los clientes por años, ya que como sabemos cada fila es un cliente y no hay duplicidades.
-Se calcula la media de ingresos por año, usando un “.groupby” y como la columna de la fecha está en tipo fecha se extrae el año con “.dt.year”. Y tras esto se usa el “.plot” para crear un gráfico circular.
-Para ver la mediana de ingresos según la cantidad de hijos que el cliente tiene a su cargo, y ver si hay relación en estas dos variables, primero he definido una función la cual suma la columna de “Kidhome” y la de “Teenhome” por cada línea, es decir sumamos de cada cliente la cantidad de niños y de adolescentes que tiene para catalogarlo según el resultado, si la suma da 1: un hijo, si da 2: dos hijos, si da 3 o más: Familia numerosa y si en cambio da 0 asumimos que no tiene hijos. Esto se vuelca en una fila de más en el Data frame.
-Con la información de la línea anterior se ha calculado la mediana agrupando la fila de ingresos anuales y la mencionada anteriormente, tras esto he ordenado las categorías para con un orden lógico para que Panda no lo haga alfabéticamente, que es una cosa que me he dado cuenta que hace por defecto si no le digo lo contrario, y he generado un gráfico de barras, como la realidad es que no hay mucha diferencia para que sea más fácil de visualizar he añadido las etiquetas en la parte superior de cada barra.

-Aunque las bases de datos que se nos han entregado para este proyecto son muy extensas y dan para analizar muchos factores económicos, esto ha sido todo lo que mis escasos conocimientos de economía y mi tiempo me han permitido hacer. Creo haber cumplido con todos los requisitos de la tarea, he podido poner en práctica todo lo aprendido en la teoría, y más cosas como por ejemplo los gráficos, y aunque en ocasiones los fallos de código me han frustrado un poco puedo decir que lo he llegado a disfrutar.



ANÁLISIS DESCRIPTIVO
En la primera base de datos tenemos un registro de llamadas realizado en una campaña de captación de clientes para una entidad bancaria de Portugal, en esta se realizaron 43.000 llamadas en el tiempo comprendido desde el 1 de abril de 2015 al 9 de septiembre de 2019. 
La media de la edad de los potenciales clientes fue de 39,97 años, siendo el más joven de 17 años y el más mayor con 98 años. 
Como podemos ver en el siguiente gráfico el grupo de edad donde mayor incidencia hay es el comprendido entre las edades 26-35 años (34,50%), seguido por el de 35-45 (28,45%).



El tiempo medio de llamada fue de 257 segundos, es decir 4 minutos con 28 segundos. Este tiempo sirvió para que 4844 personas se suscribieran a algún producto de los que ofrecía la sucursal, pero 38.156 no lo hicieron.
Se pueden ver diferencias en el tiempo de las llamadas según si los clientes contrataban algún servicio o no, en caso de que si lo contrataran la duración ascendía a 551 segundos, 9 minutos con 18 segundos, y en el caso contrario se mantiene alrededor de la media general con 220 segundos, 3 minutos con 66 segundos. Datos a tener en cuenta para ver si a cuanto más tiempo aguantan a los comerciales, más les convencen.
Al contrario de lo que podríamos pensar un mayor número de contactos de media implica negativa del cliente, aunque sea por poco, siendo la media de contactos para no suscribir ningún producto de 2,63 veces y 2,05 veces para una respuesta afirmativa. Puede ser un punto de mejora para no “agobiar” a los clientes en futuras campañas.
En cuanto al rendimiento de los 11 empleados que han hecho la campaña podemos ver este gráfico en el cual se detallan el porcentaje de productos contratados y el número de rechazos, junto a la media de los minutos de llamadas.
 
Se calcula el porcentaje ya que no todos los trabajadores han llamado el mismo número de veces. Aquí podemos ver como la personas que más tiempo de media estuvo hablando con los clientes no fue la que más vendió.

En la segunda base de datos, podemos encontrar un registro de clientes con algunos datos demográficos sobre comportamiento financiero y cargas familiares separados por años, según su incorporación como clientes de la empresa. En total en 3 años tenemos 43.170 clientes, 20.115 en 2012, 8.965 en 2013 y 14.090 en 2014.
El ingreso medio por cliente fue de 93.227 euros anuales en los tres años, pero si hacemos la media por año la realidad es que está bastante igualado, como podemos ver en este gráfico, dándole así una estabilidad de ingresos anual al banco siendo esto una muy buena señal. El mínimo dinero que ingreso un cliente fue 5.841 y el máximo 180.802 euros.
En cuanto a las visitas que recibió al mes la página web del banco podemos decir que la media de la gente lo hizo unas 16 veces al mes, siendo los que más hasta 32, la media es bastante buena llegando a la conclusión que un cliente lo suele hacer una vez cada dos días, pero habría que ver porque hay un pico tan alto, si es porque el cliente trabaja mucho con su dinero o porque puede faltarle información o la página ser difícil de usar y por tanto que aumente tanto su consulta.
En cuanto a los hijos de los clientes, una cosa a valorar, podemos deducir según se aprecia en este gráfico es que, aunque no haya mucha diferencia entre la cantidad de hijos y el poder adquisitivo de las familias, sí que podemos apreciar como aquellas familias con 3 o más hijos, lo que llamamos familias numerosas, son las que de mediana más dinero ingresan al año. Punto para tener en cuenta en una posible campaña futura de captación de clientes.
 

AUTOR:
Enrique Miguel Villanueva Viamonte.
El autor declara que no existe ningún conflicto de interés en la realización del trabajo.


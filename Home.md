# Quickight 

## Administrar permisos perfiles:

Primero dirigirse a administrador de perfiles:

![image](https://github.com/user-attachments/assets/e4d5cb0b-f56f-4532-ab5b-36e03401bd09)

administrar activos:

![image](https://github.com/user-attachments/assets/a3bf85d7-3095-470e-b8e4-f907d82bbf10)

un activo son los componentes que se pueden crear en quicksight, tales como:

Conjunto de datos: Son las conexiones a las bdd, en este caso mysql.

Análisis: Es el lugar donde se crean los paneles.

Paneles: Es donde se pueden ver los paneles creados y extraer los id´s para guardar en la paramétrica  

buscar usuario dueño de los activos:

![image](https://github.com/user-attachments/assets/72589c9f-6e83-4dcc-b3d3-c8cfcc30352b)

seleccionar los activos que se desean compartir y presionar en transferir: 

![image](https://github.com/user-attachments/assets/d170d718-9c27-461e-b112-b61d2cf48cd9)

escribir el usuario al que se desean compartir y realizar la acción:

![image](https://github.com/user-attachments/assets/f9063ac2-37d8-4993-b808-ae49921b082a)

## Conjuntos de datos:

Son las conexiones a las distintas bases de datos, en este caso mysql, para realizar una nueva conexión presionar en nuevo conjunto de datos y luego en MySql:

![image](https://github.com/user-attachments/assets/a1de523d-9ba8-40da-b8e9-6ea2afc1ec39)

escribir los datos de conexión a la base de datos, importante dejar deshabilitado el ssl.

Luego presionar en consulta sql personalizada:
![image](https://github.com/user-attachments/assets/aeae3a76-1ae3-4a1c-8f65-1510062cd1c7)

Posteriormente saldrá la opción para agregar la consulta sql, para agregar parámetros a la consulta se agregan de la siguiente forma: <<$cliente>>, como se ve en la imagen: 
![image](https://github.com/user-attachments/assets/c238e330-54d1-44fd-bad8-98b3daf9ae72)

Para que el parámetro funcione se debe agregar uno nuevo:

![image](https://github.com/user-attachments/assets/72a8c761-f1f1-43ce-a3ba-52144bd2a168)

Para crearlo debe ser una cadena con valores multiples, también es necesario agregarle valores de ejemplos:

![image](https://github.com/user-attachments/assets/64c575d0-3bc1-48b8-b171-68e9971cd44d)

## Análisis:

En la sección de análisis es donde se construyen los paneles con la data obtenida en los conjuntos de datos, los panales del seller center están en el análisis "Ventas Seller Center":

![image](https://github.com/user-attachments/assets/158a10f4-fce0-41b2-8b0b-a98967b0b629)

para usar un conjunto de datos se debe presionar en datos -> Agregar nuevo conjunto de datos:
![image](https://github.com/user-attachments/assets/f54486e2-db68-422c-b9b4-bf9b4108078f)

Posteriormente se debe buscar el conjunto de datos creado anteriormente e insertarlo.

Para mostrar los datos se debe presionar en visualizar y en agregar elemento visual:

![image](https://github.com/user-attachments/assets/b77e40b0-50bf-46b5-9458-7afad590af93)

Se pueden agregar tablas, gráficos entre otros, es importante destacar que la data seleccionada previamente es la que va a nutrir este elemento visual:

![image](https://github.com/user-attachments/assets/536df8a4-82e4-49e9-9703-89a15d462a74)

Para agregar data se puede arrastrar los campos que se quieren mostrar en el elemento visual:

![image](https://github.com/user-attachments/assets/69b62cf1-f078-4031-a2e2-422bb13c9610)

En caso de que el conjunto de datos sea una consulta con parámetros, se deben agregar parámetros de ejemplo para que aparezca información en el elemento visual, de forma similar a los pasos anteriores:

![image](https://github.com/user-attachments/assets/16d96d04-b8b6-456f-9c7b-ab2046d817fe)

![image](https://github.com/user-attachments/assets/003d7fe7-6b6e-4d0a-924a-a21d9ccd0995)

Es posible crear un campo calculado con campos del conjunto de datos para realizar operaciones como sumas promedios o lo que se desee:

![image](https://github.com/user-attachments/assets/23b57345-9c4c-4374-ad71-bd519705d04c)

También es posible crear filtros, estos filtros pueden afectar tanto a un elemento visual en especifico o a todos los elementos visuales de la hoja que tengan el valor del filtro creado. Para crear un filtro se debe presionar un elemento visual y luego presionar en filtros:

![image](https://github.com/user-attachments/assets/6dacd6b5-6abd-4fb0-9ec1-ff84e4978511)

En agregar le saldrá como opción los campos del conjunto de datos del elemento seleccionado, una vez elija uno le saldrá en la lista de filtros, luego en los tres puntos presionar en editar y saldrá la siguiente ventana:

![image](https://github.com/user-attachments/assets/a4780712-4e8d-491c-b167-d7f4894b3305)

En esta ventana se puede configurar si el filtro afecta a solo el elemento visual seleccionado o todos los elementos visuales que contengan el campo seleccionado para crear el filtro, a la vez se le pueden asignar valores, el tipo de filtro y otras configuraciones, generalmente no es necesario editar el filtro creado.

Para publicar el análisis en un panel se debe presionar en publicar y luego en panel existente, en caso de que se quiera crear un nuevo panel tocaría seleccionar la otra opción:

![image](https://github.com/user-attachments/assets/224355df-c5ab-4971-91ca-bcd4fd75ffca)

Luego presionar en el panel indicado, que sería el del seller center:

![image](https://github.com/user-attachments/assets/1b1c909a-df4d-4b50-88c2-b151c041556f)

Se pueden seleccionar las hojas que se quieren publicar, pero ya vienen seleccionadas las hojas que se están utilizando actualmente en el seller center, en caso de que se quiera agregar otra, hay que presionar en el checkbox de la hoja:

![image](https://github.com/user-attachments/assets/e315db51-cf75-4c1c-a9b4-4e893bf76d49)

Luego bastaría presionar en publicar para mostrar los cambios del análisis en el panel del seller.

# Paneles:

En la sección de paneles se muestran todos los paneles creados a partir de los análisis, en este caso presionamos el del seller center:

![image](https://github.com/user-attachments/assets/b35e977b-ea04-490c-abbe-cb3ba072a142)

Aquí se puede ver como se visualiza el panel y obtener los ids para agregar en la paramétrica de quicksight en mongodb:

![image](https://github.com/user-attachments/assets/f9d979b5-68ea-40c9-8bcb-2e812065f742)

![image](https://github.com/user-attachments/assets/b05633ef-245b-453e-af0d-52c707620191)
 





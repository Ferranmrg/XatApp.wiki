### Bienvenido a  Incense
## La aplicaciones mensajería que emociono a Vin Gasolina
***


### 1.Introducción

Incense es una aplicación de mensajería con envío temporal, es decir, que los mensajes que envíes llegarán <br />
al usuario deseado, que lo podrá leer durante un periodo de tiempo determinado, más tarde, este mensaje se autodestruirá <br />

###2.Desmontando la App

La parte de Backend de Incense se monta sobre Parse, la Lógica está programada en Java , nativa para Android.

##Login

El login se implementa mediante la clase ParseUser de Parse, realizando comprobaciones tanto en la creación de nuevos usuarios <br />

##Ventana principal

Consiste en una vista con dos pantallas, una para recibir y leer mensajes y otra para ver tus amigos <br />

#Inbox

Se carga de forma dinámica con los mensajes ordenados por fecha de recepción (mas recientes a mas antiguas) <br />
cuando seleccionas un mensaje, se abre una ventana para visualizar el contenido de forma detallada <br />

#Friends

Se carga la lista de amigos del usuario, cuando seleccionas a uno, se despliega el menú para poder enviar mensajes a dicho usuario. <br />

## Menú

Consta de dos opciones , LogOut y añadir amigos. Para añadir nuevos amigos se carga la lista con todos los usuarios registrados en la app, luego solo tienes que seleccionar al usuario deseado <br />

## Notificaciones

Punto fuerte de la App, al recibir un mensaje se despliega una notificación con el nombre del usuario que lo envia y una de las tres posibles opciones : Image, Draw o el contenido del texto del mensaje.

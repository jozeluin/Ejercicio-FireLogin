# 16-17 Refactor y Diseño #
Vamos a cambiar un poco el diseño.  En activity_login.xml, quitamos el cuadrado rojo lo quitamos
y le ponemos una imagen nueva, una de Firebase. Vamos a colcar un degradado detras de la imagen. Colocamos una vista "View", que es la mas
sencilla que existe. Va encima de la imagen. Creamos un drawable resource, llamado bg_login.xml. Aqui cambiamos el selector por shape,
colocaremos un gradiente:
````html
<?xml version="1.0" encoding="utf-8"?>
<shape xmlns:android="http://schemas.android.com/apk/res/android">
    <gradient
        android:startColor="#AA7037DB"
        android:centerColor="#8D123E8A"
        android:endColor="#8DC494E9"
        android:type="linear"
        android:angle="270"
        />

</shape>
````
 Una vez hecho, en el componente view se va a "background", y se coloca el que hemos creado "@drawable/bg_login".
Cambiamos el background del TextImputLayout en blanco para que destaque. 
Ahora cambiaremos que el scroll en vez de ser vertical sera horizontal, y en vez de ser botones normales seran "FloatingActionButton".
Pero el de facebooks se hace un poco diferente, lo explicaremos despues. Crearemos dos linearLayouts mas, uno vertical que contenga
los otros dos que seran horizontales. Vamos creando y jugando con linearsLayout para ir colocando los elementos. 
Hay que fijarse que en los floatingButtons, la imagen va en la propiedad src.

Ahora vamos ha modificar la programacion del boton de facebook 21:40
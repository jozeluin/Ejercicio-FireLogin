# 13-18 Login/Registro con Twitter #
En Firebase agregamos Twitter. Hay que agregar clave y secreto. Tenemos que ir a la parte de desarrollador de Twitter que es developer.twitter.com/en/apps
.Le damos a createApp-Basic-FreeAccount- y tenemos que decir por que quieres la cuenta de developer, 250 caracteres y damos a submit.
En settings colocamos nuestro nombre. Despues para comenzar vamos al Dashboard normal, y le damos al simbolo de llave "keys and tokens". Y le tenemos
que dar dentro de Consumer Keys. Le damos a Regenerate, y en la pantalla siguiente nos sale lo que necesitamos, la clave de api y el secreto de api.
Y ya esta habilitado.

Y hacemo lo mismo de siempre,
- Agregamos boton
- El boton activa funcion en loginViewModel
- En esa funcion creamos corutina que activa en el autervice otra funcion  
- Creamos la funcion en AuthService que activa un provider con un build
- Ese provider lo llevamos a la funcion  initRegisterWithProvider(activity,provider)

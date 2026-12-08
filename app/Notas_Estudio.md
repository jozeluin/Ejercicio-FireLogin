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

Ahora vamos ha modificar la programacion del boton de facebook.
Vamos hacer un pequeño cambio en la programacion que activa el boton del facebook. 

Con la instruccion "LoginManager.getInstance()", con esto accedemos a todos los atributos del boton sin el boton. LoginManager lo da la libreria
de facebook. Antes  binding.btnLoginFacebook.registerCallback(callbackManager... pues desde registerCallback se lo colocaremos al LoginManager:
````kotlin
  LoginManager.getInstance().registerCallback(callbackManager,
            object : FacebookCallback<LoginResult> {
                override fun onCancel() {
                    showToast("Probamos con otra red social??")
                }

                override fun onError(error: FacebookException) {
                    showToast("Ha Habido un Error: $error")
                }

                override fun onSuccess(result: LoginResult) {
                    loginViewModel.loginWithFacebook(result.accessToken) { navigateToDetail() }

                }

            })

        binding.btnLoginFacebook.setOnClickListener {
            LoginManager.getInstance().logInWithReadPermissions(this,callbackManager, listOf("email", "public_profile"))
        }
````

Ahora vamos a refactorizar unas llamadas a loginViewModel, y primero cambiaremos el viewmodel:
````kotlin
    fun onOathLoginSelected(
        oath: OathLogin,
        activity: LoginActivity, navigateToDetail: () -> Unit
    ) {
        viewModelScope.launch {
            val result = withContext(Dispatchers.IO) {
                when (oath) {
                    OathLogin.Github -> authService.loginWithGithub(activity)
                    OathLogin.Microsoft -> authService.loginWithMicrosoft(activity)
                    OathLogin.Twitter -> authService.loginWithTwitter(activity)
                    OathLogin.Yahoo -> authService.loginWithYahoo(activity)

                }
            }
            if (result != null) {
                navigateToDetail()
            }
        }

    }


}

sealed class OathLogin {
    object Github : OathLogin()
    object Microsoft : OathLogin()
    object Twitter : OathLogin()
    object Yahoo : OathLogin()
}
````

Entonces en loginActivity se llama asi:
````kotlin

        //Github
        binding.btnLoginGithub.setOnClickListener {
           loginViewModel.onOathLoginSelected (Github,this ){navigateToDetail()}
        }


        //Github end

        //Microsoft
        binding.btnLoginMicrosoft.setOnClickListener {
            loginViewModel.onOathLoginSelected (Microsoft,this ){navigateToDetail()}
        }
        //Microsoft end

        //Twitter
        binding.btnLoginTwitter.setOnClickListener {
            loginViewModel.onOathLoginSelected (Twitter, this ){navigateToDetail()}
        }


        //Twitter end
            
````



# 11-17 Login/Registro con Facebook #
Para poder configurar firebase necesitamos el id de facebook. Vamos developer facebook mis aplicaciones, nos registramos, le damos a crear aplicacion.
Elegimos que la gente haga login con su cuenta facebook, agregamos nombre aplicacion, correo electronico.
Le damos crear aplicacion, vamos a configurar aplicacion  y  alli sale el id y despues el secreto, no los puntitos si no el codigo.
Guardamos cambios y rellenamos campos en el firebase. 
Volvemos a facebook seccion productos, te hara una pregunta como si no estuviera guardado pero esta guardado le damos a salir pagina.
En productos le damos configurar inicio rapido, elegimos android. Colocamos nombre paquete, y despues nos pide el "Nombre de la clase de actividad
predeterminado", y alli le tenemos que poner cual es basicamente la activity inicial eso lo buscamos en el manifest.xml buscamos cual es la activity
dentro de la cual cual esta el intent de MAIN y el de LAUNCHER
````HTML
 <activity
            android:name=".ui.splash.SplashActivity"
            android:exported="true"
            android:windowSoftInputMode="adjustResize">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

````
es el de SplasActivity, pero lo tenemos que colcar con su ruta relativa como te indica en el propio campo, que es basicamente unir lo que pone
con el campo que has puesto arriba, guardamos.
Tenemos que poner las claves de activacion, copiamos para windows en nuestro caso. Vamos al terminal, nos pedira un pasword  que ahora no se si 
es un nueva o la misma de facebook, entonces el terminal nos proporciona un codigo que lo copiamos y lo pegamos en el campo de facebook de hasses.

Ahora ya es configurar la programacion del proyecto. Tenemos que colcoar la dependendia de facebook
implementation("com.facebook.android:facebook-login:latest.release"), el pone en vez de latest.release =>16.2.0
Despues vamos al fichero string.xml y copiamos alli lo que nos da facebook. Esos string necesitan el id de la app que justamente es el numero que sale
arriba como "identificador de la aplicacion". Despues necesitamos el facebook login protocol scheme, que es el id mas delante fb, despues
necesitamos el facebook client para ello vamos a configuracion de la aplicacion-seguridad y alli esta el identificador de acceso de cliente y lo pegamos 
al final.
````html
strings.xml
<resources>
    <string name="app_name">FireLogin</string>

    <string name="facebook_app_id">1667003565129464</string>
    <string name="fb_login_protocol_scheme">fb1667003565129464</string>
    <string name="facebook_client_token">0bce99da1a968ca5eb93efdca5b9f0a9</string>


</resources>
````
En Android Manifest tenemos que pegar esto:
````html
     <meta-data android:name="com.facebook.sdk.ApplicationId" android:value="@string/facebook_app_id"/>
        <meta-data android:name="com.facebook.sdk.ClientToken" android:value="@string/facebook_client_token"/>
        <activity
            android:name="com.facebook.CustomTabActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.VIEW" />
                <category android:name="android.intent.category.DEFAULT" />
                <category android:name="android.intent.category.BROWSABLE" />
                <data android:scheme="@string/fb_login_protocol_scheme" />
            </intent-filter>
        </activity>
````
Y los meta-data.

Ahora ya vamos a nuestro codigo.
Lo primero que cambia es que hay que poner el boton que proporciona facebook. 
````html

    <com.facebook.login.widget.LoginButton
        android:id="@+id/btnLoginFacebook"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginHorizontal="12dp"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintBottom_toBottomOf="parent"
        android:layout_marginBottom="16dp"
        app:layout_constraintTop_toBottomOf="@+id/btnLoginGoogle"
        />
````
Vamos al loginActivity y creamos la varialble:
````kotlin
   //Facebook
    private lateinit var callbackManager: CallbackManager
````
Y colocamos despues:
````kotlin
 //Facebook

        callbackManager = CallbackManager.Factory.create()
        binding.btnLoginFacebook.setPermissions("email", "public_profile")
        binding.btnLoginFacebook.registerCallback(callbackManager,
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



        //Facebook end

````
Y creamos la funcion en el viewModel.
````kotlin
   fun loginWithFacebook(accessToken: AccessToken, navigateToDetail: () -> Unit) {
        viewModelScope.launch {
            val result = withContext(Dispatchers.IO) {
                authService.loginWithFacebook(accessToken)
            }
            if (result != null) {
                navigateToDetail()
            }
        }

    }
````

Y creamos la funcion en el authService:
````kotlin
suspend fun loginWithFacebook(accessToken: AccessToken): FirebaseUser? {
        val credential = FacebookAuthProvider.getCredential(accessToken.token)
        return completeRegisterWithCredential(credential)
    }
````

Nos da un error, de que no tenemos los permisos necesarios . Nos vamos a configuracion en nuestro proyecto en facebook en Casos de uso, y alli no vamos a
autentifiacion y creacion de la cuenta, le damos a editar ya que nosostros necesitamos mas permisos ya que en loginActivity en  "binding.btnLoginFacebook.setPermissions("email", "public_profile")"
necesitamos permiso para email y para plublic_profile, y nos falta dar permiso para email, alli se lo damos ya que no viene por defecto.
Y va todo bien excepto que al salir y volver a entrar se queda como logout el boton. Authservice.logout, le tenemos que hacer el logout del facebook:
````kotlin
fun logout() {
        firebaseAuth.signOut()
        LoginManager.getInstance().logOut()//para salir de facebook
    }
````
Aunque ya nos funciona, el login esta funcionando a modo prueba segun facebook, para que se a totalmente funcional tendriamos que rellenar otra serie
de campos de la pagina de configuracion de proyecto de facebook. Iriamos a "Publicar-Activar", y rellenamos lo que nos pide . No deja tambien "ARIS"
un direccion weg como informacion, https://developers.facebook.com/documentation/resp-plat-initiatives/appreview/tutorial.




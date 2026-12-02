# 12-18 Login/Registro con Microsoft #
- Agregamos en firebase microsoft
- Nos pide id y secreto de aplicacion
- Entramos en entra.microsoft.com
- Sign in
- Nos mantenemos logeados
- Entrammos en la pagina y entramos en App registrasions
- Colocamos el Nombre y seleccionamos en "Supported account types" el que pone mas cosas, el del medio
-  Abajo en "Redirect Uri(optional)", elegimos web en el primer campo y en el segundo la direccion web
    que nos proporciona firebase abajo de la pagina de agregar microsoft. y le damosa  a registrar
- Copiamos el clientId
- Para el secreto tenemos que ir a Certificates & secrets y creamo un nuevo secreto
- Colocamos la descripcion y la caducidad y añadir
- Nos da unos valores y tenemos que escoger el value.
- Otra cosa es que tenemos que ir a "Api permisions" y le damos a Microsoft Graph y alli podemos ver nuevos permisos
- Ultimo paso vamos a Authentication y selecionamos el "Access tokens(used for implicit flows)" y el "ID tokens(used for implicit flows)"
- Y nos tenemos que fijar que la pestaña de "Allow public client flows" este en no. y guardamos

Volvemoa nuestra aplicacion, agregamos un nuevo boton en activity_login.xml
Abrimos loginActivity:
````kotlin
//Microsoft
        binding.btnLoginMicrosoft.setOnClickListener {
            loginViewModel.onMicrosoftLoginSelected ( this ){navigateToDetail()}
        }
        //Microsoft end
````
Creamos la funcion nueva en el viewModel:
````kotlin
  fun onMicrosoftLoginSelected(activity: Activity, navigateToDetail: () -> Unit) {
        viewModelScope.launch {
            val result = withContext(Dispatchers.IO) {
                authService.loginWithMicrosoft(activity)
            }
            if (result != null) {
                navigateToDetail()
            }
        }
    }
````
Y creamos la nueva funcion en el AuthService:
````kotlin
  suspend fun loginWithMicrosoft(activity: Activity): FirebaseUser?{
        val provider = OAuthProvider.newBuilder("microsoft.com").apply{
            scopes = listOf("mail.read","calendars.read")

        }.build()
        return initRegisterWithProvider(activity, provider)
    }

````
Como utilizamos muchas veces la parte final del codigo, la del return . Creamos una nueva funcion, initRegisterWithProvider()
````kotlin
 private suspend fun initRegisterWithProvider(activity: Activity,provider: OAuthProvider): FirebaseUser?{
       return suspendCancellableCoroutine { cancellableContinuation ->
            firebaseAuth.pendingAuthResult?.addOnSuccessListener {
                cancellableContinuation.resume(it.user)
            }?.addOnFailureListener {
                cancellableContinuation.resumeWithException(it)

            } ?: completeRegisterWithProvider(activity, provider, cancellableContinuation)
        }
    }
````
En el de github lo tendremos que actualizar para que se aproveche de este cambio. Tambien tendremos que tener cuidado con .build, ya que si queremos
podemos llamar a la dato buildeado o buildearlo de manera local en la funcion que corresponda.

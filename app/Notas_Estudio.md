# 11-18 Login/Registro con Github #
GitHub-Developer settings-OAuth Apps-New OAuth App
Application name -> Puede ser cualquiera
Homepag URL-> Se tiene que poner si tienes
Description, si no se pone nada da igual
Authriazation callback URL -> Esta en el "Sign-in method" de github abajo.
Register Aplication.
Al pulsar nos saldra una pagina con el id que lo cogemos y lo ponemos en firebase
Necesitamos un cliente, y en la anterior pantalla pulsamos en generar cliente secreto, colocamos la contraseña
y automaticamente nos lo colcoca. La colocamos en firebase. Y ya actualizamos antes de salir en github.

Ahora tendriamos que colcoar el boton, pèro no nos cabe tenemos que hacer un scroll.
Debajos del boton del Login. Creamos un ScroolView y dentro creamos un LinearLayout con una orientacion vertical y colcamos el resto de los botones dentro
de este linearLayout.
Colocamos alli dentro el boton del github.

Ahora hacemos lo mismo de siempre.
- LoginActivity. Creamos binding.btnLoginGithub.setOnClickListener.
    Dentro loginViewModel.onGithubLoginSelected( this ){navigateToDetail()}
- LoginViewModel. onGithubLoginSelected(activity: Activity, navigateToDetail:  () -> Unit)
    Dentro creamos el viewModelScope.launch y llama a una nueva funcion que se creara en el AuthService. loginWithGitHub(activity)
- LoginWithGitHub(activity: Activity):
````kotlin
  suspend fun loginWithGithub(activity: Activity): FirebaseUser? {

        val provider = OAuthProvider.newBuilder("github.com").apply {
            scopes = listOf("user:email")//lo que le pedimoos a gitHub 
        }

      // val provider = OAuthProvider.newBuilder("github.com")

        return suspendCancellableCoroutine { cancellableContinuation ->
            firebaseAuth.pendingAuthResult?.addOnSuccessListener {//pendingAuthResult, si ya esta logeandose hacemos lo siguiente
                cancellableContinuation.resume(it.user)
            }?.addOnFailureListener {
                cancellableContinuation.resumeWithException(it)
            //Hasta aqui si hay algo pendiente, si no hacemos lo siguiente. Entonces si todo lo anterior a sido null hacemos lo siguiente
            } ?: completeRegisterWithProvider(activity, provider.build(), cancellableContinuation)//Volvemos o recogemos el cancellablecontinuation y lo volvemos a llamar
        }

    }
````
Y llamamos a completeRegisterWithProvider(activity, provider.build(), cancellableContinuation):
````kotlin
    private fun completeRegisterWithProvider(
        activity: Activity,
        provider: OAuthProvider,
        cancellableContinuation: CancellableContinuation<FirebaseUser?>
    ) {
        firebaseAuth.startActivityForSignInWithProvider(activity, provider).addOnSuccessListener {
            cancellableContinuation.resume(it.user)
        }.addOnFailureListener {
            cancellableContinuation.resumeWithException(it)
        }
            .addOnFailureListener { cancellableContinuation.resumeWithException(it) }
    }
````

Probamos y peto. En el logcat nos da un error FirebaseAuthUserCollisionException, por que el usuario con el mismo email ya esta registrado.
Borramos cuenta y volvemos a intentarlo, y funciona
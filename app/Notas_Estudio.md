# 17-17 Login/Anonimo #
En el anonimo no pasamos por ninguna plataforma, se logea directamente en firebase
Habilitamos el Anonimo en Firebase
En LoginActiviy agregamos un boton mas.
Primero vamos al xml y agregamos un boton anonimo aunque cambiaremos un poco el diseño.
El boton se llamara "btnAnonymously".
En LoginActivity:
````kotlin
 binding.btnLoginAnonymously.setOnClickListener {
            loginViewModel.loginAnonymously{navigateToDetail()}
        }

````
En el viewModel:
````kotlin
 fun loginAnonymously(navigateToDetail: () -> Unit) {

        viewModelScope.launch {
            _isLoading.value=true

            val result= withContext(Dispatchers.IO){
                authService.loginAnonymously()
            }
            if(result!=null){
                navigateToDetail()
            }else{
                //Error
            }

            _isLoading.value=false
        }

    }
````
En el AthService:
````kotlin
 suspend   fun loginAnonymously():FirebaseUser? {
        return firebaseAuth.signInAnonymously().await().user
    }


````
Ahora cambiamos el diseño del xml, el email y la contraseña se pondra dentro de una cardView.
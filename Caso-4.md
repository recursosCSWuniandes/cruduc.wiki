Caso 4

# Lista de entidades
-  [Entidad Address](#entidad-address---casos-de-uso)
-  [Entidad Member](#entidad-member---casos-de-uso)

## Entidad Address - Casos de Uso
 - [Crear address](#uc-crear-address)
 - [Consultar address](#uc-consultar-address)
 - [Editar address](#uc-editar-address)
 - [Eliminar address](#uc-eliminar-address)




### UC Crear address
| Item | Descripción |
|----------------------|-------------------------------------------|
|Id caso de uso:| R000 |
|Nombre caso de uso:| Crear Address |
|Autor: | @Generated |
|Actor:| Empleado |
|Resumen:| El actor crea Address en la aplicación |
|Precondición: | |
|Curso bósico de eventos:| 1. El Empleado ingresa a la aplicación|
|                        | 2. EL Empleado selecciona la opción de crear Address el formulario de registro se despliega.|
|                        | 3. EL Empleado digita la información del formulario de Address con los campos de: _street_ , _avenue_ |                        
|                        | 4. Se guardan cambios de Address.|
|Postcondición:|  |
|Caminos de excepción | |


### UC Editar address
| Item | Descripción |
|----------------------|-------------------------------------------|
|Id caso de uso:| R000 |
|Nombre caso de uso:| Editar Address |
|Autor: | @Generated |
|Actor:| Empleado |
|Resumen:| El actor edita Address en la aplicación |
|Precondición: | |
|Curso bósico de eventos:| 1. El Empleado ingresa a la aplicación|
|                        | 2. EL Empleado selecciona la opción de editar Address el formulario de registro se despliega.|
|                        | 3. EL Empleado digita la información del formulario de Address con los campos de: _street_ , _avenue_ |
|                        | 4. Se guardan cambios de Address.|
|Postcondición:|  |
|Caminos de excepción ||

### UC Consultar address
| Item | Descripción |
|----------------------|-------------------------------------------|
|Id caso de uso:| R000 |
|Nombre caso de uso:| Consultar Address |
|Autor: | @Generated |
|Actor:| Empleado |
|Resumen:| El actor consulta Address en la aplicación |
|Precondición: | |
|Curso bósico de eventos:| 1. El Empleado ingresa a la aplicación|
|                        | 2. EL Empleado selecciona la opción de listar Address.|
|                        | 3. La aplicación muestra la información de Address.|
|Postcondición:|  |
|Caminos de excepción ||

### UC Eliminar address
| Item | Descripción |
|----------------------|-------------------------------------------|
|Id caso de uso:| R000 |
|Nombre caso de uso:| Eliminar Address |
|Autor: | @Generated |
|Actor:| Empleado |
|Resumen:| El actor elimina Address en la aplicación |
|Precondición: | |
|Curso bósico de eventos:| 1. El Empleado ingresa a la aplicación|
|                        | 2. EL Empleado selecciona la opción de eliminar Address.|
|                        | 3. La aplicación eliminar Address.|
|Postcondición:|  |
|Caminos de excepción ||






## Entidad Member - Casos de Uso
 - [Crear member](#uc-crear-member)
 - [Consultar member](#uc-consultar-member)
 - [Editar member](#uc-editar-member)
 - [Eliminar member](#uc-eliminar-member)

 - [Crear _addresses_ de tipo _Address_ a Member](#uc-crear-addresses-de-tipo-address-a-member)
 - [Editar _addresses_ de tipo _Address_ a Member](#uc-editar-addresses-de-tipo-address-a-member)
 - [Eliminar _addresses_ de tipo _Address_ a Member](#uc-eliminar-addresses-de-tipo-address-a-member)
 - [Listar _addresses_ de tipo _Address_ a Member](#uc-listar-addresses-de-tipo-address-a-member)



### UC Crear member
| Item | Descripción |
|----------------------|-------------------------------------------|
|Id caso de uso:| R000 |
|Nombre caso de uso:| Crear Member |
|Autor: | @Generated |
|Actor:| Empleado, Profesor |
|Resumen:| El actor crea Member en la aplicación |
|Precondición: | |
|Curso bósico de eventos:| 1. El Empleado, Profesor ingresa a la aplicación|
|                        | 2. EL Empleado, Profesor selecciona la opción de crear Member el formulario de registro se despliega.|
|                        | 3. EL Empleado, Profesor digita la información del formulario de Member con los campos de: _name_ , _firstName_ , _lastName_ |                        
|                        | 4. Se guardan cambios de Member.|
|Postcondición:|  |
|Caminos de excepción | |


### UC Editar member
| Item | Descripción |
|----------------------|-------------------------------------------|
|Id caso de uso:| R000 |
|Nombre caso de uso:| Editar Member |
|Autor: | @Generated |
|Actor:| Empleado, Profesor |
|Resumen:| El actor edita Member en la aplicación |
|Precondición: | |
|Curso bósico de eventos:| 1. El Empleado, Profesor ingresa a la aplicación|
|                        | 2. EL Empleado, Profesor selecciona la opción de editar Member el formulario de registro se despliega.|
|                        | 3. EL Empleado, Profesor digita la información del formulario de Member con los campos de: _name_ , _firstName_ , _lastName_ |
|                        | 4. Se guardan cambios de Member.|
|Postcondición:|  |
|Caminos de excepción ||

### UC Consultar member
| Item | Descripción |
|----------------------|-------------------------------------------|
|Id caso de uso:| R000 |
|Nombre caso de uso:| Consultar Member |
|Autor: | @Generated |
|Actor:| Empleado, Profesor |
|Resumen:| El actor consulta Member en la aplicación |
|Precondición: | |
|Curso bósico de eventos:| 1. El Empleado, Profesor ingresa a la aplicación|
|                        | 2. EL Empleado, Profesor selecciona la opción de listar Member.|
|                        | 3. La aplicación muestra la información de Member.|
|Postcondición:|  |
|Caminos de excepción ||

### UC Eliminar member
| Item | Descripción |
|----------------------|-------------------------------------------|
|Id caso de uso:| R000 |
|Nombre caso de uso:| Eliminar Member |
|Autor: | @Generated |
|Actor:| Empleado, Profesor |
|Resumen:| El actor elimina Member en la aplicación |
|Precondición: | |
|Curso bósico de eventos:| 1. El Empleado, Profesor ingresa a la aplicación|
|                        | 2. EL Empleado, Profesor selecciona la opción de eliminar Member.|
|                        | 3. La aplicación eliminar Member.|
|Postcondición:|  |
|Caminos de excepción ||



### UC crear _addresses_ de tipo _Address_ a Member
| Item | Descripción |
|----------------------|-------------------------------------------|
|Id caso de uso:| R000 |
|Nombre caso de uso:| Crear addresses |
|Autor: | @Generated |
|Actor:| Empleado, Profesor |
|Resumen:| El actor crea addresses en la aplicación a Member|
|Precondición: | |
|Curso bósico de eventos:| 1. El Empleado, Profesor ingresa a la aplicación|
|                        | 2. EL Empleado, Profesor selecciona la opción de Member.|
|                        | 3. EL Empleado, Profesor selecciona la opción de crear Address|
|                        | 4. EL Empleado, Profesor completa el formulario de Address.|
|                        | 5. Se guardan cambios de Member.|
|Postcondición:|  |
|Caminos de excepción ||

### UC editar _addresses_ de tipo _Address_ a Member
| Item | Descripción |
|----------------------|-------------------------------------------|
|Id caso de uso:| R000 |
|Nombre caso de uso:| Editar addresses |
|Autor: | @Generated |
|Actor:| Empleado, Profesor |
|Resumen:| El actor edita addresses en la aplicación a Member|
|Precondición: | |
|Curso bósico de eventos:| 1. El Empleado, Profesor ingresa a la aplicación|
|                        | 2. EL Empleado, Profesor selecciona la opción de Member.|
|                        | 3. EL Empleado, Profesor selecciona la opción de editar Address|
|                        | 4. EL Empleado, Profesor completa el formulario de Address.|
|                        | 5. Se guardan cambios de Member.|
|Postcondición:|  |
|Caminos de excepción ||

### UC eliminar _addresses_ de tipo _Address_ a Member
| Item | Descripción |
|----------------------|-------------------------------------------|
|Id caso de uso:| R000 |
|Nombre caso de uso:| Eliminar addresses |
|Autor: | @Generated |
|Actor:| Empleado, Profesor |
|Resumen:| El actor elimina addresses en la aplicación a Member|
|Precondición: | |
|Curso bósico de eventos:| 1. El Empleado, Profesor ingresa a la aplicación|
|                        | 2. EL Empleado, Profesor selecciona la opción de Member.|
|                        | 3. EL Empleado, Profesor selecciona la opción de eliminar Address.|
|                        | 4. La aplicación elimina Address de Member.|
|Postcondición:|  |
|Caminos de excepción ||

### UC Listar _addresses_ de tipo _Address_ a Member
| Item | Descripción |
|----------------------|-------------------------------------------|
|Id caso de uso:| R0 |
|Nombre caso de uso:| Listar addresses |
|Autor: | @Generated |
|Actor:| Empleado, Profesor |
|Resumen:| El actor lista addresses en la aplicación a Member|
|Precondición: | |
|Curso bósico de eventos:| 1. El Empleado, Profesor ingresa a la aplicación|
|                        | 2. EL Empleado, Profesor selecciona la opción Member.|
|                        | 3. La aplicación muestra la información de addresses asociadas a Member.|
|Postcondición:|  |
|Caminos de excepción ||



[Volver arriba](#lista-de-entidades)

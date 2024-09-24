Este apartado de reglas, nos dará las bases para que organicemos correctamente el código y este sea fácil de mantener en el tiempo.

## Reglas de Modelos

- Escribir un comentario arriba de cada archivo de modelo, con los atributos a definir y su descripción. Esto ayudará a que si entra un miembro nuevo al equipo, este sepa con qué atributos va a trabajar y como se llamarán esos atributos dentro de los métodos a definir. 

- Definir los getters con tipo de retorno, y los setters con tipo de retorno vacío y tipo de parámetro a recibir. 

- Los métodos que no sean ni getters ni setters pueden ir directamente en los controladores.

_ex._

```php
    public function getName(): string
    { 
        return $this->attributes['name']; 
    } 
 
    public function setName(string $name) : void
    { 
        $this->attributes['name'] = $name; 
    } 
```


## Reglas de Controladores 

- En los métodos dentro de los controladores, acceder a los atributos de los modelos con los getters, de esta manera

```php
    $fish->getName()
```

- Además dentro de los controladores no se deben hacer validaciones.

- Cuando el tipo de retorno sea diferente a View, por ejemplo una importación como esta

```php
    public function save(Request $request): \Illuminate\Http\RedirectResponse {}
```
Se debe poner la importación en la parte de arriba junto con las otras importaciones y llamar ya a RedirectResponse de esta forma

```php
    public function save(Request $request): RedirectResponse {}
```

- Los métodos de los controladores deben usar a los modelos para realizar operaciones.

- Todo controlador debe estar asociado a una ruta específica.

- Nunca hacer un "echo" desde un controlador.

## Reglas de Rutas

- En el archivo de rutas el orden importa, así que se deben poner primero las rutas que llamen métodos de los controladores que se deban ejecutar primero que las otras

_ex._

```php
      Route::get('/fishes/create', 'App\Http\Controllers\FishController@create')->name("fish.create");
      Route::post('/fishes/save', 'App\Http\Controllers\FishController@save')->name("fish.save");
```

Como el método save utiliza el método create con el modelo Fish en este caso, entonces se debe llamar a este primero para que funcione todo correctamente.

- Lo ideal es organizar las rutas de manera progresiva, es decir, empezar con las rutas más sencillas para ir pasando a las que agregan más parámetros dentro de la ruta. 

- Dentro de las rutas no poner nada de lógica, toda la lógica debe ir dentro de los controladores, y solo se debe llamar el método que va a usar esa ruta en específico, de esta manera

```php
       Route::get('/fishes/create', 'App\Http\Controllers\FishController@create')->name("fish.create");
```

En este caso se está llamando únicamente a la función "create" dentro del controlador y luego muestra la vista con el alias fish.create

## Reglas de Vistas

- Se recomienda usar alias para llamar a las vistas desde el archivo de rutas.

- Todas las vistas deben extenderse del archivo layouts/app.blade.php.

- TOdas las vistas deben ser de Blade.

- No poner lógica dentro de las vistas.

- Llamar a cada una de las vistas con su respectivo alias.

- No meter código de PHP en las vistas, keep it simple, no código espaguetti.

- Para cada modelo, se recomienda crear un subdirectorio dentro de resources/views, que contenga los archivos de Blade para mostrar, crear, etc. Ya que así se verá más organizado y será mucho más fácil realizar cambios, que si fuera un solo archivo gigante.

![image](https://github.com/user-attachments/assets/4e24af73-68c4-468b-a5e7-2a7565be1d24)



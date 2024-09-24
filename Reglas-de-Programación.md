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
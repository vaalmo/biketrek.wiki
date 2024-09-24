Este apartado de reglas, nos dará las bases para que organicemos correctamente el código y este sea fácil de mantener en el tiempo.

## Reglas de Modelos

- Escribir un comentario arriba de cada archivo de modelo, con los atributos a definir y su descripción. Esto ayudará a que si entra un miembro nuevo al equipo, este sepa con qué atributos va a trabajar y como se llamarán esos atributos dentro de los métodos a definir. 

- Definir los getters con tipo de retorno, y los setters con tipo de retorno vacío y tipo de parámetro a recibir. 

- Los métodos que no sean ni getters ni setters pueden ir directamente en los controladores.

_ex. _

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
Dentro de esta guía veremos como usar **Laravel Pint** desde nuestro proyecto, con el fin de tener un código mucho más limpio y estandarizado dentro del equipo de trabajo. 

Primero debe instalarse Pint desde la consola, como una dependencia normal. 

```
composer require laravel/pint --dev
```

Luego ya instalado, se puede ejecutar este comando para formatear el código completo.

```
./vendor/bin/pint
```

O también se podría ejecutar el pint para un solo archivo o archivos dentro de una carpeta en específico con este comando: 

```
./vendor/bin/pint app/Models
```

El uso del Laravel Pint nos ahorrará mucho tiempo, ya que no tendremos que hacer el formateo del código a mano y además podemos mantener el código en buen estado.
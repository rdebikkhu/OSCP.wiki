Cuando tenemos una Url del siguiente tipo:

`https://example-site.com/?module=contact.php`

Puede ser interesante comprobar si existe la posibilidad de dar un valor detras del signo "=".
Probaremos intentanto ir a la raiz ../../../../ y poniendo nuestra ruta, podemos poner tantos  ../ como queramos ya que una vez en la raiz no puede retroceder más.

_[WordLisrt LFI](https://github.com/rdebikkhu/OSCP/wiki/WordList-LFI) de rutas a archivo interesantes para comprobar._

![ejemplo de error que indica que puede ser vulnerable](https://websistent.com/wp-content/uploads/2010/10/error_in_require_function.png)

Código vulnerable:

`include $_GET[‘pagina’];`


Codigo NO vulnerable:


`include(‘pagina.php’);`


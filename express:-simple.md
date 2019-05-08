### Arquivos estáticos
https://expressjs.com/en/starter/static-files.html

[Obtido de aquí:](https://www.tutorialsteacher.com/nodejs/serving-static-files-in-nodejs)
```
var express = require('express');
var app = express();

//setting middleware
app.use(express.static('web')); //as páxinas van estar na carpeta web/
app.use('/fotos', express.static(__dirname + '/fotos'));

var server = app.listen(5000);
console.log('servidor en localhost:5000');
```
Permite organizar as carpetas para poder facer algo tipo _localhost:5000/foto/tortilla.png_ sen ter que indicar rutas absolutas

* `express.static()` method specifies the folder from which to serve all static resources. 
* `app.use()` method mounts the middleware `express.static()` for every request.

[Ver código](https://github.com/irocho/javascriptAmpliado/tree/master/nodejs/express/rutas/dentro)
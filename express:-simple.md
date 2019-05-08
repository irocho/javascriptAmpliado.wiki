### Arquivos estáticos

* `express.static()` method specifies the folder from which to serve all static resources. 
* `app.use()` method mounts the middleware `express.static()` for every request.

```
var express = require('express');
var app = express();

//setting middleware
app.use(express.static('web')); //as páxinas van estar na carpeta web/
app.use(express.static('fotos')); 

var server = app.listen(5000);
console.log('servidor en localhost:5000');
console.log('Probar localhost:5000/tortilla.jpg');
```
Permite organizar as carpetas para poder facer algo tipo _localhost:5000/tortilla.png_ sen ter que indicar rutas absolutas

[Ver código](https://github.com/irocho/javascriptAmpliado/tree/master/nodejs/express/rutas/dentro)

***
# Recursos
https://expressjs.com/en/starter/static-files.html

https://www.tutorialsteacher.com/nodejs/serving-static-files-in-nodejs
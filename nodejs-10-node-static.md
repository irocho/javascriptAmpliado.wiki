[Obtido de aquí.](https://www.tutorialsteacher.com/nodejs/serving-static-files-in-nodejs )

Precisamos instalar este módulo: `npm install node-static`

Teremos asi unha carpeta chamada _publico/_ á que acceder dende o servidor que estamos creando.
```
var http = require('http');
var nStatic = require('node-static');//empregando este módulo

var fileServer = new nStatic.Server('./publico');// indicando este directorio de traballo
http.createServer(function (req, res) {  
        fileServer.serve(req, res);
}).listen(5000);
console.log('servidor no porto 5000')
```
Se nesa carpeta hai un tal _index.html_ ou _outro.html_ ou _tortilla.jpg _podemos visualizalos con:
* localhost:5000/
* localhost:5000/outro.html
* localhost:5000/tortilla.jpeg


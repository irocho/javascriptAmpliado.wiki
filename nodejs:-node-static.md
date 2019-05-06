[Obtido de aquí.](https://www.tutorialsteacher.com/nodejs/serving-static-files-in-nodejs )
```
var http = require('http');
var nStatic = require('node-static');//empregando este módulo
var fileServer = new nStatic.Server('./public');// indicando este directorio de traballo
http.createServer(function (req, res) {  
        fileServer.serve(req, res);
}).listen(5000);
console.log('servidor no porto 5000')
```

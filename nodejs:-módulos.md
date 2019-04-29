Emprégase 
* `require` para importar un módulo
* `exports` para fabricalo

[Ver código](https://github.com/irocho/javascriptAmpliado/tree/master/nodejs/m%C3%B3dulos)

Creamos un ficheiro ó que chamaremos _modulito.js_
```
exports.agora = function () {
  return Date();
}; 
```
Como leva `exports` poderemos importalo dende outro ficheiro:
```
var http = require('http');
var dt = require('./modulito');

http.createServer(function (req, res) {
      res.writeHead(200, {'Content-Type': 'text/html'});
      res.write("Agora mesmo: " + dt.myDateTime());
  res.end();
}).listen(8080); 
```
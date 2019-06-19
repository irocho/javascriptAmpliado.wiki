Teclear no terminal `node`
e algo así como
```
console.log('Boas')
```
Montando un servidor rapidito:
**servidor.js**
```
var http = require('http');

var servidor = http.createServer();

servidor.on('request', function (req, res) {
    res.writeHead(200, {'Content-Type': 'text/plain'});
    res.end('Boas dende a segunda versión\n');
    }
).listen(8888);
console.log('Servidor rulando en http://localhost:8888');
```
Executar con 
```
node servidor.js
```
Visualizar no navegador con:
```
http://localhost:8888
```
[Ver código](https://github.com/irocho/javascriptAmpliado/blob/master/nodejs/servidores/servidor_simple.js)

***
# Recursos
* [Presentación node.js](https://www.um.es/docencia/barzana/DAWEB/2017-18/daweb-NodeJS.pdf)
* https://www.airpair.com/javascript/node-js-tutorial
* https://www.tutorialsteacher.com/nodejs/
* [Sinxelo con Express](https://pablomonteserin.com/curso/nodejs/)
* http://nicholasjohnson.com/node/course/exercises/
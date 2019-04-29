## Crear servidorcito

Xa temos **node.js** instalado e queremos o noso primeiro servidor que vai mostrar unha páxina web con texto.O código  está [aquí](https://github.com/irocho/javascriptAmpliado/blob/master/nodejs/servidor_simple.js)

### Código mínimo explicado paso a paso:

Empregamos o módulo `http`

`var http = require("http");`

empregamos unha función definida nel:

`var server = http.createServer();`

indicamos o porto no que queremos escoitar:

`server.listen(8888);`

Estupendo, esto crea un servidor, escoita no porto indicado e non fai máis.

### Servidor cunha única páxina con html
Precisamos crear unha función que mostre unha páxina cada vez que o solicitemos
```
function onRequest(request, resposta) {
  resposta.writeHead(200, {"Content-Type": "text/html"});
  resposta.write("<h1>Boas tardes</h1>");
  resposta.end();
}
```
Esto vai do seguinte: pasamos dous parámetros que son obxectos, empregaremos os métodos dispoñibles.Neste caso śo empregamos o obxecto `resposta` con:
*  método `writeHead()` envía o estatus 200 e a información sobre o tipo de contido (MIME).
* o método `write` indica o que vai a escribir na páxina web (en html).
* e rematamos co método `end()`

Outro día empregaremos o obxecto `request` que ten que ver coas condicións da petición que facemos.


Imos chamar a esta función cando creamos o servidor, e xa  aproveitamos para indicar o porto:

`http.createServer(onRequest).listen(8888);`

### Usando funcións anónimas
Javascript permite que pasemos funcións de golpe, sen ter que crealas co seu nome: chámanse **funcións anónimas**. Por abreviar... pero complicase un pouco:

```
var http = require("http");

http.createServer(function(request, response) {
  response.writeHead(200, {"Content-Type": "text/html"});
  response.write("Hola Mundo");
  response.end();
}).listen(8888);
```
### Funciona?
Executamos no node:

`node server.js`

Visitamos no navegador a páxina web que estamos creando:
[http://localhost:8888](http://localhost:8888)

### Variantes
Outros códigos obtidos aquí e alá:
* [da páxina web orixinal](https://github.com/irocho/javascriptAmpliado/blob/master/nodejs/servidor_web.js)
* [outro con pequenas variacións](https://github.com/irocho/javascriptAmpliado/blob/master/nodejs/cap2/app.js)
* [algúns outros detalliños](https://github.com/irocho/javascriptAmpliado/blob/master/nodejs/cap4/app_webs.js)




***
Recursos que vou atopando:
* https://www.nodebeginner.org/index-es.html
* https://www.w3schools.com/nodejs/default.asp
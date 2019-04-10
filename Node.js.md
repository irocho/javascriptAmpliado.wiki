## Crear servidorcito
### Código mínimo explicado paso a paso:

Empregamos o módulo `http`

`var http = require("http");`

empregamos unha función definida nel:

`var server = http.createServer();`

indicamos o porto no que queremos escoitar:

`server.listen(8888);`

Estupendo, esto crea un servidor, escoita no porto indicado e non fai máis.

### Servidor cunha única páxina que saúda
Precisamos crear unha función que mostre o saúdo cada vez que o solicitemos
```
function onRequest(request, response) {
  response.writeHead(200, {"Content-Type": "text/html"});
  response.write("Boas tardes");
  response.end();
}
```




***
Recursos que vou atopando:
* https://www.nodebeginner.org/index-es.html
* https://www.w3schools.com/nodejs/default.asp
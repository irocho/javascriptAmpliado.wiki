```
 npm install express
```
[Ver código](https://github.com/irocho/javascriptAmpliado/tree/master/nodejs/express)

Saúdo nunha web:
```
var express = require('express');
var app = express();

// route definition
app.get('/', function(req,res){
    res.send("Boas");
});
app.listen(3000)
console.log('Aplicación en localhost:3000');

```
Ou sexa: importamos os módulos, empregamos un router e establecemos o porto de escoita.
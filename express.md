```
 npm install express
```
## Estructura de directorios
[Obtido de aquí.](https://codeforgeek.com/express-nodejs-tutorial/)



Un proxecto en **express** precisa ter os seguintes elementos:

* [package.json](package.json): lista de dependencias: os módulos que precisamos importar para que funcione todo. Cómpre facer `npm install` para que **npm** faga o traballo. Exemplo mínimo:
```
{
  "name": "Express-web-app",
  "version": "1.0.0",
  "dependencies":
  {
    "express": "~4.0.0",
    "ejs": "~1.0.0"
  }
}
```
NOTA: **ejs** é unha especie de html ampliado para mostrar os .html

* _app.js_:onde vai a chicha do servidor **express**. Menos ca esto ná de ná:
```
var express    =    require('express');
var app        =    express();
var server     =    app.listen(3000,function(){
    console.log("We have started our server on port 3000");
});
```
Se executamos a nosa petición veremos páxina en branco.
* ROUTER redirixe a petición onde lle mandemos. Caso megacutre é engadir en _app.js_:
```
app.get('/',function(req,res){
    res.send('Hello world');
});
```
Ou sexa cando chega unha petición do navegador polo porto 3000 redirixe ó directorio raíz noso ó que chamaremos nun arrebato de orixinalidade **/**  e envía unha cadea de texto que está entre comiñas.

Pero é moito mellor... onde vai parar... fabricar un ficheiro que se encargue de redirixir aquí e alá. A tradición di que se meta nun directorio chamado _router/_ e imos nomealo _main.js_:
```
module.exports = function(app)
{
     app.get('/',function(req,res){
        res.render('index.html')
     });
     app.get('/about',function(req,res){
        res.render('about.html');
    });
}
```
En modo debuxiño a cousa queda:
![](https://image.codeforgeek.com/wp-content/uploads/2014/06/30180411/routing-process.png)
Sentímonos na obriga de crear eses _index.html_ e _about.html_ e imos metelos nunha carpeta chamada _views/_

Queda avisar a app.js que temos todas estas novidades e que desfrute delas:
```
var express    =    require('express');
var app        =    express();

require('./router/main')(app);
app.set('views',__dirname + '/views');
app.set('view engine', 'ejs');
app.engine('html', require('ejs').renderFile);

var server     =    app.listen(3000,function(){
console.log("Express is running on port 3000");
});
```
[Ver código](https://github.com/irocho/javascriptAmpliado/tree/master/nodejs/express/minimo)
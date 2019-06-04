[Ver código](https://github.com/irocho/javascriptAmpliado/tree/master/nodejs/express/formulario)


Empregando o módulo **body-parser** o código pode ser algo do tipo:
```
var bodyParser = require("body-parser");
app.use(bodyParser.urlencoded({ extended: false }));

app.get('/', function (req, res) {
        //cómpre indicar o directorio de traballo
        res.sendFile('index.html', {root: __dirname});
});
```
Indicamos que o directorio de traballo raíz **/** vai ser o directorio no que estamos, que busque alí todo o que lle pidamos para que nos mostre, por exemplo _index.html_

Neste caso _index.html_ ten un formulario que nos pide o nome que se empregará posteriormente:
```
<form action="/enviar" method="post">
            Nome: <input name="firstName" type="text" /> <br />
            Apelido: <input name="lastName" type="text" /> <br />
            <input type="submit" />
</form>
```
Poñémoslle nome á acción que queremos realizar:**/enviar**

Estamos creando dúas variables chamadas **firstName** e **lastName** que inicializará o usuario do formulario e que se enviarán ó .js

Se o que queremos é facer un POST empregaremos **app.post()** vai quedando a cousa:
```
app.post('/enviar', function (req, res) {
        var name = req.body.firstName + ' ' + req.body.lastName;
        res.send(name + ' saúdos dende o .js!');
});
```

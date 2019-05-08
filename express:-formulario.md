[Ver código](https://github.com/irocho/javascriptAmpliado/tree/master/nodejs/express/rutas/separado)

Onde están os contidos que mostramos no navegador? O prota aquí é  **express.static()**

Empregando o módulo **body-parser** o código pode ser algo do tipo:
```
var bodyParser = require("body-parser");
app.use(bodyParser.urlencoded({ extended: false }));

app.get('/', function (req, res) {
        //cómpre indicar o directorio de traballo
        res.sendFile('index.html', {root: __dirname});
});
```
Indicamos que o directorio de traballo raíz **/** vai ser o directorio no que estamos, que busque alí todo o que lle pidamos para que nos mostre, por exemplo_ index.html_

A partires de aquí é cuestión de ir poñendo rutas relativas. Se temos imaxes no directorio _fotos/ _
```
app.use('/fotos', express.static(__dirname + '/fotos'));
```

Neste caso _index.html_ ten un formulario que nos pide o nome que se empregará posteriormente:
```
<form action="/submit-student-data" method="post">
            First Name: <input name="firstName" type="text" /> <br />
            Last Name: <input name="lastName" type="text" /> <br />
            <input type="submit" />
</form>
```

Se o que queremos é facer un POST será:
```
app.post('/submit-student-data', function (req, res) {
        var name = req.body.firstName + ' ' + req.body.lastName;
        res.send(name + ' Submitted Successfully!');
});
```

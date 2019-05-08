[Obtido de aquí.](//https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs/Introduction)
Que facemos se o usuario pide unha ruta que non existe? Podemos persoalizar a mensaxe de erro:
```
ex.use(function (req, res, next) {
      res.status(404).send("Vaia, vai ser que non  teño tal")
})
```
empregamos 
* _.use()_ 
*  _.status()_ 

Con tantos códigos de erro como nos pete.

[Ver código](https://github.com/irocho/javascriptAmpliado/tree/master/nodejs/express/erros)
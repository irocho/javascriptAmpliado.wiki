[Ver código](https://github.com/irocho/javascriptAmpliado/blob/master/funci%C3%B3ns/callback.js)
```
var fs = require('fs'); 

fs.readFile("proba.txt",function(error,data)
    {
        console.log("Rematou a lectura do ficheiro");
    }
);
```
O segundo dos parámetros do método readFile() é unha función sen nome chamada _callback function_

O código anterior busca un ficheiro chamado _proba.txt_ e en segundo plano comeza a lectura do ficheiro. Calquera outro proceso pode estar funcionando á vez.Só cando a operación de lectura do ficheiro remata chámase a esta función anónima e móstrase na consola o texto.

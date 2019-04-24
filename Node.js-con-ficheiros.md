Para traballar con ficheiros precisamos o módulo  **fs** 

[Exemplos con ficheiros](https://github.com/irocho/javascriptAmpliado/blob/master/nodejs/w3schools/4_arquivos.js)

As funcións que se usaron son:
* writeFile()
* appendFile()
* open()
* rename()
* unlink()

## Mostrar  ficheiros
### Mostrando un ficheiro na páxina web do servidor
[Ver código aquí](https://github.com/irocho/javascriptAmpliado/blob/master/nodejs/w3schools/5_demo_readfile.js)

Este código permite que tras ler un ficheiro o servidor que creamos o mostre no navegador.

Empregamos a función readFile() á que lle pasamos o nome do ficheiro _proba.txt_ e a función que permite que o servidor mostre o contido do ficheiro. A variable _data_ será onde se almacene o texto
```
fs.readFile('proba.txt', function(err, data) {
        res.writeHead(200, {'Content-Type': 'text/html'});
        res.write(data);
res.end();
}
```
## Fabricar ficheiros

A función writeFile() ten de  primeiro parámetro o nome maila ruta do ficheiro, o segundo será o contido a meter no ficheiro e o terceiro unha función anónima á que se chama asíncronamente xusto cando se remata de crear.
```
var ficheiro = require('fs')
ficheiro.writeFile('./arquivo_fabricado.txt',
    'akjdsfa',
    function(error){
        if(error) console.log(error);
        else console.log('creouse o arquivo ');
        }
);
```

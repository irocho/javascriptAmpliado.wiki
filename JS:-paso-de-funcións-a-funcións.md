```
function dicir(palabra) {
  console.log(palabra);
}

function executar(algunaFuncion, valor) {
  algunhaFuncion(valor);
}

ejecutar(dicir, "Hola");
```
De abaixo arriba: a función _executar()_ ten de primeiro parámetro o nome doutra función e de segundo parámetro unha cadea. 

O primeiro parámetro é a función mesma, non o valor que devolve.

## Mesmo con funcións anónimas

```
function ejecutar(algunaFuncion, valor) {
  algunaFuncion(valor);
}

ejecutar(function(palabra){ console.log(palabra) }, "Hola");
```
No colmo da vagancia e do retorcimento











[https://www.nodebeginner.org/index-es.html](https://www.nodebeginner.org/index-es.html)
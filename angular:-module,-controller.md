Un **módulo** contén as diferentes partes dunha aplicación. Úsase empregando a función _angular.module()_

Un **controlador** é un obxecto definido coa directiva `ng-controller` á que se lle asigna un nome. Permite enlazar os datos entre o modelo e a vista.

Angular invoca ó controlador cun obxecto chamado **$scope**. Compártennno o controlador maila vista

[Analizamos este código](https://github.com/irocho/javascriptAmpliado/blob/master/angularjs/controlador.html) para comprobar que temos dous bloques:
* `<div>`
* `<script>`

O primeiro bloque é o que vai mostrar a páxina web, como temos unha expresión entre chaves temos que indicar o controlador que imos usar para enlazar o dato.
```
<div ng-app="aplicacioncita" ng-controller="controlador">
     <p> O teu nome : <input type="text" ng-model="nome"></p>
     <h1>Moi boas, {{nome}}</h1>
</div>
```
Comparando co [exemplo inicial](https://github.com/irocho/javascriptAmpliado/blob/master/angularjs/1.html) damos valor ás directivas `ng-app` e tamén `ng-controller`

O script é a parte onde se programa o controlador. O que aporta é a inicialización do valor que se vai mostrar no navegador. 
```
<script>
var app = angular.module('aplicacioncita',[]);
app.controller('controlador', function($scope){
    $scope.nome = "Pepe";
});
</script>
``` 
Vaise chamar **aplicacioncita** e o segundo parámetro é un array baleiro que algún día se usará para a inxección de código.

[Ver código sinxelo](https://github.com/irocho/javascriptAmpliado/blob/master/angularjs/controlador.html)

[Outro chisquiño máis complexo.](https://github.com/irocho/javascriptAmpliado/blob/master/angularjs/coresFormas.html)
[Obtido de aquí.](http://www.learn-angular.org/#!/lessons/two-way-bindings)

Existe a opción de ter o controlador noutro ficheiro e facer a chamada dende o _.html_:

[Ver código](https://github.com/irocho/javascriptAmpliado/tree/master/angularjs/calculadora)


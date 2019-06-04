[Obtido de aquí.](https://www.w3schools.com/angular/)

Comezamos cunha simple páxina web na que chamamos nunha etiqueta a angular:

`<script src="angular.js"></script>`

` <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js"></script> `

No corpo da páxina definimos un bloque coa **directiva** `<div ng-app="">` para indicar onde comeza a aplicación.

A directiva `ng-model="nome"` enlaza o valor que vai teclear o usuario cunha expresión

As **expresións** van entre chaves. Neste exemplo só temos `{{nome}}`
```
<div ng-app="">
               <p> O teu nome : <input type="text" ng-model="nome"></p>
               <h1>Moi boas, {{nome}}</h1>
</div>
```

[Ver código](https://github.com/irocho/javascriptAmpliado/blob/master/angularjs/1.html)
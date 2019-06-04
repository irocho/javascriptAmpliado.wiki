Directiva que nos permite varrer un array.

[Obtido de aquí.](https://www.w3schools.com/angular/angular_directives.asp)

[Ver código](https://github.com/irocho/javascriptAmpliado/blob/master/angularjs/array.html)

O que faremos é meter os valores empregando a directiva `ng-init` e despois dentro dunha lista dicirlle que lea os valores en bucle usando `ng-repeat`
```
<div ng-app="" ng-init="nomes=['Pepa','Mari','Pili']">
             <ul>
                 <li ng-repeat="x in nomes">
                     {{x}}
                 </li>
             </ul>
</div>
```
Para darlle algo de emoción podemos completalo con este [ código](https://github.com/irocho/javascriptAmpliado/blob/master/angularjs/array2.html)

Inicializamos a unha estructura máis complexa con dous campos e extraemos de cada vez o dato desexado:
```
<div ng-app="" ng-init="nomes=[
         {name:'Pepa', pais:'China'},
         {name:'Mari', pais:'Malasia'},
         {name:'Pili', pais:'Bali'},
             ]">
             <ul>
                 <li ng-repeat="x in nomes">
                     {{x.name + ', '+x.pais}}
                 </li>
             </ul>
</div>
```
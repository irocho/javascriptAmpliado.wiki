O scope é algo así coma o alcance dunha variable.

Se estou na aplicación existe  **$rootScope** mentres que se traballo cun controlador será **$scope**
```
 <body ng-app="myApp">
        <p>The rootScope's favorite color:</p>
        <h1>{{color}}</h1>

```
Chámase _myApp_ e o  módulo defínese:
```
var app = angular.module('myApp', []);
app.run(function($rootScope) {
    $rootScope.color = 'blue';
});
```

Pero se temos un controlador:
```
<div ng-controller="myCtrl">
    <p>The scope of the controller's favorite color:</p>
    <h1>{{color}}</h1>
</div>
```
O valor que mostrará será o que indique o controlador:
```
app.controller('myCtrl', function($scope) {
    $scope.color = "red";
}
```
[Ver código](https://github.com/irocho/javascriptAmpliado/blob/master/angularjs/scope.html)


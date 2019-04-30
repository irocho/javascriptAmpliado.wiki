[Ver código](https://github.com/irocho/javascriptAmpliado/tree/master/nodejs/eventos)
Importamos un módulo novo chamado **events**:
```
var ev = require('events');
```
Creamos un obxecto a clase **EventEmitter**
```
var evento = new ev.EventEmitter();
```
Cunha función anónima fabricamos un manipulador:
```
var myEventHandler = function () {
    console.log('I hear a scream!');
}
```
Asignamos o manipulador ó obxecto:
```
evento.on('berro', myEventHandler);
```
Empregamos o método emit() para lanzar o evento:
```
evento.emit('berro');

```



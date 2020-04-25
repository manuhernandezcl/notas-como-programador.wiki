Validación de campos mas frecuentes en formularios

# RUT Chileno

Tenemos 3 escenarios para este dato:

* Validar formato
* Validar si el rut chileno es valido
* Formatear Rut


## Validar formato

### Patrones REGEX



RUT con puntos y con guion: 
`([0-9]{1,2}).([0-9]{3}).([0-9]{3})-[0-9kK]{1} `
 _11.222.333-4 | 7.222.333-4 | 11.222.333-k | 7.222.333-K_

RUT sin puntos y sin guion: 
`[0-9]{3,8}[0-9kK]{1}`
_112223334 | 12223334  | 11222333k | 7222333K_

RUT sin puntos y con guion: 
`[0-9]{3,8}-[0-9kK]{1}`
_11222333-4 | 1222333-4 | 11222333-k | 7222333-K_



### Validación HTML5
1. Agregamos el atributo "pattern" y el regex
2. Agregamos el atributo "title" y el mensaje que queremos que se muestre sino se cumple el patrón

`<input type="text" required  pattern="[0-9]{3,8}-[0-9kK]{1}" title=" ingrese rut valido:11222333-4">`

[Demo](https://jsfiddle.net/manu_hernandez/3u56gjry/)

### Validación Javascript
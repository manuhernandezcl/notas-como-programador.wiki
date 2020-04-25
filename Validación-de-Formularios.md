Compartir distintos escenarios de validación de formularios RUT chileno, email , otros..

# RUT Chileno

Tenemos 3 escenarios para este dato:

* validar el formato
* validar si el rut chileno es valido
* formatear Rut


## Validar el formato

### Patrón REGEX
`[0-9]{3,8}-[0-9kK]{1} `
* [0-9]  : solo caracteres numéricos entre 0 y 9 (0123456789)
* {3,8}  : entre 3 y 8 dígitos
* (-)    : un guion (en duro )
* [0-9kK]: solo caracteres numéricos o la letra k (minúscula o mayúscula)


### Validación HTML5
`<input type="text" placeholder="12345678-9`>
### Validación Javascript
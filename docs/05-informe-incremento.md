# 05 - Informe del incremento aplicado

## Nombre del incremento

Implementación de validaciones, mejoras en el dashboard y generación de informe PDF.

---

## Problema o necesidad que mejora

El proyecto necesitaba validar correctamente la información ingresada por el usuario, mostrar estadísticas actualizadas y facilitar la generación de un reporte con los datos registrados.

---

## Descripción del incremento

En esta versión se mejoró el formulario agregando validaciones para evitar datos incorrectos, se actualizó automáticamente la tabla y el dashboard al registrar visitantes, se incorporó la generación de un informe en PDF y se completó la documentación técnica del proyecto.

---

## Archivos modificados

| Archivo                  | Cambio realizado                                                    | Por qué fue necesario                           |
| ------------------------ | ------------------------------------------------------------------- | ----------------------------------------------- |
| `src/js/validaciones.js` | Se agregaron y ajustaron las validaciones del formulario.           | Evitar registros con datos inválidos.           |
| `src/js/main.js`         | Se actualizaron las funciones para guardar y mostrar los registros. | Mantener la información sincronizada.           |
| `README_ENTREGA.md`      | Se completó la documentación técnica del proyecto.                  | Facilitar la instalación, ejecución y revisión. |

---

## Pruebas realizadas

| Prueba                        | Resultado esperado                          | Resultado obtenido                               | Evidencia                          |
| ----------------------------- | ------------------------------------------- | ------------------------------------------------ | ---------------------------------- |
| Registrar un visitante válido | El registro debía guardarse correctamente.  | El visitante se almacenó y apareció en la tabla. | Captura del formulario y la tabla. |
| Ingresar datos incorrectos    | El sistema debía impedir el registro.       | Se mostraron mensajes de validación.             | Captura de la validación.          |
| Generar el informe PDF        | El reporte debía descargarse correctamente. | El archivo PDF se generó sin errores.            | Captura del PDF generado.          |

---

## Decisión técnica relacionada

Se decidió organizar el código en módulos independientes y utilizar JSON Server para simular una base de datos, lo que facilitó el desarrollo, las pruebas y el mantenimiento del proyecto.

---

## Resultado final

El incremento funciona correctamente porque las validaciones impiden guardar datos incorrectos, los registros se almacenan y se muestran de forma inmediata, el dashboard se actualiza con la información registrada y el informe PDF se genera correctamente. Además, las pruebas realizadas y las capturas obtenidas demuestran que todas estas funciones operan como se esperaba.

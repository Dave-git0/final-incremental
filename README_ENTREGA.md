# README de entrega del estudiante

## 1. Datos generales

* **Nombre del estudiante o equipo:** Juan David Rodríguez García
* **Curso / grupo:** __________________
* **Fecha:** 28/06/2026
* **Nombre del proyecto:** Sistema Web de Registro de Visitantes

---

## 2. Descripción del proyecto

Este proyecto consiste en una aplicación web para registrar visitantes de manera organizada. Permite ingresar información mediante un formulario, guardar los datos en JSON Server, consultarlos en una tabla y visualizar estadísticas en un dashboard.

---

## 3. Problema o necesidad que resuelve

El proyecto busca facilitar el registro y control de visitantes, evitando el manejo manual de la información y permitiendo consultar los datos de forma rápida y organizada.

---

## 4. Tecnologías utilizadas

* [x] **HTML:** estructura de la página.
* [x] **CSS:** estilos y diseño responsive.
* [x] **JavaScript:** lógica y funcionamiento del sistema.
* [x] **Vite:** entorno de desarrollo.
* [x] **JSON Server:** simulación de la base de datos.
* [x] **Bootstrap:** diseño adaptable y componentes.
* [x] **SweetAlert2:** alertas y mensajes visuales.
* [x] **Chart.js:** gráficos del dashboard.
* [x] **jsPDF/html2canvas:** generación del informe final en PDF.

---

## 5. Instrucciones de instalación

```bash
npm install
```

---

## 6. Instrucciones de ejecución

```bash
npm run start
```

Después ejecutar JSON Server:

```bash
npx json-server --watch db.json --port 3001
```

---

## 7. Funcionalidades principales

1. Registrar visitantes mediante un formulario.
2. Validar los datos antes de guardarlos.
3. Mostrar los registros en una tabla.
4. Visualizar estadísticas mediante gráficos.
5. Generar un informe final en formato PDF.

---

## 8. Incremento aplicado

Se agregó un dashboard con métricas y gráficos, además de la generación de un informe en PDF y mejoras en las validaciones del formulario para garantizar un registro más confiable.

---

## 9. Pruebas realizadas

| Prueba                        | Resultado esperado                  | Evidencia                      |
| ----------------------------- | ----------------------------------- | ------------------------------ |
| Registrar un visitante válido | El registro se guarda correctamente | Captura del formulario y tabla |
| Validar campos vacíos         | Mostrar mensajes de error           | Captura de validaciones        |
| Guardar datos en JSON Server  | Registro almacenado en `db.json`    | Captura de JSON Server         |
| Actualizar dashboard          | Mostrar métricas correctas          | Captura del dashboard          |
| Generar informe PDF           | Crear el documento correctamente    | Captura del PDF generado       |

---

## 10. Errores encontrados y correcciones

| Error                      | Archivo o módulo  | Corrección aplicada                           | Evidencia                  |
| -------------------------- | ----------------- | --------------------------------------------- | -------------------------- |
| Validaciones incompletas   | `validaciones.js` | Se corrigieron las reglas de validación       | Captura de prueba          |
| La tabla no se actualizaba | `main.js`         | Se actualizó la carga automática de registros | Captura del funcionamiento |

---

## 11. Decisiones técnicas importantes

| Decisión                     | Justificación                         | Beneficio                    |
| ---------------------------- | ------------------------------------- | ---------------------------- |
| Usar JSON Server             | Simular una API durante el desarrollo | Facilita las pruebas         |
| Usar Bootstrap               | Crear una interfaz adaptable          | Mejor experiencia de usuario |
| Separar el código en módulos | Organizar mejor el proyecto           | Facilita el mantenimiento    |

---

## 12. Mejora continua

| Mejora                                 | Prioridad | Cómo se implementaría                                   |
| -------------------------------------- | --------- | ------------------------------------------------------- |
| Agregar autenticación de usuarios      | Alta      | Implementar inicio de sesión con una base de datos real |
| Migrar a Firebase o Supabase           | Media     | Reemplazar JSON Server por un servicio en la nube       |
| Incorporar búsqueda avanzada y filtros | Media     | Agregar filtros dinámicos sobre los registros           |

---

## 13. Evidencias incluidas

* [x] Proyecto funcionando
* [x] Consola sin errores críticos
* [x] JSON Server activo
* [x] Formulario probado
* [x] Vista responsive
* [x] Incremento final
* [x] Informe final PDF
* [x] Exposición preparada

---

## 14. Reflexión final

Durante este proyecto aprendí la importancia de validar correctamente la información, realizar pruebas antes de entregar y documentar todo el proceso. También comprendí que una buena organización del código facilita el mantenimiento del proyecto y hace más sencilla su presentación y futuras mejoras.

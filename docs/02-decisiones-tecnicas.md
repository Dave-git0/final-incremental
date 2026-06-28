# 02 - Decisiones técnicas

## Tabla de decisiones

| Decisión técnica                          | Por qué la tomé                                               | Beneficio para el proyecto                                        | Evidencia                                      |
| ----------------------------------------- | ------------------------------------------------------------- | ----------------------------------------------------------------- | ---------------------------------------------- |
| Usar Bootstrap                            | Para crear una interfaz más organizada y adaptable.           | Mejoró el diseño y la visualización en diferentes dispositivos.   | Interfaz responsive del proyecto.              |
| Usar JSON Server                          | Para simular una base de datos durante el desarrollo.         | Permitió guardar y consultar registros sin usar un servidor real. | Registros visibles en `http://localhost:3001`. |
| Separar archivos JS por módulos           | Para organizar mejor el código según su función.              | Facilitó el mantenimiento y la lectura del proyecto.              | Carpeta `src/js/`.                             |
| Crear validaciones antes de guardar datos | Para evitar información incorrecta o incompleta.              | Mejoró la calidad de los datos almacenados.                       | Formulario con mensajes de validación.         |
| Usar SweetAlert2                          | Para mostrar mensajes más claros y agradables al usuario.     | Mejoró la experiencia de uso durante las acciones del sistema.    | Ventanas de confirmación y alertas.            |
| Usar Chart.js                             | Para representar la información mediante gráficos.            | Permitió visualizar las estadísticas de forma sencilla.           | Dashboard con gráfico actualizado.             |
| Generar informe PDF                       | Para facilitar la entrega y consulta de la información.       | Permitió exportar un reporte con los datos del proyecto.          | Archivo PDF generado desde la aplicación.      |
| Documentar con README                     | Para explicar cómo instalar, ejecutar y entender el proyecto. | Facilitó la revisión y el uso del sistema por otras personas.     | Archivo `README_ENTREGA.md`.                   |

---

## Decisión más importante

La decisión más importante fue utilizar **JSON Server**, porque permitió simular una base de datos y comprobar que el sistema guardaba y consultaba información correctamente durante todo el desarrollo del proyecto.

---

## Decisión que cambiarías

Si volviera a desarrollar el proyecto, utilizaría una **base de datos real**, ya que permitiría trabajar con autenticación de usuarios, mayor seguridad y un almacenamiento más adecuado para un entorno de producción.

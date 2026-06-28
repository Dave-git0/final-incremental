# 03 - Plan de mejora continua

La mejora continua significa reconocer que un proyecto puede funcionar, pero aún puede crecer, optimizarse o adaptarse mejor a las necesidades de los usuarios.

## Mejoras propuestas

| Mejora propuesta                            | Problema que resuelve                                           | Prioridad | Cómo se implementaría                                         | Evidencia o justificación             |
| ------------------------------------------- | --------------------------------------------------------------- | --------- | ------------------------------------------------------------- | ------------------------------------- |
| Agregar autenticación de usuarios           | Cualquier persona puede acceder al sistema.                     | Alta      | Implementando un inicio de sesión con usuarios y contraseñas. | Mayor seguridad en el acceso.         |
| Conectar una base de datos real             | JSON Server solo sirve para pruebas.                            | Alta      | Migrando la información a Firebase, Supabase o MySQL.         | Almacenamiento permanente de datos.   |
| Agregar filtros de búsqueda avanzados       | Es difícil encontrar registros cuando hay muchos datos.         | Media     | Incorporando filtros por nombre, fecha e interés.             | Mejor organización de la información. |
| Mejorar el diseño para dispositivos móviles | Algunos elementos pueden verse ajustados en pantallas pequeñas. | Media     | Ajustando el diseño responsive con Bootstrap y CSS.           | Mejor experiencia de usuario.         |
| Exportar registros a Excel o PDF            | Los usuarios no pueden descargar fácilmente la información.     | Baja      | Utilizando librerías para generar archivos descargables.      | Facilita compartir reportes.          |

---

## Mejora prioritaria

La mejora que debería implementarse primero es la **autenticación de usuarios**, ya que permite proteger la información del sistema y controlar quién puede ingresar, registrar o modificar los datos.

---

## Mejora avanzada

Como mejora de mayor nivel, migraría el proyecto a **Firebase o Supabase** para utilizar una base de datos en la nube con autenticación de usuarios, almacenamiento permanente y sincronización en tiempo real. Esto haría que el proyecto estuviera más cerca de una aplicación utilizada en un entorno real.

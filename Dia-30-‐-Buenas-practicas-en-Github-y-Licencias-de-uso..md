# Buenas prácticas al trabajar con Github

1. **Crea un buen README**: Proporciona una descripción clara del proyecto, instrucciones de instalación, ejemplos de uso y cualquier otra información relevante para los colaboradores y usuarios.

>[!TIP]
> Puedes utilizar la siguiente plantilla como   guia: [Plantilla Readme](https://gist.github.com/Trufoplus/a55b206921c7c481aa93838f2d0fb145)
> o esta otra plantilla ->[Plantilla Readme 2](https://github.com/EL-BID/Plantilla-de-repositorio/blob/master/README.md)

2. **Realiza pull requests (PR) significativos**: Antes de fusionar tus cambios en la rama principal, crea un pull request. Describe los cambios realizados y proporciona contexto sobre por qué son necesarios. Esto facilita la revisión por parte de otros colaboradores.

3. **Revisa y comenta el código de otros**: Participa en el proceso de revisión de código. Ofrece comentarios constructivos y sugiere mejoras cuando sea necesario. Esto ayuda a mantener la calidad del código y fomenta un ambiente de colaboración.

4. **Utiliza etiquetas y milestones para la gestión de problemas (issues)**: Organiza y prioriza los problemas utilizando etiquetas y milestones. Esto facilita el seguimiento del progreso del proyecto y la asignación de tareas a los colaboradores.

5. **Mantén la documentación actualizada**: Además del README, documenta cualquier aspecto importante del proyecto, como arquitectura, API, o guías de contribución. Una buena documentación es esencial para que otros colaboradores puedan entender y contribuir al proyecto de manera efectiva.

6. **Sé proactivo en la gestión del código**: No esperes a que otros revisen tu código. Solicita revisiones activamente y participa en la revisión del código de otros. Esto ayuda a mejorar la calidad del código y a fomentar la colaboración en el equipo.

7. **Utiliza las GitHub Actions**: Aprovecha las GitHub Actions para automatizar tareas como la ejecución de pruebas, la generación de documentación, el despliegue de la aplicación, entre otras. Puedes crear tus propias acciones personalizadas o utilizar las acciones predefinidas disponibles en el mercado.

8. **Mantén la seguridad en mente**: Asegúrate de seguir las mejores prácticas de seguridad, como utilizar tokens de acceso de manera segura, evitar la exposición de información sensible en el repositorio y utilizar herramientas de análisis de seguridad estáticas para detectar posibles vulnerabilidades en el código.

9. **Sé colaborativo y abierto a la retroalimentación**: Fomenta un ambiente de colaboración y apertura a la retroalimentación. Escucha las opiniones y sugerencias de otros colaboradores y trabaja en conjunto para mejorar el proyecto continuamente.

10. **Añade una licencia de software**: Incluye una licencia de software en tu repositorio para definir cómo otros pueden usar, modificar y distribuir tu código. Algunas licencias comunes incluyen la Licencia MIT, la Licencia Apache 2.0 y la Licencia GPL. Puedes elegir la licencia que mejor se adapte a tus necesidades y preferencias. Agrega un archivo llamado LICENSE en la raíz de tu repositorio y copia el texto de la licencia que hayas elegido. GitHub proporciona plantillas de licencia que puedes utilizar como punto de partida. 

## Licencias de software en Github

1. **Licencia MIT**: Esta es una licencia de software permisiva que permite a los usuarios hacer casi cualquier cosa con el código, siempre y cuando se incluya el aviso de copyright y la licencia en el software y la documentación. No impone restricciones significativas sobre cómo puede ser utilizado el código. Es una opción popular para proyectos de código abierto debido a su simplicidad y flexibilidad.

2. **Licencia Apache 2.0**: Esta es otra licencia permisiva que permite a los usuarios utilizar, modificar y distribuir el código, pero requiere que se incluya un aviso de copyright y una copia de la licencia en todos los archivos modificados. También incluye una cláusula de patentes que intenta proteger a los usuarios de futuras demandas de patentes por parte de los contribuyentes.

3. **Licencia GPL (GNU General Public License)**: La GPL es una licencia copyleft que garantiza que el código fuente de cualquier trabajo derivado también sea distribuido bajo los términos de la GPL. Esto significa que cualquier proyecto que use código con licencia GPL también debe ser de código abierto y tener su código fuente disponible públicamente. Hay diferentes versiones de la GPL, como la GPLv2 y la GPLv3, con diferentes términos y condiciones.

4. **Licencia BSD**: Hay varias variantes de la licencia BSD, como la licencia BSD de dos cláusulas y la de tres cláusulas. Estas son licencias permisivas que permiten el uso, la modificación y la redistribución del código, siempre y cuando se incluya el aviso de copyright y la licencia en el software y la documentación. Sin embargo, algunas versiones de la licencia BSD pueden incluir una cláusula de no-endorsement que prohíbe el uso del nombre del titular de los derechos de autor con fines de promoción sin permiso.

5. **Licencia LGPL (GNU Lesser General Public License)**: Similar a la GPL, pero menos restrictiva en términos de cómo el código se puede vincular a otras bibliotecas. Permite que el código bajo LGPL se utilice en proyectos de software propietario sin requerir que el código propietario se distribuya bajo la LGPL.

## Agregar una licencia a tu proyecto

1. **Elige una licencia**: Decide qué tipo de licencia deseas usar para tu proyecto. Puedes encontrar una lista de licencias comunes en la [página de licencias de GitHub](https://choosealicense.com/licenses/).

2. **Crea un archivo de licencia**: En la raíz de tu repositorio, crea un archivo llamado `LICENSE` (en mayúsculas). Puedes copiar y pegar el texto de la licencia que hayas elegido, asegurándote de incluir el aviso de copyright y cualquier otra información relevante como nombre, año, en la propia pagina tienes unas seccion "how to apply this license" que te guiara.

3. **Agrega y confirma el archivo de licencia**: Utiliza los comandos de Git para agregar y confirmar el archivo de licencia en tu repositorio. Por ejemplo:
   ```
   git add LICENSE
   git commit -m "Agregada licencia MIT al proyecto"
   git push
   ```

5. **Incluye un aviso de licencia en tu proyecto**: Asegúrate de incluir un aviso de licencia en tu proyecto para informar a los usuarios que están utilizando tu código bajo ciertos términos y condiciones. Esto puede ser un simple comentario en el README.md o un archivo `LICENSE.md` que se encuentre en la raíz del repositorio.

Una vez que hayas completado estos pasos, tu proyecto tendrá una licencia claramente definida y cumplirá con las prácticas comunes de la comunidad de desarrollo de software. Recuerda que la elección de la licencia adecuada es importante, así que asegúrate de revisar cuidadosamente los términos y condiciones de cada licencia antes de elegir una para tu proyecto.

![licensia](https://github.com/Trufoplus/30-dias-git-github/blob/main/Progreso/img/licencia.png)


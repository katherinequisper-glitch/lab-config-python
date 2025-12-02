¿Qué aprendimos sobre separar configuración y código?
Es una paractica fundamental  que permite modificar el comportamiento de la aplicación, como cambiar mensajes o niveles de depuración (debug), sin tener que alterar o recompilar el código fuente. Esto mejora la claridad técnica y la capacidad de la aplicación para adaptarse fácilmente a distintos entornos.

¿Qué pasaría si producción usa parámetros equivocados?
Las consecuencias podrias ser peligrosas respecto a la seguridad.

¿Cómo ayuda Git a mantener el orden del proyecto?
Contribuye al orden y la estabilidad del proyecto mediante la gestión del cambio. Utilizando ramas (como feature/versionado), se aísla el trabajo en nuevas funcionalidades, impidiendo que el código estable en la rama principal (master) se rompa durante el desarrollo. Cada commit debe ser descriptivo, creando un historial claro y rastreable que permite a cualquier desarrollador saber exactamente qué se hizo y por qué.
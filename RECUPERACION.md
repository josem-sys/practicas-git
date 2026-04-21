# Guía de Recuperación  

**¿Qué error simulaste?**  
He borrado  `errores.sh` usando el comando `rm` en la maquina local y después he actualizado el repositorio con git push para borrarlo de la web.  

**¿Qué comandos usastes para recuerar el archivo?**
Primero usé el comando `git checkout HEAD~1 -- errores.sh` para que Git recupere el estado del commit inmediatamente anterior. Después un `commit`para registrar la recuperación, y por último `git push`para devolver el archivo al repositorio en el servidor.  

**¿Qué aprendiste de la experiencia?**
Que Git conserva estados anteriores gracias a los commits, por lo que se pueden recuperar archivos usando `checkout`.




1. he usado el comando mkdir para crear las carpetas: PS C:\Users\Tarda\Desktop\EXAMEN 3\dev_environment> mkdir -p frontend/public frontend/src/components frontend/src/pages frontend/src/styles backend/app backend/config backend/tests database/migrations docs scripts

2. he usado el comando touch para crear todos los archivos: 
tarda@67WX3W3:/mnt/c/Users/Tarda/Desktop/EXAMEN 3/dev_environment$ touch README.md frontend/public/index.html frontend/src/App.js frontend/src/styles/main.css backend/app/server.js ackend/config/config.json scripts/deploy.sh

3.1 He instalado nano con sudo apt update sudo apt install nano
3.2 He entrado al archivo que me interesa poniendo la ruta: nano frontend/public/index.html
he escrito 1 linea en el archivo y he guardado con ctrl + O. He salido con ctrl + X. He repetido el proceso para editar app.js y main.css.

4.1 Con el comando ls -R he visto todo el contenido del proyecto: tarda@67WX3W3:/mnt/c/Users/Tarda/Desktop/EXAMEN 3/dev_environment$ ls -R
4.2 con ls -la aparecen los archivos ocultos
4.3 frontend/src muestra el contenido de esa carpeta

5.1 con mkdir backup he creado la carpeta backup
5.2 con cp -r frontend backup/ he copiado la carpeta frontend
5.3 con cp backend/app/server.js backup/ he copiado el archivo js en backup

6.1 he usado mv frontend/src/styles/main.css frontend/public/ para mover el archivo main.css
6.2 con el comando tarda@67WX3W3:/mnt/c/Users/Tarda/Desktop/EXAMEN 3/dev_environment$ mv frontend/src/App.js frontend/src/app.js queria renombrar el archivo pero me decia que eran lo mismo ya que windows no distingue mayusculas y minusculas asi que lo he renombrado 2 veces: mv frontend/src/App.js frontend/src/nombre.js
mv frontend/src/nombre.js frontend/src/app.js
6.3 He movido config.json asi: mv backend/config/config.json backend/app

7.1: con chmod 700 scripts/deploy.sh he hecho el archivo ejecutable solo para el propietario
7.2 con chmod 640 backend/app/server.js he hecho que el archivo sea de lectura/escritura para propietario y lectura para grupo. Como el archivo estaba copiado en 2 carpetas lo he vuelto a modificar con chmod 640 backup/server.js
7.3 he usado chmod 444 README.md para hacerlo de solo lectura para  todos. con ls -l verifico los permisos

8.1 con rm -r frontend/src/components he borrado la carpetay con ls he verificado que no esté
8.2 con cp -r backup/frontend . la he recuperado

9.1 no he eliminado la carpeta temp porque no existe pero si existiera usaria el comando rm y la ruta
9.2 me pide eliminar server_backup.js pero no lo he borrado porque no se llama asi. Hay un server.js dentro de la carpeta backup y si quisiera borrarlo ejecutaria el siguiente comando: rm -r backup/server
9.3 con ls -R veo la estructura completa
9.4 con pwd veo la ruta actual
9.5 con history veo el historial


3.1 con top veo los procesos que consumen cpu. El script ejecuta varios procesos yes en segundo plano que generan salida infinita, provocando un consumo elevado de CPU al ejecutarse a la vez. con killall yes solucionamos el problema

3.2 He usado ps aux para obtener la lista completa de procesos activos en el sistema
Con top he visto procesos en tiempo real.
Se identificaron procesos sospechosos como yes (ejecución infinita) y dd (creación masiva de archivos).
Para solucionarlo usaria pkill yes (que ya lo he hecho antes) y pkill dd (para matar la creacion masiva de archivos)

3 he usado free -h despues top y despues ps aux --sort=-%mem | head
El script ejecuta comandos que afectan directamente a la memoria del sistema, como:
cat /dev/zero | head -c 300M > /tmp/mem_test1 &
cat /dev/zero | head -c 300M > /tmp/mem_test2 &
Estos procesos generan grandes cantidades de datos que se almacenan temporalmente en memoria y luego se escriben en disco, provocando un aumento del consumo de recursos. Además, los procesos en segundo plano contribuyen a una mayor carga general del sistema. Lo podemos solucionar con kill PID o pkill

4 he usado los comandos df -h (uso general del disco) , du -sh /* (los que ocupan mas espacio)  y du -sh /tmp/*

Se detecta /tmp/test_disk como el directorio principal de consumo, asi que lo borramos: rm -r /tmp/test_disk

5: El problema lo está causando el script que se ha ejecutado, porque lanza varios procesos a la vez que saturan el sistema
Por un lado, hay procesos como yes, que se quedan ejecutándose sin parar y consumen CPU todo el rato. Por otro lado, hay procesos como dd y los comandos de copia de /dev/zero, que están creando muchos archivos y generando carga de disco y memoria. Son procesos que no se detienen solos, se quedan en segundo plano y están haciendo trabajar de mas al sistema.

6. Se puede solucionar el problema deteniendo los procesos problemáticos (yes, dd, cat), liberando memoria y eliminando los archivos creados en /tmp/test_disk, devolviendo el sistema a un estado normal.

7. Se ejecuta top y ps aux para comprobar que ya no hay procesos sospechosos activos
Se usa free -h para verificar que la memoria ha sido liberada.
Se usa df -h para comprobar el uso general del disco.
Se usa du -sh para confirmar que /tmp/test_disk ya no ocupa espacio o ha sido eliminado.
Vemos que el sistema está estable y sin procesos del script activos.



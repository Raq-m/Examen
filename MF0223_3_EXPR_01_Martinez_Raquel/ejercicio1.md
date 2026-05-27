1. Los nombres de networks están escritos diferente, uno es net_devXX y el otro net_dev_XX. Corrijo el 2o para que los dos sean net_devXX. 
2. Borro la linea de versión 3.8 porque puede no ser compatible con versiones más modernas de Docker
3. Con ubuntu no se puede acceder a un puerto, por lo que no puede funcionar el puerto 3000. ELimino esa linea 'ports'
4. la version de ubuntu no está completa, pone solo 22. Lo cambio a 22.04

### 8. Considere un sistema cuya memoria principal se administra mediante la técnica de paginación por demanda. Considere las siguientes medidas de utilización: 
- Utilización del procesador: 20%  
- Utilización del dispositivo de paginación: 97,7%  
- Utilización de otros dispositivos de E/S: 5%     

Cuales de las siguientes acciones pueden mejorar la utilización del procesador:   
a) Instalar un procesador más rápido   
b) Instalar un dispositivo de paginación mayor   
c) Incrementar el grado de multiprogramación   
d) Instalar mas memoria principal   
e) Decrementar el quantum para cada proceso 

a. No mejoraría la utilización del procesador, ya que solo aumentaría su velocidad, en todo caso, disminuiría el porcentaje de tiempo en uso.  
b. Mejoraría la utilización del procesador, ya que, al permitir aumentar la velocidad de paginación, disminuiría el tiempo de uso del mismo, lo cual permitiría que los procesos pasaran más tiempo ejecutándose en el procesador.  
c. No mejoraría la utilización del procesador, debido a que solo perjudicaría aún más al mismo ya que se requeriría de una mayor utilización del dispositivo de paginación al trabajar con working sets más pequeños.  
d. Permitiría que los working sets sean mayores, de manera que más páginas de los procesos se mantengan cargadas en memoria y requiriendo un menor uso del dispositivo de paginación.  
e. No mejoraría la utilización del procesador, porque esta medida sirve para beneficiar a los procesos I/O-bound, los cuales no son muchos, considerando que la utilización de otros dispositivos de E/S es solo de un 5%.     
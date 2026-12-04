### 7. Considere un sistema cuya memoria principal se administra mediante la técnica de paginación por demanda que utiliza un dispositivo de paginación, algoritmo de reemplazo global LRU y una política de asignación que reparte marcos equitativamente entre los procesos. El nivel de multiprogramación es actualmente, de 4. 
Para los siguientes 2 casos  que se obtuvieron las mediciones:   
    a) Uso de CPU del 13%, uso del dispositivo de paginación del 97%.   
    b) Uso de CPU del 87%, uso del dispositivo de paginación del 3%.     
    c) Uso de CPU del 13%, uso del dispositivo de paginación del 3%.   
Analizar: 
- ¿Qué sucede?  
- ¿Puede incrementarse el nivel de multiprogramación para aumentar el uso de la CPU? 
- ¿La paginación está siendo útil para mejorar el rendimiento del sistema?   
  
    
a. Lo que sucede se conoce como hiperpaginación o _thrashing_, es decir, que el CPU se ocupa mayormente por el proceso de paginación, al no encontrar la página buscada por el proceso. Esto es debido a dos factores, en primer lugar, debido a la politica de asignación equitativa de marcos entre los procesos ya que esto genera la falta de marcos necesarios para mantener un working set adecuado para un proceso, y al mismo tiempo el "malgastar" marcos en procesos que no requieren demasiados; y en segundo lugar, la razón entre el nivel de multiprogramación (cuatro) y el número de marcos disponibles en memoria, ya que es posible que se necesite un menor nivel de multiprogramación para que cada proceso pueda expandir su working set y no se generen demasiados fallos de página.  
No, de hecho, es preferible decrementar el nivel de multiprogramación por las razones mencionadas.  
Al contrario, la paginación está ocupando el 97% del tiempo de CPU, por lo que impide a los procesos ejecutarse en el tiempo esperado.  
  
b. En este caso, los working sets de los procesos entran en su mayoría en memoria principal, lo que permite destinar el tiempo de CPU a ejecutar los procesos, encontrando, la mayor parte de las veces, la página buscada cargada en memoria, a su vez podemos ver que los procesos pasan el 87% del tiempo ejecutándose en la CPU, lo que indica que son procesos CPU-bound.  
Sí, es posible aumentar el grado de multiprogramación para aumentar el uso de la CPU, quizás disminuyendo equitativamente el working set del resto de procesos y aumentando el uso del dispositivo de paginación. Sin embargo, no existe tanto margen entre las cotas superior e inferior esperadas para la tasa de fallos de página, por lo que no se espera ni aumentar ni disminuir demasiado el working set.
Sí, ya que el rendimiento del sistema aumenta al poder alojar las páginas que requiere cada proceso para funcionar, sin encontrarse con muchos fallos de página y manteniendo un working set lo suficientemente grande para ello.

c. Por último, en este otro caso, los working sets de los procesos entran en su mayoría en memoria principal, verificado por el poco tiempo de uso del dispositivo de paginación. Sin embargo, vemos que los procesos pasan el 13% del tiempo ejecutándose en la CPU, lo que indica que son procesos I/O-bound.  
Sí, es recomendado aumentar el grado de multiprogramación, ya que los procesos I/O-bound no requieren de mucho tiempo de CPU, de manera que queda disponible para que se ejecuten otros procesos mientras se utilizan los dispositivos de E/S. Es por esto que, al aumentar el grado de multiprogramación, teniendo en cuenta de que existe un margen para alcanzar un estado de hiperpaginación, estaríamos aumentando el uso de la CPU.     
Sí, ya que el rendimiento del sistema aumenta al poder alojar las páginas que requiere cada proceso para funcionar, sin encontrarse con muchos fallos de página y manteniendo un working set lo suficientemente grande para ello.
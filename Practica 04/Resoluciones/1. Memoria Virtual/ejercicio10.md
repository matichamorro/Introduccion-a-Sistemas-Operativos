### 10. Considere las siguientes secuencias de referencias a páginas de los procesos A y B, donde se muestra en instante de tiempo en el que ocurrió cada una (1 a 78):

a. Considerando una ventana ∆=5, indique cuál sería el conjunto de trabajo de los procesos A y B en el instante 24 ($WS_A(24)$ y $WS_B(24)$)  
    $WS_A(24) =$ { $4,5,6$ }   
    $WS_B(24) =$ { $2,3,6,5$ }   
b. Considerando una ventana ∆=5, indique cuál sería el conjunto de trabajo de los procesos A y B en el instante 60 ($WS_A(60)$ y $WS_B(60)$) 
    $WS_A(60) =$ { $1,2,3,4,5$ }   
    $WS_B(60) =$ { $3,4,5$ }   
c. Para el los WS obtenidos en el inciso a), si contamos con 8 frames en el sistema ¿Se puede indicar que estamos ante una situación de trashing? ¿Y si contáramos con 6 frames?  
    Con 8 frames, no se encuentra una situación de thrashing, debido a que los working sets indican 7 frames en uso en total. Sin embargo, con 6 frames se nos presentaría un caso de hiperpaginación, para lo cual se recomienda disminuir los working sets.
d. Considerando únicamente el proceso A, y suponiendo que al mismo se le asignaron inicialmente 4 marcos, donde el de reemplazo de páginas es realizado considerando el algoritmo FIFO. ¿Cuál será la tasa de fallos en el instante 38 de páginas suponiendo que la misma se calcula contando los fallos de páginas que ocurrieron en las últimas 10 unidades de tiempo?  

| Instantes -> | Antes | 29 | 30 | 31 | 32 | 33 | 34 | 35 | 36 | 37 | 38 |  
| :-------: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| F1 | 1 | 1 | 1 | 1 | 1 | 5 | 5 | 5 | 5 | 5 | 5 |
| F2 | 4 | 4 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 |
| F3 | 5 | 5 | 5 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 |
| F4 | 6 | 6 | 6 | 6 | 4 | 4 | 4 | 4 | 4 | 4 | 4 |
| PF | ... |  | X | X | X | X |  |  |  | X |  | 

La tasa de fallos es de: $\frac{5}{10} = 0,5$.  
  
e. Para el valor obtenido en el inciso d), si suponemos que el S.O. utiliza como límites superior e inferior de tasa de fallos de páginas los valores 2 y 5 respectivamente ¿Qué acción podría tomar el Kernel respecto a la cantidad de marcos asignados al proceso?  
   
Cota inferior de tasa de fallos: $\frac{2}{10} = 0,2$.  
Cota superior de tasa de fallos: $\frac{5}{10} = 0,5$.    
Al alcanzar la cota superior de PFF, el SO podría buscar aumentar la cantidad de frames asignados al proceso, para ampliar su working set. Esto desencadena uno de 3 posibles casos:
- En caso de haber frames libres, se le asignan al proceso A
- En caso de no haber frames libres, busca un proceso que supere o alcance la cota inferior establecida, lo cual indica que le sobran frames asignados, para quitárselos y otorgárselos al proceso A.
- En caso de no haber procesos que superen o alcancen la cota inferior de PFF establecida, se produce un caso de hiperpaginación o _thrashing_, lo cual indica que debe reducirse el grado de multiprogramación.


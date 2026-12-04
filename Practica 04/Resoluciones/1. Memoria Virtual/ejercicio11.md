### 11. Considere un Kernel que trabaja con la técnica de PFF  y suponga diferentes escenarios respecto a un conjunto de 8 procesos y sus tasa de fallos de páginas (0 <=  p <= 1) 
1. Si consideramos que PFF utiliza una cota inferior de 3  y una cota superior de 6, para cada escenario indique la situación del sistema y qué acciones deberá llevar adelante el kernel para mitigar  algún problema.  
2. Si consideramos que a lo planteado en 1), se suma la meta de tener al menos 20 frames libres, indique en cuales de losescenarios el kernel debería llevar adelante alguna acción y cuál sería.  


1) 
- Escenario 1: Primero, se deben distribuir los 100 frames libres entre los procesos 3, 4, 5, 6, 7 y 8. Si no fuera suficiente, se debe quitar frames del proceso 2, el único por debajo de la cota inferior, al cual le sobran frames libres. Incluso si no alcanzara, se deben descargar procesos a SWAP y redistribuir los frames asignados, hasta que todos tengan una PFF menor a la cota superior, 0,6.

- Escenario 2: Se deben quitar frames del proceso 2, el único por debajo de la cota inferior, al cual le sobran frames libres. Si eso no alcanza, se deben descargar procesos a SWAP y redistribuir los frames asignados, hasta que todos tengan una PFF menor a la cota superior, 0,6.

- Escenario 3: Primero, se deben distribuir los 150 frames libres entre todos los procesos. Si no fuera suficiente, se deben descargar procesos a SWAP y redistribuir los frames asignados, hasta que todos tengan una PFF menor a la cota superior, 0,6.

- Escenario 4: Se deben descargar procesos a SWAP y redistribuir los frames asignados a esos procesos, hasta que todos tengan una PFF menor a la cota superior, 0,6.

- Escenario 5: Existen 80 frames libres y todos los procesos disponen de demasiados frames, los cuales hacen que la PFF traspase la cota inferior, es decir, que se les podrían quitar frames asignados. Podría aumentarse el grado de multiprogramación para aprovechar ambas cosas.

- Escenario 6: Se debe aumentar el grado de multiprogramación al mismo tiempo que se les quitan frames asignados a todos los procesos, para aprovechar los frames libres.

2) 
- Escenario 1: Primero, se deben distribuir 80 de los 100 frames libres entre los procesos 3, 4, 5, 6, 7 y 8. Si no fuera suficiente, se debe quitar frames del proceso 2, el único por debajo de la cota inferior, al cual le sobran frames libres. Incluso si no alcanzara, se deben descargar procesos a SWAP y redistribuir los frames asignados, hasta que todos tengan una PFF menor a la cota superior, 0,6, y existan 20 frames libres.

- Escenario 2: Se deben quitar frames del proceso 2, el único por debajo de la cota inferior, al cual le sobran frames libres. Si eso no alcanza, se deben descargar procesos a SWAP y redistribuir los frames asignados, hasta que todos tengan una PFF menor a la cota superior, 0,6, y existan 20 frames libres.

- Escenario 3: Primero, se deben distribuir 130 de los 150 frames libres entre todos los procesos. Si no fuera suficiente, se deben descargar procesos a SWAP y redistribuir los frames asignados, hasta que todos tengan una PFF menor a la cota superior, 0,6, y existan 20 frames libres.

- Escenario 4: Se deben descargar procesos a SWAP y redistribuir los frames asignados a esos procesos, hasta que todos tengan una PFF menor a la cota superior, 0,6, y existan 20 frames libres.

- Escenario 5: Existen 80 frames libres, de los cuales podemos disponer de 60, y todos los procesos tienen asignados demasiados frames, los cuales hacen que la PFF traspase la cota inferior, es decir, que se les podrían quitar frames asignados. Podría aumentarse el grado de multiprogramación para aprovechar ambas cosas. 

- Escenario 6: Se debe aumentar el grado de multiprogramación al mismo tiempo que se les quitan frames asignados a todos los procesos, para aprovechar los frames libres y para lograr mantener 20 frames libres.
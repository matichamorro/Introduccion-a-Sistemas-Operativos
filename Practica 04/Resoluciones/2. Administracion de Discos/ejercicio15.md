### 15. (C,H,S) Cylinder-head-sector y LBA (Logical Block Addressing)
Originalmente, los sectores de un disco se identificaban por la terna de valores (C,H,S) esto es Cylinder-head-sector (Cilindro, Cabeza , Sector), con C desde 0 hasta la cantidad de cilindros menos 1, H desde 0 hasta la cantidad de cabezas lecto/grabadoras menos 1 y S desde 1 hasta la cantidad de sectores por pista.  
En los ‘90 los controladores de disco reemplazaron la identificación de los sectores por un modelo numérico denominado  LBA (Logical Block Addressing). La numeración comenzaba en 0 y alcanzaba la cantidad total de sectores menos 1. Cada sector en formato (C,H,S) se puede traducir al LBA a partir de la siguiente fórmula:   
$$ A=(C\times(N_{heads})+H)\times(N_{sectors})+(S-1)\ $$
Donde: 
- $A$ es el valor LBA a obtener 
- $N_{heads}$ es la cantidad de cabezas lecto/grabadoras 
- $N_{sectors}$ es la cantidad de sectores por pista   

También se puede obtener el valor de la terna (C,H,S) a partir de un valor LBA con las siguientes fórmulas:  
- $C = LBA$ $div$ $(N_{heads} \times N_{sectors})$  
- $H =$ ($LBA$ $mod$ $(N_{heads} \times N_{sectors}))$ $mod$ $N_{sectors}$ 
- $S = LBA$ $mod$ $(N_{heads} \times N_{sectors})$ $mod$ $N_{sectors}+1$  
  
  
1. Si se tiene un disco con 1020 cilindros, 16 cabezas y 63 sectores por pista, calcule la cantidad total de sectores que tendrá el disco  y determine el valor LBA para las siguientes ternas (C,H,S):  
- Cantidad total de sectores en el disco: $(16\times2)\times1020\times63=2.056.320$ sectores.  
a. (3, 2, 1) $\to$ $A=(3\times16+2)\times63+(1-1)=3.150$  
b. (0, 0, 1) $\to$ $A=(0\times16+0)\times63+(1-1)=0$  
c. (1019, 15, 63) $\to$ $A=(1019\times16+15)\times63+(63-1)=1.028.159$   
d. (500, 8, 44) $\to$ $A=(500\times16+8)\times63+(44-1)=504.547$  

2. Determine el valor de la terna (C,H,S) para los siguientes valores LBA:    
a. 1    
    - $C \to 1$ $div$ $(16 \times 63)=0$  
    - $H \to 1$ $mod$ $(16 \times 63)$ $mod$ $63=1$
    - $S \to 1$ $mod$ $(16 \times 63)=1$ $mod$ $63+1=2$     

b. 100   
    - $C \to 100$ $div$ $(16 \times 63)=0$  
    - $H \to 100$ $mod$ $(16 \times 63)$ $mod$ $63=27$
    - $S \to 100$ $mod$ $(16 \times 63)=100$ $mod$ $63+1=28$  

c. 14890   
    - $C \to 14890$ $div$ $(16 \times 63)=14$  
    - $H \to 14890$ $mod$ $(16 \times 63)$ $mod$ $63=22$
    - $S \to 14890$ $mod$ $(16 \times 63)=778$ $mod$ $63+1=23$  

d. 45687   
    - $C \to 45687$ $div$ $(16 \times 63)=45$  
    - $H \to 45687$ $mod$ $(16 \times 63)$ $mod$ $63=12$
    - $S \to 45687$ $mod$ $(16 \times 63)=327$ $mod$ $63+1=13$   
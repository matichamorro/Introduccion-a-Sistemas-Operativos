### 9. Considere el siguiente programa: 
```C
#define Size 64 
int A[Size; Size], B[Size; Size], C[Size; Size]; 
int register i, j; 
for (j = 0; j < Size; j ++) 
    for (i = 0; i < Size; i++) 
        C[i; j] = A[i; j] + B[i; j]; 
```
Si asumimos que el programa se ejecuta en un sistema que utiliza paginación por demanda para administrar la memoria, donde cada página es de 1Kb. Cada número entero (int) ocupa 4 Bytes. Es claro que cada matriz requiere de 16 páginas para almacenarse. Por ejemplo: A[0,0]..A[0,63], A[1,0]..A[1,63], A[2,0]..A[2,63] y A[3,0]..A[3,63] se almacenará en la primera página.   
Asumamos que el sistema utiliza un working set de 4 marcos para este proceso. Uno de los 4 marcos es utilizado por el programa y los otros 3 se utilizan para datos (las matrices). También consideramos que para los índices “i” y “j” se utilizan 2 registros, por lo que no es necesario el acceso a la memoria para estas 2 variables.      
a. Analizar cuántos fallos de páginas ocurren al ejecutar el programa (considere las veces que se ejecuta C[i,j] = A[i,j] + B[i,j])   
b. Puede ser modificado el programa para minimizar el número de fallos de páginas. En caso de ser posible indicar la cantidad de fallos de páginas que ocurren.   


a. Teniendo en cuenta que se cuenta con 3 frames para las matrices y se cuenta con 3 matrices, se guarda una página de cada una a la vez. Al guardar 4 filas en cada página, se generará un fallo de página para cada matriz, tres en total, cada 4 iteraciones del for i. Por lo que serán en total: $64 \times \frac{64}{4} \times 3 = 3072$ fallos de página.    
Se sumaría un fallo de página extra al cargar el código del programa? 

b. Si se invirtieran los ciclos for, se recorrería por filas en lugar de columnas, lo cual implicaría generar menos fallos de página. En total serían $\frac{64}{4} \times 3 = 48$ fallos de página.
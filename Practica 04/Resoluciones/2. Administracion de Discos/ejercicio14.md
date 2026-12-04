### 14. Suponga un disco con las siguientes características:  
- 7 platos con 2 caras utilizables cada uno.  
- 1100 cilindros, con 300 sectores por pista, donde cada sector es 512 bytes.  
- Seek Time de 10 ms  
- 9000 RPM .  
- Velocidad de Transferencia de 10 MiB/s (Mebibytes por segundos).   

a. Calcule la capacidad total del disco.  
b. ¿Cuántos sectores de disco se requerirían si se quiere almacenar 3 MiB(MebiBytes) de datos?  
c. Calcule el tiempo de latencia.    
   
a) $(7 \times 2) \times 1100 \times 300 \times 512$ bytes $= 2.365.440.000$ bytes $\approx 2.255,8$ MiB $\approx 2,2$ GiB  
   
b) $2^0$ sectores $= 512$ bytes  
    $3$ MiB $= 3.145.728$ bytes   
    $3.145.728 / 512 = 6.144$ sectores necesarios  
     
c) $9.000$ RPM $\to 60$ seg $= 60.000$ ms (es decir, $9.000$ revoluciones cada $60.000$ ms)  
    $\frac{60.000}{9.000} = 6,66..$ ms por revolución = $3,33..$ ms por media revolución (tiempo estimado de latencia)  

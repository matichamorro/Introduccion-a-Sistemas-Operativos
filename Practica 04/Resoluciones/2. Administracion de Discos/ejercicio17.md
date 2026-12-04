### 17. ¿Alguno de los algoritmos analizados en el ejercicio anterior pueden causar inanición de requerimientos?  
- FCFS (First Come, First Served):
    No puede causar inanición, porque le da la misma prioridad a todos los requerimientos, por orden de llegada.
- SSTF (Shortest Seek Time First):
    Puede causar inanición, esto es debido a que prioriza el requerimiento más cercano al anterior buscado, lo que permite que se den situaciones en las que se incorporen nuevos requerimientos más cercanos al último buscado que aquellos que esperaban desde el principio.
- Scan:
    Evita la inanición porque el cabezal recorre los requerimientos de forma ordenada en una dirección, garantizando que los requerimientos pendientes en el siguiente barrido sean atendidos en un tiempo acotado.
- Look:
    Evita la inanición porque el cabezal recorre los requerimientos de forma ordenada en una dirección, garantizando que los requerimientos pendientes en el siguiente barrido sean atendidos en un tiempo acotado.
- C-Scan (Circular Scan):
    Evita la inanición porque el cabezal recorre los requerimientos de forma ordenada en una dirección, garantizando que los requerimientos pendientes en el siguiente barrido sean atendidos en un tiempo acotado.
- C-Look (Circular Look):
    Evita la inanición porque el cabezal recorre los requerimientos de forma ordenada en una dirección, garantizando que los requerimientos pendientes en el siguiente barrido sean atendidos en un tiempo acotado.
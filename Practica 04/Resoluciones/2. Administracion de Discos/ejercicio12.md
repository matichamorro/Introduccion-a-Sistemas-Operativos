### 12. Describa en forma sintética, cómo es la organización física de un disco rígido, puede utilizar gráficos para mayor claridad.  

- Un disco rígido está organizado en platos. Cada plato tiene 2 caras, que están separadas en pistas, que a su vez están separadas en sectores.
- Un cilindro son todas las n-ésimas pistas de todas las caras. Como están a la misma distancia del eje de rotación, son las pistas que que las cabezas pueden leer/escribir simultáneamente sin mover el brazo actuador.
- El sector es la unidad mínima de almacenamiento, aunque el kernel puede usar clusters, lo que hace que la unidad mínima de trabajo del SO pueda ser mayor a 1 sector.
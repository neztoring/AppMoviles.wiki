


# **Micro-Optimizaciones**



**1. Lint**
---------
-------
**Identificación**


![image](https://github.com/neztoring/AppMoviles/assets/20029761/d0815f90-d37c-4e33-8d23-257dac4fa5ad)




**Solución**

Se solucionan todos los incidentes resportados en el reporte en al sección Performance->Unused Resources

![image](https://github.com/neztoring/AppMoviles/assets/20029761/3735c3f6-0c9d-4ff5-bc1c-d637fe17b410)




**2. Identificación Manual**
---------
-----

2.1 **Cantidad innecesaria de objetos con corto tiempo de vida**

2.2 **Validar el uso de ciclos externos**

2.3 **Uso de funciones como filter en ligar de ciclos**




**3. Consumo de Memoria de la app**

3.1. **Almacenamiento de imágenes en caché**

Las imágenes de la consulta de todos los albumes, se esta almacenando en el caché local, mediante Glide.

<img width="458" alt="Captura de pantalla 2023-05-10 a la(s) 5 34 42 p m" src="https://github.com/neztoring/AppMoviles/assets/42516007/72df1dda-1f02-4633-bb8f-b2426cb4bbe1">

---------
-----
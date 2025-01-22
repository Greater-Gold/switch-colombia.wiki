La carpeta de `./notebooks/plot` contiene una serie de herramientas que facilitarán el estudio de las outputs suministradas por el modelo, cada uno de estos cuadernos presenta una serie de inputs que pueden ser modificados por el usuario. Por ejemplo, en caso de querer comparar outputs de otro modelo).

A continuación se detallan los notebooks existentes, recuerde que es necesario tener un visualizador de notebooks como Jupyter Notebook o alguna extensión de Visual Studio Code. En caso de ser necesario, puede encontrar más información acerca del funcionamiento de cada uno dentro del propio archivo.

* `dispatch.ipynb` **Comparativa general por tecnología de la generación reportada desde XM con el output del despacho de Switch.** En este notebook se presentan los resultados de la serie temporal generada de Switch Colombia de manera general, a manera de agrupación de las tecnologías de generación (Eolica, Solar, Water, Térmica y Menores). También se presenta un año base con su respectivo error general.
![image](https://github.com/user-attachments/assets/429f9a51-4aff-468a-9aa8-ca94a7f53999)
* `dispatch_by_plant.ipynb` Comparativa específica por planta y tecnología de la generación reportada desde XM con el output del despacho de Switch.
* `scenario_sample.ipynb` Ejemplo de escenario real planteado por XM y aplicado a Switch, con los resultados obtenidos por XM.
Modifying the model refers to change the inputs that Switch takes in order to run the model. There are two types of them (inputs) that you can tweak, the `non-generated inputs` and the `generated inputs`. We will out best on this page to provide descriptions and explanations on exactly what they do in order to make your life easier. However it is recommended to visit the official [Switch Documentation](https://ars.els-cdn.com/content/image/1-s2.0-S2352711018301547-mmc1.pdf) if you would like to know more about it.

## 1. Non-Generated Inputs
These inputs refers to everything that can't be generated using a script because it depends on external information such as new projects, new technologies or any input that is directly attached to the real world. In order to add or modify them, you must manually `edit` the file.

Find the `non-generated inputs` in the following `.csv` files:
* `financials`: 
* `fuels`: 
* `load_zones`: 
* `gen_build_costs`: 
* `gen_build_predetermined`: 
* `gen_info`: 
* `Non_fuel_energy_sources`:


## 2. Generated Inputs
> Note: Make sure to have your `non-generated inputs` ready before running `/notebooks/generate/main.ipynb` since this script relies heavily on them, which could make Switch not solve the model properly.
Switch tiene una serie de variables que necesitan ser definidas en el tiempo, es por eso que en `switch-colombia` se incluye un generador único desde el cual pueden crearse todos los archivos necesarios relacionados a las series temporales sin mayor esfuerzo y es uno de los aspectos más importantes de este trabajo.

Find the `generated inputs` in the following `.csv` files:
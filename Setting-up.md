> Note for advanced users: If you have experience working with Python Environment Managers such as Conda, feel free to use them. We actually recommend it.

## Install Switch-Colombia Model
Download all files from the [Github Repository](https://github.com/Greater-Gold/switch-colombia). Go into the root folder and run the following command. Make sure to have `python>=3.9` and `pip` installed.
```
pip install .
```
This command will install the `swcol` package on the selected Python Environment, which contains some required libraries to transform and plot the results in the Python Notebooks. Once everything is installed correctly, [try to run one of the plot notebooks](https://github.com/Greater-Gold/switch-colombia/wiki/Using-the-plots) on `./notebooks/plot/`

## Install Switch (Optional)
**The installation of this package is only required in order to modify or create new inputs of the switch-colombia model. Skip this step if you are only interested in analyze the results.** Otherwise, follow the [pre-tutorial instructions](https://github.com/switch-model/switch_tutorial/raw/master/Switch_Pre-Tutorial_Instructions.pdf) to install Switch and set it up for the tutorial. Then follow the [tutorial itself](https://github.com/switch-model/switch_tutorial/raw/master/Switch_Tutorial.pdf).

Switch is an open-source power system planning model that is uniquely suited for designing and studying future power systems that may have large shares of renewable energy, storage and/or demand response. It optimizes investment decisions for renewable and conventional generation, battery or hydrogen storage, hydro and other assets, based on how they would be used during a collection of sample days in many future years. This allows it to identify the least-cost system design to meet policy goals such as carbon or renewable energy targets while maintaining a reliable supply of power. It is an ideal choice for "what if" analyses of the cost of decarbonization or the appropriate role of new technologies.

Once you have everything installed, try running the model in the `./model` folder (Remember to activate your Python Environment if you are using a Manager).
```
switch solve
```
It should take up to 5-10 minutes depending on your machine.
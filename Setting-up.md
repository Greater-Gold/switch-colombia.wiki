> Note for advanced users: If you have experience working with Python Environment Managers such as Conda, feel free to use them. It's actually recommended.

## Prerequisites: Install Jupyter Notebook or Visual Studio Code Extension

To work with the notebooks provided in the Switch-Colombia repository, you need to have either Jupyter Notebook or the Visual Studio Code (VS Code) Jupyter extension installed on your system. Here’s how to set them up:

### Option 1: Install Jupyter Notebook
Jupyter Notebook is an open-source web application that allows you to create and share documents that contain live code, equations, visualizations, and narrative text.

#### Steps to Install:
1. **Ensure Python is Installed**
   - Install Python version ≥3.9 if not already installed. You can download it from the [official Python website](https://www.python.org/downloads/).
   
2. **Install Jupyter Notebook**
   - Open your terminal or command prompt and run the following command:
     ```
     pip install notebook
     ```
   - Verify the installation by running:
     ```
     jupyter notebook
     ```
     This command will start the Jupyter Notebook server, and you can access it in your web browser.

For more details, refer to the [Jupyter documentation](https://jupyter.org/install).

---

### Option 2: Install Visual Studio Code (VS Code) and Jupyter Extension
VS Code is a powerful code editor that supports Jupyter notebooks through an extension.

#### Steps to Install:
1. **Install Visual Studio Code**
   - Download and install VS Code from the [official website](https://code.visualstudio.com/).

2. **Install Python Extension**
   - Open VS Code, go to the Extensions view by clicking on the Extensions icon in the Activity Bar or pressing `Ctrl+Shift+X`.
   - Search for "Python" and install the Microsoft Python extension.

3. **Install Jupyter Extension**
   - In the Extensions view, search for "Jupyter" and install the extension provided by Microsoft.

4. **Install Jupyter Notebook Support in Python Environment**
   - Open your terminal in VS Code and run the following command:
     ```
     pip install notebook
     ```

5. **Open and Run Notebooks**
   - Open any notebook file (with `.ipynb` extension) in VS Code and execute the code cells using the provided interface.

For detailed instructions, refer to the [VS Code Jupyter documentation](https://code.visualstudio.com/docs/datascience/jupyter-notebooks).

---

## Install Switch-Colombia Model
Download all files from the [Github Repository](https://github.com/Greater-Gold/switch-colombia). Go into the root folder and run the following command. Make sure to have `python>=3.9` and `pip` installed.
```
pip install .
```
This command will install the `swcol` package on the selected Python Environment, which contains some required libraries to transform and plot the results in the Python Notebooks. Once everything is installed correctly, [try to run one of the plot notebooks](https://github.com/Greater-Gold/switch-colombia/wiki/Plotting-the-Model) on `./notebooks/plot/`.

---

## Install Switch (Optional)
**The installation of this package is only required in order to modify or create new inputs of the switch-colombia model. Skip this step if you are only interested in analyzing the results.** Otherwise, follow the [pre-tutorial instructions](https://github.com/switch-model/switch_tutorial/raw/master/Switch_Pre-Tutorial_Instructions.pdf) to install Switch and set it up for the tutorial. Then follow the [tutorial itself](https://github.com/switch-model/switch_tutorial/raw/master/Switch_Tutorial.pdf).

Switch is an open-source power system planning model that is uniquely suited for designing and studying future power systems that may have large shares of renewable energy, storage, and/or demand response. It optimizes investment decisions for renewable and conventional generation, battery or hydrogen storage, hydro, and other assets, based on how they would be used during a collection of sample days in many future years. This allows it to identify the least-cost system design to meet policy goals such as carbon or renewable energy targets while maintaining a reliable supply of power. It is an ideal choice for "what if" analyses of the cost of decarbonization or the appropriate role of new technologies.

Once you have everything installed, try running the model in the `./model` folder (Remember to activate your Python Environment if you are using a Manager).
```
switch solve
```
It should take up to 5-10 minutes depending on your machine.
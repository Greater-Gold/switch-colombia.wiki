Switch Colombia provides an easy way to generate and analyze new data. Since it is based on Switch inputs, simply changing the file paths in the notebook variables will allow you to analyze a different model without issues.

To create a new model from Switch Colombia, follow these steps:

1. **Make a Copy of the `/model` Folder**  
   Create a duplicate of the `/model` folder and rename it to match your new model. For example: `/another_model`.

2. **Update Paths in Generators and Plots**  
   Modify the paths in the generator and plot scripts located in `/notebooks/generators` and `/notebooks/plots`, respectively.

3. **Adjust Inputs**  
   Update your inputs as explained in the [Modifying the Model Guide](https://github.com/Greater-Gold/switch-colombia/wiki/Modifying-the-model).

4. **Run the New Model**  
   Try running the model in the `./another_model` folder.  
   *(Remember to activate your Python environment if you are using a package manager.)*

   ```bash
   switch solve
   ```
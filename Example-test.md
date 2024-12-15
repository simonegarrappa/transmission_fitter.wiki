# Example test

This quick example will be ideal to test your installation and that most of the basic features are correctly working in your system. 
First import the following modules

```python
import os
from transmission_fitter.analysis_tools import LAST_ABSCAL_Analysis
```

then the main body of your code will be

```python
abscal_analysis = LAST_ABSCAL_Analysis(useHTM=False) #Create the analysis object
res_folder = '/Users/astrosimo/Analysis/WIS/tmp_folder' #Folder where the results will be stored
resfilename = os.path.join(res_folder,'TmpResults') #Name of the results file
abscal_analysis.calibrate_example_catalogs(cattype='single',resfilename=resfilename)    #Calibrate the example catalogs from top panels of Fig. 7 of the paper
```
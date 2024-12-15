_(work in progress)_

One of the most common applications is to generate a light curve after calibrating your photometry. The following example will guide you step-by-step from calibration to light curve generation of LAST catalogs with `transmission_fitter`.

First, import the modules.

```python
import os
from transmission_fitter.analysis_tools import LAST_ABSCAL_Analysis
```

and create the analysis object

```python
abscal_analysis = LAST_ABSCAL_Analysis(useHTM=False) #Create the analysis object
```
## Calibration

**(First calibration on data)** Declare the analysis object, create a list of your files and run the calibration.

```python
catfile_list = glob.glob('/path/to/your/catalogs/*.fits') #This is just an example, you should provide either a list of catalogs paths or a .txt file with listed paths.

res_folder = '/Users/astrosimo/Analysis/WIS/tmp_folder' #Folder where the results will be stored
resfilename = os.path.join(res_folder,'TmpResults') #Name of the results file
abscal_analysis.calibrate_list_of_catalogs(catfile_list_txt=catfile_list,resfilename=resfilename)    #Calibrate your catalogs
```

**(Data already calibrated)**: if you already calibrated the data and have the results file saved, you only need to load it in your analysis object

```python
abscal_analysis.get_params_from_calibrated_results(resfilename+'.csv')
```

## MatchedSources object

Once the calibration is done, we need to map the sources in the catalogs and generate the photometry in the AB system. To do so, we create an object that is similar to the MatchedSources object in [Astropack/MAATv2](https://github.com/EranOfek/AstroPack).

```python
matched_sources_df = abscal_analysis.create_matchedsource_df(resfile=resfile+'.csv')
```
By default, the method will select the catalog with the highest number of sources as reference to be matched with all the other catalogs.

Now define the coordinates of your source, e.g.

```python
src_name = 'Target' #custom name of the source
Ra_s = 0.0 # RA
Dec_s = 0.0 # Dec
coor_target = SkyCoord(ra=Ra_s * u.degree, dec=Dec_s * u.degree, frame='icrs') #Astropy skycoord object for handling coordinates
```

Now it's time to generate the light curve dataframe

```python
df_lc = abscal_analysis.get_lc_from_matched_sources(coor_target)
```

The dataframe contains several columns that include the time of the observation, astrometric solution, photmetry in the AB system (both aperture and PSF fitting), FWHM of the image, ellipticity and several more.


## In this repository
**Item Type**|**Name**|**Description**
:--|:--|:--
App | `paleoDataSearch.mlapp` | Matlab application for using the NCEI Paleo Data Search API
Live Script | `ncei_study_distributions.mlx` | Interactive Matlab script for viewing the distribution of datasets by latitude and longitude
Folder | `private` | Backend functions not meant for the user
Folder | `other` | Scripts written in other languages

---
## Using the app
To open the `PDS` app, run the following command from the MATLAB Command Window:

```matlab
paleoDataSearch
```

That's it! No inputs or outputs necessary.



### **General Search**

![pdsApp](https://github.com/user-attachments/assets/17dc23c1-08c8-4997-98c2-59f705e689c8)
1. Select a data type and click the blue `Search` button.
   - The relevant API URL will be displayed in the light blue text box.
   - All available study locations will be visualized on the Study Distribution map.
   - All available studies will be printed in the `Search Results` box
2. (Optional) Restrict the geographic limits of the search by adjusting the `Latitude` and `Longitude` ranges.
3. The gray `C` button clears the selected API query parameters.
4. Select individual studies from the `Search Results` box to display their details.
   - The study location map will update automatically, as will the `Originator`, `Citation Information`, and `NOAA Study Page` boxes.
5. (Optional) Click the blue `Go to study page` button to open the data repository for the selected study in a new window.
6. Clicking the `Data Download` button in the bottom right corner of the GUI will download all of the files for the selected study and save them to your current folder.

### **Advanced Search**

![pdsAppAdvancedSearch](https://github.com/user-attachments/assets/1c2bfb7e-0c03-45b1-bac6-98fa441032f3)
1. Click the `Advanced Search` tab.
2. Select one or more data types and investigators. Note, that the Advanced Search feature currently requires at least one investigator to be selected.
3. (Optional) Restrict the geographic limits, elevation range, and time scale of your search.
4. Click the blue `Search` button.
   - The relevant API URL will be displayed in the light blue box.
   - A list of all relevant studies will be printed in the `Search Results` box in the bottom left.
5. Select individual studies from the `Search Results` box to display their details.
   - The study location map will update automatically, as will the `Originator`, `Citation Information`, and `NOAA Study Page` boxes.
6. (Optional) Click the blue `Go to study page` button to be redirected to the data repository on the web.
7. Clicking the `Data Download` button in the bottom right corner of the GUI will download all of the files for the selected study and save them to your current folder.

## Limitations

The `Data Download` option will fail in the event of poor communication between the app and the NOAA servers. If this happens, you will likely see an error message explaining that the `websave` function timed out. This problem can be persistent, but waiting a few seconds and trying again will sometimes fix the problem. Alternatively, you can download the data from the WDS/Paleo archive by clicking the blue `Go to study page` button.

The `paleoDataSearch` GUI was designed for use in [MATLAB Online](https://www.mathworks.com/products/matlab-online.html). Using the GUI in the desktop version of MATLAB may result in errors if: (i) the current version is not at least R2024b; and (ii) if the user does not have access to the Mapping Toolbox.
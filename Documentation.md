## In this repository
**Item Type**|**Name**|**Description**
:--|:--|:--
App | [`paleoDataSearch.mlapp`](`paleoDataSearch`) | Matlab application for using the NCEI Paleo Data Search API
Live Script | `ncei_study_distributions.mlx` | Interactive Matlab script for viewing the distribution of datasets by latitude and longitude
Folder | `private` | Backend functions not meant for the user
Folder | `other` | Scripts written in other languages

### `paleoDataSearch`

Opens GUI that allows the user to work with the Paleo Data Search API.

**Syntax**

```matlab
>> paleoDataSearch
```

![image](https://github.com/user-attachments/assets/fc044e75-cc18-4275-ba2b-09e683db7026)

**How to use**

1. Select a data type(s) and click the blue `Search` button.
   - The relevant API URL will be displayed in the light blue text box.
   - All available study locations will be visualized on the Study Distribution map.
   - All available studies will be printed in the `Search Results` box
2. (Optional) Restrict the geographic limits of the search by adjusting the `Latitude` and `Longitude` ranges.
3. The gray `C` button clears the selected API query parameters.
4. Select individual studies from the `Search Results` box to display their details.
   - The study location map will update automatically, as will the `Originator`, `Citation Information`, and `NOAA Study Page` boxes.
5. Click the blue `Go to study page` button to open the data repository for the selected study in a new window.
6. In Versions 1.01 and later, there is a `Data Download` button in the bottom right corner of the GUI. Clicking this button will download all of the files for the selected study and save them to your current folder.

**Disclaimer**

The `paleoDataSearch` GUI was designed for use in [MATLAB Online](https://www.mathworks.com/products/matlab-online.html). Using the GUI in the desktop version of MATLAB may result in errors if: (i) the current version is not at least R2024b; and (ii) if the user does not have access to the Mapping Toolbox.
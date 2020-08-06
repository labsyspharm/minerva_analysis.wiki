* To import a new dataset, start by pressing on the Upload tab in the navbar.
* The tool accepts OME-TIFF or a CSV for each channel, and a TIFF of the segmentation mask.
![](https://user-images.githubusercontent.com/3915140/89575944-83baa880-d7fc-11ea-8bdd-ac821a3c825c.png)
* Once the files are uploaded and converted, the channel matching tool will open. This tool matches the channels in the uploaded image to the columns in the CSV.
![](https://user-images.githubusercontent.com/3915140/89577570-e14ff480-d7fe-11ea-87a3-94ffa7dca692.png)
* To remove a common substring from the display name of all of the columns use the text field and button.
* If there is no segmentation or id column, remove those columns from the left side.
* Select which columns should be normalized, and press "Save" to save the config and add the dataset.
* The new dataset should now be accessible under the "Data Sources" dropdown in the navbar.
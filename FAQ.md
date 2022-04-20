**Why doesn’t my segmentation mask correctly outline the cells on my image?**

Please check that you’re using the most updated version of MCMICRO for generating your segmentation mask. Our tool will always support the output files from MCMICRO.

If you’re using the most updated version, the levels for the segmentation mask and the image may not be in sync. Please check that any post-processing or cropping was applied to both the segmentation mask and the image.

**Why am I getting an out of memory error on O2? **

**Or why is the tool getting stuck while loading the image channels?**

For both issues, please check that your image is pyramided.

###Gating tool on O2
**(Gating tool on O2) Why am I getting import errors for various packages?**

Please check that you’re cloning the gating branch of Minerva Analysis. Other branches have requirement files with different packages and versions of packages so the conda environment created during setup will not work with the gating tool.
Python application for fitting cloud mask models.

## Input / Output

Configuration files are to be stored in the `config` directory.
Example configuration is provided in `config/config_example.json`.

Input data for model fitting is read from the `input` directory (which is configurable).
The input data is expected as labelled tiles in NetCDF format with dimensions `x`, `y`.
At least the `Label` variable is expected, in addition to the variables corresponding to the input bands (which are configurable).
Some examples of input bands: AOT, B01, B02, B03, B04, B05, B06, B08, B8A, B09, B11, B12, WVP.

Labels are expected to adhere to the following convention:
* 0 - UNDEFINED
* 1 - CLEAR
* 2 - CLOUD_SHADOW
* 3 - SEMI_TRANSPARENT_CLOUD
* 4 - CLOUD

Model weights and prediction results are stored in the `output` directory.
Model weights are stored in the HDF5 format, with filenames similar to `a1_029-0.96.hdf5` (architecture `a1`, epoch 29, validation accuracy 96%).
Prediction results are stored in both NetCDF and PNG formats. Probabilities are stored in the NetCDF file while the PNG image provides an illustrative overview of the classes with the highest probability.

File and pixel indices for dataset splits (train, val, test set) are stored in `output/splits.json`. The file lists the total number of labelled pixels, file paths to input files used, followed by pixel indices for each dataset. Each pixel index consists of a numerical file index as well as `x` and `y` coordinates within the file.

Example results from fitting on `T35VLF_20200529T094041_tile_1280_2304.nc` and predicting on `T35VLF_20200529T094041_tile_1280_2560.nc`.
The model was configured for architecture A1, 9 x 9 pixel neighborhood and the following features: AOT, B01, B02, B03, B04, B05, B06, B08, B8A, B09, B11, B12, WVP.
Model categorical accuracy was 95%.

[[media/T35VLF_20200529T094041_tile_1280_2560_vs_prediction.png]]

## Data preparation

[[media/workflow.svg]]

To prepare input data for fitting models, the following workflow is currently used:
1. A Sentinel-2 L2A zip file is downloaded and decompressed.
2. [cvat-vsm](https://github.com/kappazeta/cvat-vsm) is used to split the image into subtiles with all bands extrapolated to the same resolution and results stored in NetCDF files.
3. [cvat-tup](https://github.com/kappazeta/cvat-tup) is used to upload subtiles into CVAT for manual labelling.
4. Manually labelled subtiles are reviewed and corrected in CVAT.
5. Finalized subtiles are downloaded in the **CVAT for images 1.1** file format and decompressed.
6. The annotations XML files are copied into their respective subtile directories.
7. Using [cvat-vsm](https://github.com/kappazeta/cvat-vsm), the annotations XML files are rasterized and inserted into the subtile NetCDF files.
8. The rasterized segmentation masks are inspected and reviewed manually.
9. Finalized subtile NetCDF files are copied into the `input` directory.

To prepare input data for prediction, steps 3 - 8 can be omitted.

## Model architectures

Image segmentation is commonly performed on a whole image.
In our case, individual pixels and their neighborhood are used for fitting.
This makes it possible to use partially labelled tiles, leaving the classification of inconclusive pixels to the model.

### A1: Pixel-based U-Net

[[media/arch_a1.svg]]

A pixel-based architecture based on U-Net, for single pixel samples with symmetrical neighborhood.
Should be better for larger neighborhoods.

### A2: Simple pixel-based architecture

A simple pixel-based architecture for single pixel samples with symmetrical neighborhood.
While it should be better for smaller neighborhoods, its performance is inferior to that of A1.

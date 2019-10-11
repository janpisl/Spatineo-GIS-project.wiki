# Background information
In order to estimate 'if there is data or not' based on the _ImageTestAnalysis_ given in .json-file in each LayerKey, it is necessary to define the threshold determination which shall clearly state if there is data or not. 

Now, currently as an intermediate output, we have a 'heat-map' which relays information on the LayerKey's (bbox) information of there is data or not. Basically, the current algorithm returns: 

_A raster with integer values, where high values (white spaces) states the _ImageTestAnalysis_ says there is data and low values states that the _ImageTestAnalysis_ said there were low values. The algorithm either increments the value 1 to all pixels within the bbox where there is data or subtracts the value of 1 from each pixels within the bbox where it states there is no data. The initial raster has pixel values of 0. The output looks as follows:_

![13](https://user-images.githubusercontent.com/37792358/66649423-d2c49b00-ec36-11e9-9b0f-011d7693bad1.png)

Now, in order to turn the heat-map into a binary raster a threshold value for what the pixels values must be in order to **definitely** include data must be defined. 

# Threshold definition 
Now, the raster computes for each LayerKey which is connected to a specific layer. However, this also means that there will be an arbitrary amount of raster's for each data-file (requests) we receive (with an arbitrary amount of responses) and there will be no definite threshold for ALL rasters that states _that here is definitely data_. In order words, we will have to create a dynamic threshold estimation which for each LayerKey with the pixel value information will determine the threshold by statistics. 

Now, we will not be able to assume a common distribution of the pixel values for all LayerKey's, as the distribution will be completely arbitrary and depending on the results of the each response to the request made. 



> Turn raster values into histogram in Python: https://www.earthdatascience.org/courses/earth-analytics-python/lidar-raster-data/plot-raster-histograms/


 
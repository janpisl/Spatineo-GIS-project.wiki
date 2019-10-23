# Background information
In order to estimate 'if there is data or not' based on the _ImageTestAnalysis_ given in .json-file in each LayerKey, it is necessary to define the threshold determination which shall clearly state if there is data or not. 

Now, currently as an intermediate output, we have a 'heat-map' which relays information on the LayerKey's (bbox) information of there is data or not. Basically, the current algorithm returns: 

_A raster with integer values, where high values (white spaces) states the _ImageTestAnalysis_ says there is data and low values states that the _ImageTestAnalysis_ said there were low values. The algorithm either increments the value 1 to all pixels within the bbox where there is data or subtracts the value of 1 from each pixels within the bbox where it states there is no data. The initial raster has pixel values of 0. The output looks as follows:_

![13](https://user-images.githubusercontent.com/37792358/66649423-d2c49b00-ec36-11e9-9b0f-011d7693bad1.png)

Now, in order to turn the heat-map into a binary raster a threshold value for what the pixels values must be in order to **definitely** include data must be defined. 

# Threshold definition for abundance of 'no data' bbox 
Now, the raster computes for each LayerKey which is connected to a specific layer. However, this also means that there will be an arbitrary amount of raster's for each data-file (requests) we receive (with an arbitrary amount of responses) and there will be no definite threshold for ALL rasters that states _that here is definitely data_. In other words, we will have to create a dynamic threshold estimation which for each LayerKey with the pixel value information will determine the threshold by statistics. 

Now, we will not necessarily be able to assume a common distribution of the pixel values for all LayerKey's, as the distribution will be arbitrary and depending on the results of the each response to the request made. 
We make a quick analysis of the pixels values of one the LayerKey's to see the distribution and statistical values in RStudio: 
![raster_image](https://user-images.githubusercontent.com/37792358/66654529-145b4300-ec43-11e9-80e2-4a410635c18e.png)
![hist_raster](https://user-images.githubusercontent.com/37792358/66654521-10c7bc00-ec43-11e9-82c0-fa6858f443b4.png)
```
# Creating histograms for output-raster (GIS Project)

setwd("C:\Users\renee\Documents\GitHub")

# load libraries
library(raster)
library(rgdal)

data_pixel <- raster(x = "result_out.tif")

plot(data_pixel, 
     main = "Raster image of ImageTestAnalysis", 
     xlab = "longitude", ylab = "latitude")

hist(data_pixel,
     breaks = 100,
     xlab = "pixel value",
     main = "Pixel values of the ImageTestAnalysis",
     col = "springgreen")

a <- freq(data_pixel, merge=TRUE)
a$nt <- rowSums(a[, -1], na.rm = T)
with(a, a[order(nt, decreasing = T), ])
myDF <- data.frame(a)
idx_mode <- which.max(myDF$count)

mean_data <- cellStats(data_pixel, stat='mean', na.rm=TRUE)
sd_data <- cellStats(data_pixel, stat='sd', na.rm=TRUE, asSample=TRUE)
min_data <- cellStats(data_pixel, stat='min', na.rm=TRUE)
max_data <- cellStats(data_pixel, stat='max', na.rm=TRUE)
mode_data <- myDF$value[idx_mode]
```
Statistical results in: 
![result_statistics](https://user-images.githubusercontent.com/37792358/66656574-f1cb2900-ec46-11e9-9030-be86061ad016.PNG)
Now, this shows that the minimum value is -6, the max value is 127, the most frequent value (mode) is 0, and the mean value of the data set is below 0 (-1.26), which generally just tells us that there are a lot more values with negative pixel values (thus no data) than with positive. Therefore, the abundance of these pixels skews the statistics. We could choose to just let the _mode_ value of the data be the threshold (it might be a different situation for other requests, if there are a lot more requests with data than without). 

We can also make somewhat use of Jussi suggestion, where we create a virtual/imaginary bbox only on the areas where there is definitely data. One way by doing that, is by removing all values (making them NaN values) that are below _roof(mode + 2std)_. In this way we try to eliminate the present abundant non-data values in a sophisticated manner. Thereafter, calculate statistics with all values that are non-NaN and from this, extract the mean value of the current raster as a threshold for where there is 'definitely' data. We use the mean value of the 'restricted/changed/reduced' data set to set a high enough threshold of which we assume must definitely include data (as several bbox will have said there is data in these pixels).  

### In summation for this scenario: 
  1. **Calculate mode and std value over the entire raster**
  2. **Make all values below** _roof(mode + 2std)_ **as NaN-values**
  3. **Calculate mean of the current raster (raster including NaN and pixel values above the previously calculated mode).**
  4. **Use the mean value calculated in (3.) as the threshold for where there is actually data.**

# Threshold determination for abundant 'definitely data' bbox 
Now, the above only holds for a scenario where there is a lot more 'no data' bbox than 'definitely data' bbox. In this section, we explain it for the scenario where there are a lot more 'definitely data' bbox than 'no data' (if there even is a 'no data'). 

Running the same code as above, we get the following raster and histograms: 
![hist_raster2](https://user-images.githubusercontent.com/37792358/66713296-818ce680-edb1-11e9-9136-0ac3da823ba5.PNG)
![raster_image2](https://user-images.githubusercontent.com/37792358/66713298-8356aa00-edb1-11e9-9a3d-06c84d2433bd.png)
![result_statistics2](https://user-images.githubusercontent.com/37792358/66713300-85206d80-edb1-11e9-817d-3780bbcf3d33.PNG)

It is clear from here, that it is NOT necessary to filter out abundant pixels that skews the data, since most - if not all - responses shows that there is definitely data. Therefore, in this scenario it would make sense to use only the 'mean' value as an indicator of here is definitely data (e.g. in this case, all pixel values above 192.095 would be definitely data). 

Now, to be able to discriminate between a scenario of abundant 'no data' bbox and 'definitely data' bbox, we must introduce a constraint to the code: 

_If the number of pixels with a value above the mean value is more than half of the entire amount of pixels, it is a case of many 'definitely data' bbox and therefore, we will use only the mean value as the threshold without no filtering of skewing data._

The constraint, for the used code, will then look something like: 
```
if sum(myDF$count[myDF$value > floor(mean_data)]) < int(sum(myDF$count)/2):
   remove skewing data by roof(mode + 2*std)
else: 
   use mean value as threshold without filtering
```

# In summation 
1. **Calculate mode, mean and std value over the entire raster**
2. **Introduce constraint to determine if it is a 'no data' or 'definitely data' scenario**
   * 2a. **If 'no data' scenario: Make all values below** _roof(mode + 2std)_ **as NaN-values**
     * 2a.i **Calculate mean of the current raster (raster including NaN and pixel values above 
 the previously calculated mode).**
     * 2a.ii **Use the mean value calculated in (2a.i) as the threshold for where there is actually data.**
   * 2b. **If 'definitely data' scenario: use** _mean_ **value as the threshold without filtering.**

> Turn raster values into histogram in Python: https://www.earthdatascience.org/courses/earth-analytics-python/lidar-raster-data/plot-raster-histograms/
> Turn raster values into histogram in R: https://www.earthdatascience.org/courses/earth-analytics/lidar-raster-data-r/plot-raster-histograms-r/


 
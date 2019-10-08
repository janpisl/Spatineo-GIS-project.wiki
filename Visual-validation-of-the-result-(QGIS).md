The visual validation of algorithm can be done by comparing result (raster/vector) against the original service (WMS/WFS) using a geographic information system, e.g. QGIS (version 3.4.1 in this case).

# **Input:**

* url adress of the service: http://paikkatieto.ymparisto.fi/arcgis/services/INSPIRE/SYKE_Hydrografia/MapServer/WmsServer
![01](https://user-images.githubusercontent.com/48448469/66369188-13f14c80-e9a4-11e9-8895-ec730b66a089.PNG)
* CRS (coordinate reference system, stored in metadata): 3067
* georeferenced output

# 1. Connecting original service (WMS)
## **Add service layer**

![02](https://user-images.githubusercontent.com/48448469/66370109-a6dfb600-e9a7-11e9-8cd4-94318f26c902.PNG)
Note: for connecting other service than WMS different option must be selected (e.g. Add WFS Layer as shown in the image)

## **Create new connection**

![03](https://user-images.githubusercontent.com/48448469/66369262-5a46ab80-e9a4-11e9-91c4-903e5e98c60d.PNG)

## **Insert URL and Name**

![04](https://user-images.githubusercontent.com/48448469/66369278-69c5f480-e9a4-11e9-87ef-2e6f839e9182.PNG)

## **The layer and CRS**
Select the **layer** (one service may content several layers, all layers may be selected by clicking the heading one) and check the **coordinate system** (for changing the CRS follow next step)

![05](https://user-images.githubusercontent.com/48448469/66369308-882bf000-e9a4-11e9-81c2-d02c413aa79b.PNG)

Filter/search for the correct CRS using EPSG code and select

![06](https://user-images.githubusercontent.com/48448469/66369309-882bf000-e9a4-11e9-832d-27e5f3a43c06.PNG)

Before adding the new layer, the Data Source Manager window should look like this

![07](https://user-images.githubusercontent.com/48448469/66369310-88c48680-e9a4-11e9-94a2-69f3372a355c.PNG)

## **Added service**

![08](https://user-images.githubusercontent.com/48448469/66369312-88c48680-e9a4-11e9-8bb1-96abb442c025.PNG)

# 2. Connecting algorithm result (raster)
Note: connecting vector layers works in similar way.

## **Add raster layer**

![09](https://user-images.githubusercontent.com/48448469/66369313-88c48680-e9a4-11e9-864f-59a8e57eab78.PNG)

## **Browse for the raster file and Add**

![10](https://user-images.githubusercontent.com/48448469/66408422-9bb47680-e9f7-11e9-92bb-49a8af5fca5d.PNG)

## **Layer properties**
* appearance of layer may be adjusted (e.g. setting the transparency), right-click the layer and select Properties, choose the Transparency tab

![11](https://user-images.githubusercontent.com/48448469/66408423-9bb47680-e9f7-11e9-99ee-47e147191955.PNG)

![12](https://user-images.githubusercontent.com/48448469/66408425-9bb47680-e9f7-11e9-8b99-a0c315cdc6b4.PNG)

## See the result

![13](https://user-images.githubusercontent.com/48448469/66408426-9c4d0d00-e9f7-11e9-8989-238425acec7b.PNG)

### Optional:
* for better geographic context OpenStreetMap can be connected using Browser Panel (switch on the Browser Panel by right-click in the Toolbar area and selecting)

![14](https://user-images.githubusercontent.com/48448469/66408420-9bb47680-e9f7-11e9-89eb-1c8fb9056a99.PNG)
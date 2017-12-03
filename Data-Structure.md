## Data Structure

### **Background Layers**

  * Background Map (Raster File)

  * Road Network (lines .shp File)
    1. id (_Type: int_)
    1. name (_Type: string _)
    1. class (_Type: string _)

  * Buildings (polygons .shp File)
    1. id (_Type: int _)
    1. class (_Type: string _)

  * Police Stations (points .shp File)
    1. id (_Type: int _)
    1. Available Policemen (_Type: int _)



### **Dynamic Layers**

  * Incident (points .shp File)
    1. Case Number (_Type: int _)
    1. Case Name (_Type: string _)
    1. Urgency Rank (_Type: int _)
    1. Criminal id (_Type: int _)
    1. Criminal info (_Type: string _)
    1. Case Info (_Type: string _)


  * Policemen on Patrol (points .shp File)
    1. Id (_Type: int _)
    1. Name (_Type: string _)
    1. Availability (_Type: bool _)
    1. Way of Transportation (_Type: string _)__




















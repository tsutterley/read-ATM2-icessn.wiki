Describes the programs and procedures to calculate elevation change rates from Level-2 Operation IceBridge Airborne Topographic Mapper (ATM) icessn data.  
http://nsidc.org/data/docs/daac/icebridge/blatm2/index.html  
http://nsidc.org/data/docs/daac/icebridge/ilatm2/  

Acquire IceBridge ATM icessn data:  
https://github.com/tsutterley/nsidc-earthdata

IceBridge Flight Summaries:  
https://nsidc.org/data/icebridge/campaign_data_summary.html  

### Pre-IceBridge ATM icessn  
Level-2 elevation datasets are tab-delimited ascii files.  Time variables need to be converted to UTC.  

### IceBridge ATM icessn   
Level-2 elevation datasets can be tab-delimited or comma-separated-values depending on the version of the data.  Time variables are in UTC.  

### Data variables:  
- **time**: Time at which the aircraft passed the mid-point of the platelet  
- **latitude**: Latitude of the center of the platelet (degrees)  
- **longitude**: Longitude of the center of the platelet (degrees)  
- **elevation**: Height of center of the platelet above WGS84 ellipsoid (meters)  
- **SNslope**: South to North slope of the platelet (dimensionless)  
- **WEslope**: West to East slope of the platelet (dimensionless)  
- **RMS**: RMS fit of the ATM data to the plane. (meters)  
- **npt_used**: Number of points used in estimating the plane parameters  
- **npt_edit**: Number of points removed in estimating the plane parameters  
- **distance**: Distance of the center of the block from the centerline of the aircraft trajectory (meters)  
(starboard = positive, port = negative)  
- **track**: Track identifier (numbered 1&hellip;n, starboard to port, and 0 = nadir)  
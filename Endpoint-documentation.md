## /api/pciprices/_latitude_/_longitude_/_?radius_
 **Endpoint to receive postcodes and their averages around a point**
 #### latitude
    Latitude of point 
 #### longitude
    Longitude of point
 #### radius
    OPTIONAL
    Radius in km around a point, can be decimal
 _Examples_

    example.url/api/pcprices/50.8370841/-0.1253785/0.5
    example.url/api/pcprices/50.83708/-0.12537

## /api/average/_postcode_
 **Endpoint to receive the average price of a postcode**
 #### postcode
    Postcode in question
 _Examples_

    example.url/average/BN2 4RA
    example.url/average/bn2%203qe _(%20 = space)_

## /api/addresses/_postcode_
 **Endpoint to receive the transaction data of a postcode**
 ### postcode
    Postcode in question
 _Examples_

    example.url/addresses/BN2 4RA
    example.url/addresses/bn2%203qe _(%20 = space)_

## /api/postcodes/_latitude_/_longitude_
 **Endpoint to receive the postcodes (and nothing else) at a geocoordinate**
 #### latitude
    Latitude of point 
 #### longitude
    Longitude of point
 #### radius
    OPTIONAL
    Radius in km around a point, can be decimal
 _Examples_

    example.url/postcodes/50.8370841/-0.1253785/0.5
    example.url/postcodes/50.83708/-0.12537

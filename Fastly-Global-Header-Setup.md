## Fastly Headers and Mappings
**_Format_**: Header sent to app - Fastly Source

### Request Headers
    http.X-Fastly-Country-Code - geoip.country_code
    http.X-Fastly-City - geoip.city
    http.X-Fastly-Latitude - geoip.latitude
    http.X-Fastly-Longitude - geoip.longitude
    http.X-Fastly-Region - geoip.region
    http.X-Fastly-Country-Name - geoip.country_name

### Response Headers
    http.X-Fastly-Country-Code-Client - geoip.country_code
    

## Quick setup for local testing
1. Install ModHeader (or any other extension for modifying browser headers) https://chrome.google.com/webstore/detail/modheader/idgpnmonknjnojddfkpgkljpfnnfcklj?hl=en

2. Assuming you're running ModHeader, you can import the following profile (It's NY based values but at least you have them)

```
{"title":"DS NY","hideComment":true,"headers":[{"enabled":true,"name":"X-Fastly-City:","value":"New York","comment":""},{"enabled":true,"name":"X-Fastly-Country-Code","value":"US","comment":""},{"enabled":true,"name":"X-Fastly-Country-Name","value":"United States","comment":""},{"enabled":true,"name":"X-Fastly-Latitude","value":"40.739.","comment":""},{"enabled":true,"name":"X-Fastly-Longitude","value":"-73.983","comment":""},{"enabled":true,"name":"X-Fastly-Region","value":"NY","comment":""}],"respHeaders":[{"enabled":true,"name":"","value":"","comment":""}],"filters":[]}
```

If you're not running ModHeader you can manually import the following values 
```
X-Fastly-City: New York.
X-Fastly-Country-Code: US.
X-Fastly-Country-Name: United States.
X-Fastly-Latitude: 40.739.
X-Fastly-Longitude: -73.983.
X-Fastly-Region: NY.
```

I highly recommend for those using ModHeader to also take advantage of the profile feature for quickly switching between countries. 

### Other Country Fastly Headers
#### Brasília, Brazil (the capital)
```
X-Fastly-City: Brasília.
X-Fastly-Country-Code: BR.
X-Fastly-Country-Name: Brazil.
X-Fastly-Latitude: 15.794.
X-Fastly-Longitude: 47.883.
X-Fastly-Region: ??.
```
#### Mexico City, Mexico (the capital)
```
X-Fastly-City: Mexico City.
X-Fastly-Country-Code: MX.
X-Fastly-Country-Name: Mexico.
X-Fastly-Latitude: 19.433.
X-Fastly-Longitude: 99.133.
X-Fastly-Region: ??.
```
#### Tokyo, Japan (the capital)
```
X-Fastly-City: Tokyo.
X-Fastly-Country-Code: JP.
X-Fastly-Country-Name: Japan.
X-Fastly-Latitude: 35.683.
X-Fastly-Longitude: 139.683.
X-Fastly-Region: ??.
```

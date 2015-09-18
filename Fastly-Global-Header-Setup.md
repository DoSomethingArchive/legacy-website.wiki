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
    

For a guide on setting this up with ModHeaders or importing an existing profile checkout this page:
https://github.com/DoSomething/phoenix/wiki/Testing-global-functionality-on-your-local-environment
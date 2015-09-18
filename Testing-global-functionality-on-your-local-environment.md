1. Install ModHeader (or any other extension for modifying browser headers) https://chrome.google.com/webstore/detail/modheader/idgpnmonknjnojddfkpgkljpfnnfcklj?hl=en

2. Assuming you're running ModHeader, you can import the following profile (It's NY based values but at least you have them)

`{"title":"DS NY","hideComment":true,"headers":[{"enabled":true,"name":"X-Fastly-City:","value":"New York","comment":""},{"enabled":true,"name":"X-Fastly-Country-Code","value":"US","comment":""},{"enabled":true,"name":"X-Fastly-Country-Name","value":"United States","comment":""},{"enabled":true,"name":"X-Fastly-Latitude","value":"40.739.","comment":""},{"enabled":true,"name":"X-Fastly-Longitude","value":"-73.983","comment":""},{"enabled":true,"name":"X-Fastly-Region","value":"NY","comment":""}],"respHeaders":[{"enabled":true,"name":"","value":"","comment":""}],"filters":[]}`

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

For documentation on the headers themselves see:
https://github.com/DoSomething/phoenix/wiki/Fastly-Global-Header-Setup
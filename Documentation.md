The API is quite simple:

```
GET http://ziplocate.us/api/v1/<zip>
```

The response is a JSON object with the latitude, longitude and requested zip code.

```
{
  "lat": 40.0218407798957, 
  "lng": -105.285698075852, 
  "zip": "80302"
}
```

Invalid zip codes, or zip codes not stored in the database return status code 404.

__HTTPS__

HTTPS is supported for all API calls.

```
GET https://ziplocate.us/api/v1/<zip>
```

```
{
  "lat": 40.0218407798957, 
  "lng": -105.285698075852, 
  "zip": "80302"
}
```

__JSONP__

The API supports JSONP.

```
$.getJSON('http://ziplocate.us/api/v1/80302?callback=?', function(data) {
    console.log(data.lat);
    console.log(data.lng);
});
```
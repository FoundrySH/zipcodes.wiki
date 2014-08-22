### API Docs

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
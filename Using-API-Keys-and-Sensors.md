You can use an API key to read and write sensor data to captracks. 

We're building some open source samples you can use and it's easy to purchase off the shelf sensors and use platforms like Arduino and Raspberry Pi to log data. 

After [requesting an API KEY](https://captracks.net/profile), posting to captracks is as simple as:

```
curl -X POST "https://captracks.net/api/sensor" \
     -H "Content-Type: application/json" \
     -H "X-API-KEY: your_api_key_here" \
     -d '{"id": 1234, "type": "temp", "value": 42.0}'
```



One source of sensors we :heart: is [adafruit](https://www.adafruit.com/category/35)!
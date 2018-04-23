An example is provided in backend/data/example_create_test_prod_data.py

Inputting production data is done by doing a POST request to /api/prod-data/. An example written in python is shown below.

```
url = 'http://localhost:8000/api/prod-data/'

r = requests.post(url, json=data, auth=(username, password))
print("Status: {}\n{}".format(r.status_code, r.text))

```

The data variable is on the format:
```
[
    {
        "time": "YYYY-MM-DDTHH:MM:SS+HH:MM",
        "startlat": ddd.ddddddddddddd,
        "startlong": ddd.ddddddddddddd,
        "endlat": ddd.ddddddddddddd,
        "endlong": ddd.ddddddddddddd,

        # The fields below are optional
        "dry_spreader_active": <True/False>,
        "plow_active": <True/False>,
        "wet_spreader_active": <True/False>,
        "brush_active": <True/False>
        "material_type_code": <Integer>
    },
    ...
]
```

The production data will be mapped to the road network. At this moment the map matching is very simple; it will map to the nearest road segment in the road network if it is within the search radius. production data points that don't map will be ignored and if none if the data points map a 400 Bad Request response will be returned.
# Overview
API root is located at /api/

Will return the API Root with links to the other endpoints of the api.
# How to use
As of right now everything is in development



## Planned features

### Endpoints
#### Sprint 1
- post road network
- post production data

#### Later
- Retrieve road status for a given geographic area. How long since last time the road stretch was maintained and how much snow since last maintenance etc. (To be used for showing status on map.)
- Retrieve a stretch of road.

# How to
## Put api root at /api/
In `backend/urls.py` include your api app's urls.py file.
```
urlpatterns = [
    url(r'^', include('api.urls')),
    ...
]
```
This should be near the top of urlpatterns, because it is prioritized by order.

In your `api/urls.py` file, the urlpatterns router include should be set to `api/`
```
urlpatterns = [
    url(r'api/', include(router.urls))
]
```
## 


TODO: explain views, serializers (models)
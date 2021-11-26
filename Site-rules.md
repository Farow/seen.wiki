# Site rules

Below are site rules which are not included by default.  
To use the quick import feature, copy the quick import data and paste it into the address bar.

## 1x.com

```json
{
    "1x": {
        "links": ".photos-feed-image",
        "hostname": "1x.com",
        "idKey": "src",
        "parent": ".photos-feed-item",
        "style": "img.photos-feed-image { pointer-events: unset; }"
    }
}
```

Quick import:

```
ext+seen://%7B%221x%22:%7B%22links%22:%22.photos-feed-image%22,%22hostname%22:%221x.com%22,%22idKey%22:%22src%22,%22parent%22:%22.photos-feed-item%22,%22style%22:%22img.photos-feed-image%20%7B%20pointer-events:%20unset;%20%7D%22%7D%7D
```
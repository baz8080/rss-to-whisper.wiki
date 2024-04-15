Tasks

- [x] ISO8601 the episode creation times
- [x] Get podcasts with media type set to `audio/mp3`
- [x] Have a local run option just to generate index, skip whisper/download/transcribe
- [ ] Differential builds 
- [ ] Index chunk size
- [x] Get running with compose on the NAS
- [ ] Figure out boost options for search keys
- [ ] readahead size issue when running on mdraid?
- [ ] need [mapping](https://docs.elastic.co/search-ui/tutorials/elasticsearch#examples) for searchahead? 
- [ ] ufuzzy on the frontend for fuzzy matching & highlighting

Try preload? 
```
PUT /podcasts
{
  "settings": {
    "index.store.preload": [
      "nvd",
      "dvd"
    ]
  }
}
```

## UI
* https://github.com/elastic/app-search-reference-ui-react - this one is using old node. Examples in the other repo are more up to date * https://github.com/elastic/search-ui. Good next step to update 
* https://docs.elastic.co/search-ui/api/react/components/result#view-customization. Need to know the difference between filterable, facetable, and searchable. 
* https://docs.elastic.co/search-ui/tutorials/elasticsearch

## Elastic setup
* [Docker setup](https://github.com/elastic/elasticsearch?tab=readme-ov-file#run-elasticsearch-locally).
* Without compose, IPs are assigned in container startup order, so always start elastic, then Kibana. 
* ES default on port 9200 with self signed https.
* Kibana on port 5601 http.

### Password reset
```
bin/elasticsearch-reset-password -u elastic
```

### Root shells
```
docker exec -u 0 -it kibana bash
docker exec -u 0 -it elasticsearch bash
```

### Cors setup
in `/usr/share/elasticsearch/config/elasticsearch.yml`

```
http.cors.enabled : true
http.cors.allow-origin: "*"
http.cors.allow-methods: OPTIONS, HEAD, GET, POST, PUT, DELETE
http.cors.allow-headers: X-Requested-With,X-Auth-Token,Content-Type,Content-Length,Authorization,x-elastic-client-meta
http.cors.allow-credentials: true
```

### Cluster, index tweaking
```
PUT _cluster/settings
{
  "persistent": 
  {
    "search.max_async_search_response_size": "100mb"
  }
}
```

### RO Index key config

```
{
  "superuser": {
    "cluster": [
      "all"
    ],
    "indices": [
      {
        "names": [
          "podcasts"
        ],
        "privileges": [
          "read"
        ],
        "allow_restricted_indices": false
      }
    ],
    "applications": [],
    "run_as": [],
    "metadata": {},
    "transient_metadata": {
      "enabled": true
    }
  }
}
```

### NVM

```
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash

# Run this to install Node 16.13.0
nvm install 16.13.0

# Run this to use the installed Node version 
nvm use 16.13.0
```


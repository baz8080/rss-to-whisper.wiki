## Setup

```
docker run -d --name whisper --gpus all -v /home/barry/rss_to_whisper:/rss_to_whisper nvidia/cuda:12.4.1-devel-ubuntu22.04 bash
```

```
docker exec -it whisper bash
```

## Links

* https://support.system76.com/articles/cuda/
* https://hub.docker.com/r/nvidia/cuda/
* https://podman-desktop.io/

## Snags

* Docker desktop kills nvidia profile
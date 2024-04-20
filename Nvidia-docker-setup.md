## Setup

```
docker build -t whisper-image .
docker run -d --name whisper --gpus all -v /home/barry/rss_to_whisper:/root/rss_to_whisper_data whisper-image
```

```
docker exec -it whisper bash
```

```
docker ps
docker stop whisper
docker rm whisper
```

## Links

* https://support.system76.com/articles/cuda/
* https://hub.docker.com/r/nvidia/cuda/
* https://podman-desktop.io/

## Snags

* Docker desktop kills nvidia profile
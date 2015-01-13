p2 can run healthchecks to monitor the status of each pod. To opt into this behavior, some launchable in your pod needs to expose a `/_status` HTTP endpoint. p2 will issue a GET request to this endpoint every 5 seconds (might be configurable in the future). If it gets a 200 response, the pod is considered healthy. Any other response is unhealthy.

p2 needs to know the port that hosts the `/_status` endpoint. This comes from your pod manifest:

```yaml
id: carsales.com
status_port: 8001
launchables:
  web:
    launchable_type: hoist
    launchable_id: web
    location: foo.tar.gz
```

This tells p2 that the `/_status` endpoint is on port 8001.

A single pod may have several launchables, but p2 does not care which launchable provides the `/_status` endpoint. The healthcheck applies to the entire pod. The launchable that hosts the endpoint can check the status of the other launchables, if your application requires it.
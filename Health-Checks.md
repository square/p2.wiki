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

## Testing Health Checks

If you want to test the health checking behavior of p2, you can use this simple Go application. All it does is respond to the `/_status` endpoint.

```go
// isup.go
package main

import (
	"fmt"
	"net/http"
	"os"
)

func main() {
	http.HandleFunc("/_status", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "%v\n%v\n", os.Args, os.Environ())
	})
	http.ListenAndServe(":8040", nil)
}
```

Compile this go application (`go build isup.go`) and convert it into a pod (`p2-bin2pod isup`). This will also generate a pod manifest `isup.yaml`. Set the manifest's `status_port`to 8040, then `p2-schedule isup.yaml` to launch it on your local p2-preparer.

Once you've scheduled the manifest, you can ask consul about the status of its health check like so:

```bash
$ curl 0.0.0.0:8500/v1/health/service/isup?pretty=true
# ...
            {
                "Node": "your.hostname.here",
                "CheckID": "service:isup",
                "Name": "Service 'isup' check",
                "Status": "passing",
                "Notes": "",
                "Output": "[/data/pods/isup/isup/installs/isup_vhqyntxjsipkhuhzikvxuupwukxiuxryzvlqhizq/bin/launch]\n[PATH=/usr/local/sbin:/usr/local/bin:/usr/bin:/usr/sbin:/sbin:/bin TERM=linux RUNLEVEL=3 PREVLEVEL=N UPSTART_EVENTS=runlevel UPSTART_JOB=runit UPSTART_INSTANCE= CONFIG_PATH=/data/pods/isup/config/isup_54a380202bb57237b615c893f2ea363c3396da81.yaml]\n",
                "ServiceID": "isup",
                "ServiceName": "isup"
            },
# ...
```
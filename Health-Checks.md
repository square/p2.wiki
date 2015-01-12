p2 can use [Consul health checks](https://consul.io/docs/agent/checks.html) to automatically monitor your pods. The semantics of health checks are described in Consul's documentation. The Consul JSON object for a check definition maps directly to the p2 YAML structure for it:

```yaml
id: foo
launchables: # ...
config: # ...
check:
  script: /bin/check # the path to a script inside your hoist artifact
  interval: 10s # the time between each invocation of the script
```

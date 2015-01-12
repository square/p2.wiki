p2 can run healthchecks to monitor the status of a pod. To opt into this behavior, your pod needs to expose a `/_status` HTTP endpoint. p2 will issue a GET request to this endpoint every 15 seconds. If it gets a 200 response, the application is considered healthy. Any other response is unhealthy.

To opt into health checking, p2 needs to find your application's port. This comes from an `app-manifest.yaml` file in the root of its hoist artifact. It should contain a key like this:

```yaml
ports:
  81: [status]
```

This tells p2 that the `/_status` endpoint is served on port 81. There are other strings you can put in that array, but none of them have meaning to p2. As long as you have one port with the `status` string, p2 will run healthchecks on your pod. (Behavior is undefined if you have multiple ports with the `status` string.)
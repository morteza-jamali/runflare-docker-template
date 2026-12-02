## Template description

`CMD ["tail", "-f", "/dev/null"]` tells Docker to keep the container’s main process running indefinitely. Since a container normally stops when its main process exits, this can prevent a hosting platform from marking it as stopped just because your app’s process has exited.

But it **doesn’t fix the failure**. It only keeps an otherwise idle container alive; your application may still be broken or not running. It can also hide crashes, because the container remains “up” while doing no useful work.

Normally, set `CMD` to start your actual service, for example:

```dockerfile
CMD ["python", "app.py"]
```

Use `tail -f /dev/null` mainly for debugging or when you deliberately want an idle container to stay available. If the platform requires it, you’d usually need to start your app separately—ideally with a proper process supervisor or entrypoint—rather than rely on `tail` as a fix.
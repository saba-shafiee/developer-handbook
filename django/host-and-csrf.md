# Django hosts and trusted origins

**Type:** Technical note

`ALLOWED_HOSTS` validates request hostnames. `CSRF_TRUSTED_ORIGINS` accepts origins with a scheme for trusted cross-origin writes. Same-origin deployments often need only the host setting.

```python
ALLOWED_HOSTS = ["app.example.test"]
# Only when a separate trusted frontend submits unsafe requests:
CSRF_TRUSTED_ORIGINS = ["https://frontend.example.test"]
```

For `DisallowedHost`, check host forwarding. For a CSRF rejection, compare the request origin and scheme to your intended configuration. If TLS terminates at a reverse proxy, trust scheme headers only when the proxy overwrites them and clients cannot reach the upstream directly. Verify expected form submissions in staging.

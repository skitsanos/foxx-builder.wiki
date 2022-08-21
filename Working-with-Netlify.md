If you are using Netlify, here is an example of how to proxy your URL API calls to ArangoDB Microservices.  

```toml
[build]
    base = "."
    publish = "./dist"
    functions = "netlify-functions/"

[[redirects]]
    from = "/api/*"
    to = "http://{YOUR_HOSTNAME}:8529/_db/{YOUR_DATABASE}/{YOUR_ENDPOINT}/:splat"
    status = 200
    force = true
    headers = {X-From = "Netlify"}

```

Before deploying it on Netlify, make sure there are two variables replaced:

- `{YOUR_HOSTNAME}` - the hostname where ArangoDb is running
- `{YOUR_DATABASE}` - ArangoDB database name where the Foxx service is installed
- `{YOUR_ENDPOINT}` - endpoint where your flex services are mounted
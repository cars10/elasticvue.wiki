You have to manually build elasticvue if you want to host it on a path like `example.com/elasticvue`.

Simply set the `VITE_APP_PUBLIC_PATH` environment variable when building, e.g. when adjusting the Dockerfile:

```dockerfile
RUN VITE_APP_BUILD_MODE=docker VITE_APP_PUBLIC_PATH=/elasticvue/ yarn build
```

Depending on your setup you also have to adjust your webserver config. Using nginx might look like this:

```nginx
server {
  listen 8080;
  server_name _;
  root /usr/share/nginx/html;

  location ^~ /elasticvue {
    alias /usr/share/nginx/html;
    try_files $uri $uri/ /index.html?$args;
  }
}
```
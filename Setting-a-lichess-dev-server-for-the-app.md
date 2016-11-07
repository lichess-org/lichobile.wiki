# CORS

While developing the mobile application you find useful to host the assets in a local webserver, to enable live reloading of the code and speed up and improve the dev experience. For this to work, you need to setup a lichess server with cross origin requests enabled.

First step is to setup the lila dev server like described here:
https://github.com/ornicar/lila/wiki/Lichess-Development-Onboarding

Then you need to enable CORS. This is done in the nginx config, under the web server location config, as shown in the following example.

Note that only the host `http://localhost:8081` is authorized in this example. You can't put `'*'` because the browser would reject the request.

```
server {
  server_name l.org;
  listen 80;

  ...
   
  // CORS rules are defined here
  location / {
    proxy_set_header Host $http_host;
    proxy_set_header X-Forwarded-For $remote_addr;
    proxy_set_header X-Forwarded-Proto $scheme;
    if ($request_method = 'OPTIONS') {
      add_header 'Access-Control-Allow-Origin' 'http://localhost:8081';
      add_header 'Access-Control-Allow-Methods' 'GET, POST, OPTIONS';
      add_header 'Access-Control-Allow-Credentials' 'true';
      add_header 'Access-Control-Allow-Headers' 'DNT,X-CustomHeader,Keep-Alive,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type';
      add_header 'Content-Length' 0;
      return 204;
    }
    add_header 'Access-Control-Allow-Origin' 'http://localhost:8081' always;
    add_header 'Access-Control-Allow-Credentials' 'true' always; 
    proxy_read_timeout 90s;
    proxy_http_version 1.1;
    proxy_pass http://127.0.0.1:9663/;
  }

  ...

}
```

You also need to disable csrf security in lila:

```
// /home/user/lila/conf/application.conf

...

security {
  csfr.enabled = false
}

...
```

At this point you normally have a lichess server that authorizes cross origin requests for your configured host.


# Settings /etc/hosts on android emulator

Remount device to make it writable

    adb -s emulator-5554 remount

Now grap host file and put it in your filesystem

    adb -s emulator-5554 pull /system/etc/hosts ~

Edit and add your hosts, then push it back onto the emulator

    adb -s emulator-5554 push ~/hosts /system/etc/hosts
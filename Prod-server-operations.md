### Putting the site in maintenance mode
1. Once logged into the production server, check the status of nginx using `systemctl status nginx`. It should look something like this:
```
jeremy@dofuslab:~$ systemctl status nginx
● nginx.service - A high performance web server and a reverse proxy server
     Loaded: loaded (/lib/systemd/system/nginx.service; enabled; vendor preset: enabled)
     Active: active (running) since Mon 2025-09-01 08:21:50 UTC; 2 weeks 2 days ago
       Docs: man:nginx(8)
   Main PID: 945 (nginx)
      Tasks: 3 (limit: 2250)
     Memory: 27.0M
     CGroup: /system.slice/nginx.service
             ├─945 nginx: master process /usr/sbin/nginx -g daemon on; master_process on;
             ├─946 nginx: worker process
             └─947 nginx: worker process

Warning: some journal files were not opened due to insufficient permissions.
```

2. Open the nginx config file with `nano` or your preferred text editor:
```
sudo nano /etc/nginx/sites-available/dofus-lab
```

3. In the `location / {` block, set the first statement to `return 503;` (it's likely commented out like # return 503; if so, un-comment it), like so:
```
        location / {
                return 503;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_pass http://localhost:3000;
                proxy_http_version 1.1;
                proxy_set_header Connection 'upgrade';
                proxy_set_header Host $host;
                proxy_cache_bypass $http_upgrade;
        }
```

4. Exit the file and save.

5. Test the configuration with `sudo nginx -t`:
```
jeremy@dofuslab:~$ sudo nginx -t
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

6. Restart nginx:
```
sudo systemctl restart nginx
```

7. https://dofuslab.io should show 503 Service Temporarily Unavailable
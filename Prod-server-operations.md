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

## Troubleshooting

### error: Could not fetch origin

```
(venv) jeremy@dofuslab:~/dofus-lab/client$ pm2 deploy production
--> Deploying to production environment
--> on host 134.209.168.215

  ○ deploying origin/master
  ○ executing pre-deploy-local
  ○ hook pre-deploy
  ○ fetching updates
  ○ full fetch
jeremy@134.209.168.215's password:
Fetching origin
Host key verification failed.
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
error: Could not fetch origin

  fetch failed

Deploy failed
Deploy failed with exit code: 1
(venv) jeremy@dofuslab:~/dofus-lab/client$ git pull
Warning: the ECDSA host key for 'github.com' differs from the key for the IP address '140.82.112.4'
Offending key for IP in /home/jeremy/.ssh/known_hosts:5
Matching host key in /home/jeremy/.ssh/known_hosts:7
Are you sure you want to continue connecting (yes/no)? yes
Already up to date.
(venv) jeremy@dofuslab:~/dofus-lab/client$ ssh-keygen -R 140.82.112.4
# Host 140.82.112.4 found: line 5
/home/jeremy/.ssh/known_hosts updated.
Original contents retained as /home/jeremy/.ssh/known_hosts.old
```

Run `git pull` then `ssh-keygen -R <offending IP address>`
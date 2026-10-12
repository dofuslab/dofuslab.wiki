# Production server operations

Production runs on a **DigitalOcean droplet**, not Heroku. These paths and commands were verified against the successful DOFUS 3.7 deployment on October 11, 2026 (Pacific time; October 12 UTC).

## Deployment layout

| Component | Location / manager |
| --- | --- |
| Backend source checkout | `/home/jeremy/dofus-lab` |
| Python environment | `/home/jeremy/dofus-lab/venv` |
| Backend command directory | `/home/jeremy/dofus-lab/server` |
| Backend service | systemd: `dofus-lab` |
| Frontend deployment command directory | `/home/jeremy/dofus-lab/client` |
| Frontend deployed checkout | `/var/www/production/current/client` |
| Frontend process | PM2: `app` |
| nginx configuration | `/etc/nginx/sites-available/dofus-lab` |

The backend checkout and PM2-managed frontend checkout are separate. Pulling the backend checkout does not deploy the frontend; PM2 deployment does not migrate or sync the backend database.

## Upgrade procedure

### 1. Prepare and gate traffic

- Confirm the release is merged to `master`; review migrations, dependency changes, and required syncs.
- Back up the production database using the established backup procedure and confirm it is usable. Record backend/frontend revisions for recovery. The supplied transcript did **not** show a backup.
- Enable nginx maintenance mode as described below. A `return 503;` inside `location /` does not necessarily block a more specific `/api` location. Inspect the actual configuration and temporarily gate external API traffic during schema/data changes too.
- Verify both gates, then stop the backend as an additional safeguard:

```bash
curl -I https://dofuslab.io/
curl -I https://dofuslab.io/api/graphql
sudo systemctl stop dofus-lab
```

Both requests should return 503 while their maintenance gates are active. The API HEAD request checks the gate, not GraphQL health. The API gate/backend stop are recommended safeguards; the supplied transcript only demonstrated frontend maintenance and a later backend restart.

### 2. Pull the backend checkout and activate its environment

```bash
cd /home/jeremy/dofus-lab
git status --short
git pull --ff-only origin master
git log -1 --oneline
source venv/bin/activate
cd server
```

Stop if there are unexpected local changes; do not discard them with a hard reset. Use the existing production configuration, not `.env.docker`. Never run database initialization commands such as `setup_db` on production.

Install backend dependency changes only when required by the release, using this environment. The 3.7 transcript showed no backend dependency-install step and used Python 3.7; review runtime compatibility for future dependency updates.

### 3. Migrate before syncing spells

```bash
flask db heads
flask db current
flask db upgrade
flask db current
```

`heads` reports revisions in the source code, **not** the database's applied revision. `current` checks the actual database. Expect one head for this release; investigate multiple heads rather than using `flask db stamp` to bypass migrations.

DOFUS 3.7's chain is:

```text
1cb498f44c5b -> ab37a012c9e1 -> 2d6cb4f07a31 (head)
```

The weapon migration changes saved 85% damage mages to 100% and 50% to 10% for all four elements; 68% and unmaged weapons stay unchanged. Independent healing conversion starts unset. The spell migration adds `spell.dofus_db_id`.

### 4. Sync only the data changed by the release

For changed sets/equipment JSON:

```bash
python -m oneoff.sync_game_data
```

This synchronizes **sets, items, weapons, pets, and mounts**, not spells. Review the preview, especially deletions, before typing `SYNC`: records absent from input can be deleted. Require a completed summary with zero errors. It updates all source entries and can take several minutes; a preview is not a completed sync.

For changed spells/buffs JSON, the initial 3.7 rollout requires this full sync **after migration**:

```bash
python -m oneoff.sync_class
```

This rebuilds spell/variant records and buffs, changing spell-record UUIDs. It is not a preview. The current spell/buff rebuild is transactional and rolls back on an exception. Use it instead of `sync_spell` for the initial rollout: merely adding the nullable ID column does not backfill old spells, so incremental ID-based syncing can create duplicates.

For this 3.7 release specifically, a successful `sync_game_data` run before migration does **not** need repeating. The migrations do not undo the synced equipment catalog. This is not a blanket rule for future migrations.

### 5. Restart the backend, then deploy the frontend

```bash
sudo systemctl restart dofus-lab
sudo systemctl status dofus-lab --no-pager
sudo journalctl -u dofus-lab -n 50 --no-pager
```

Resolve startup errors first. Avoid sharing credentials from logs publicly.

The frontend production build queries the production GraphQL API. After the backend upgrade/sync succeeds, remove any temporary **API-only** maintenance return and validate/reload nginx, keeping the frontend `location /` 503 active. Alternatively, use an established restriction that permits the build's API requests. Do not build with the backend stopped or its API blocked.

Check the read-only class-selector query:

```bash
curl --fail -sS https://dofuslab.io/api/graphql \
  -H 'Content-Type: application/json' \
  -H 'Accept-Language: en' \
  --data '{"query":"{ classes { name } }"}'
```

Expect `data.classes` without GraphQL `errors`; HTTP 200 alone is insufficient.

Deploy from the source checkout's **client directory**, which contains the PM2 configuration:

```bash
cd /home/jeremy/dofus-lab/client
pm2 deploy ecosystem.config.js production
pm2 list
```

`pm2 deploy production` also worked from this directory in the transcript. The explicit filename avoids ambiguity. The configured post-deploy hook installs frontend dependencies, builds, reloads `app` with the production environment, and saves the PM2 process list. It supplies production GraphQL settings; do not build/reload/save a second time after a successful deployment. The 3.7 build took about six minutes.

PM2 resets its managed checkout to the target revision; do not keep manual edits there. Compare both deployed revisions before reopening traffic:

```bash
git -C /home/jeremy/dofus-lab rev-parse HEAD
git -C /var/www/production/current rev-parse HEAD
```

Investigate unexpected differences and avoid merging another release during deployment.

### 6. Restore service and smoke-test

Comment out/remove only the maintenance `return 503;` lines added for deployment, including any remaining API gate, preserving normal proxy directives:

```bash
sudo nano /etc/nginx/sites-available/dofus-lab
sudo nginx -t && sudo systemctl reload nginx
curl -I https://dofuslab.io/
curl -I https://dofuslab.io/en/
```

The root returned **307 with `Location: /en/`** after this deployment; that locale redirect is normal. Check that the localized page and an existing build load. Smoke-test equipment/exos, weapon conversions after reload, trophy conditions/stats, spell calculators, search, and mobile layout. Keep original builds read-only and use disposable builds for changes.

If any migration, sync, restart, or build fails, keep maintenance enabled and stop before subsequent steps. Do not blindly downgrade: dropping the healing field loses newly saved healing conversions, and reversing percentages changes new mages too. Recover compatible code/data together using the backup and recorded revisions.

### Frontend-only releases

If there are no backend, schema, or data changes, skip migrations and both data sync scripts. Pull the source checkout, deploy from its `client` directory, and smoke-test. Use maintenance mode if needed during the build. No backend restart is required merely for a frontend-only fix.

## Putting the site in maintenance mode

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

6. Reload nginx only if validation succeeds:
```
sudo nginx -t && sudo systemctl reload nginx
```

7. https://dofuslab.io should show 503 Service Temporarily Unavailable

## Troubleshooting

### Flask cannot locate the application

The transcript hit this at the repository root. Activate `/home/jeremy/dofus-lab/venv`, then change to `/home/jeremy/dofus-lab/server` before running Flask commands.

### `column "dofus_db_id" of relation "spell" does not exist`

The spell sync ran before migration. Run `flask db upgrade`, then retry `python -m oneoff.sync_class`. The current failed spell/buff transaction rolls back. A separately completed equipment sync remains committed and does not need rerunning for this error.

### PM2 cannot find a deployment configuration

The transcript hit this from `server`. Run the deployment from `/home/jeremy/dofus-lab/client`, using `pm2 deploy ecosystem.config.js production`.

### Unexpected frontend Git origin

The backend pull reported `dofuslab/dofuslab`, but the existing PM2 checkout fetched the legacy `samlee405/dofus-lab` origin. Both reached `28f4fc27` for this rollout. Check before future deployments:

```bash
git -C /home/jeremy/dofus-lab remote -v
git -C /var/www/production/current remote -v
```

Confirm the intended repository and access before changing either remote. Updating the PM2 configuration does not prove an existing checkout's origin changed. These documentation changes do not alter production remotes.

### Non-fatal warnings in this rollout

- nginx's `proxy_headers_hash` sizing warning did not prevent validation/reload. Track tuning separately; do not ignore configuration errors.
- Next.js reported an unrecognized `turbopack.env` setting, DefinePlugin conflicts for `NEXT_DEPLOYMENT_ID`/`NEXT_RUNTIME`, and large page-data warnings. The build nevertheless completed; these remain follow-up work.
- Next.js skipped its built-in type/lint validation. The script still ran `tsc --project tsconfig.server.json`, but this transcript does not establish a full client type-check or lint pass.
- Repeated SSH password prompts during PM2 deployment did not prevent success. SSH-key configuration can be reviewed separately; never publish private keys.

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

The transcript above is historical. Before accepting a replacement key or removing an entry, verify GitHub's expected fingerprints against [GitHub's official documentation](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints). If it is a confirmed stale entry, remove only that exact host/IP entry and retry. Do not blindly trust changed keys, delete the entire `known_hosts` file, or disable verification as a troubleshooting shortcut.

## Recorded 3.7 deployment

The supplied October 11, 2026 transcript confirms:

- Backend and frontend reached `28f4fc27`.
- Equipment sync: **521 sets updated; 5 items created; 3,696 items updated; zero deletions, skips, or errors**. New items: Trainer, Tamer, Minor Mule, Mule, Major Mule.
- The initial spell sync failed before migration. Both migrations then applied, and the retried spell sync completed through `Adding buffs to database` without a traceback.
- Backend restart succeeded; PM2 built, reloaded `app`, saved its process list, and reported deployment success.
- The frontend returned 503 during maintenance and the normal root locale redirect afterward.

The log did not show a database backup, an API maintenance check, or a post-migration `flask db current`. Those steps above are recommended safeguards, not claims about historical actions. The raw transcript is not published here, avoiding unnecessary session details and stack traces.

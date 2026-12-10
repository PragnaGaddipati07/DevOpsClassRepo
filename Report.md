Step 1 – What's unsafe in insecure-compose.yaml


user: "0": the web app runs as root. If someone breaks into the app, they're root inside the container straight away.
privileged: true: the container gets almost full access to the host. It's no longer isolated, so a hacked app puts the whole machine at risk.
DB_PASSWORD: committed-classroom-example: the password is written in the file, so it ends up in Git and stays in the history even if I delete it later.
MYSQL_ROOT_PASSWORD: committed-classroom-example: the same problem for the database root account. It's also the same password as the app's, so one leak gives away both.
3306:3306 on db: MySQL is open to the whole network, and anyone on the same Wi-Fi could try to log in. Only web needs the DB, and it reaches it internally at db:3306.
No limits or healthcheck: no dropped capabilities, no read-only filesystem, no memory limit, and web doesn't wait for the DB to be ready.

Step 2 – Safer settings and trade-offs


user: "0" → user: "1000:1000" (non-root)
privileged: true → removed, replaced by cap_drop: [ALL] and security_opt: ["no-new-privileges:true"]
DB_PASSWORD: committed-... → DB_PASSWORD: ${DB_PASSWORD:?set in .env}
MYSQL_ROOT_PASSWORD: committed-... → ${MYSQL_ROOT_PASSWORD:?set in .env}, a different password, plus MYSQL_USER/MYSQL_PASSWORD for the app
db ports: ["3306:3306"] → removed
nothing → read_only: true, tmpfs: [/tmp], mem_limit: 256m, pids_limit: 100, a healthcheck on db, and depends_on: service_healthy on web

.env is in .gitignore. I committed a .env.example with placeholder values only.

What each change costs:

Non-root: the app can't write to root-owned folders or bind ports below 1024. Neither matters here, because it uses 8000.
No privileged mode or capabilities: if the app ever needs something special, I have to add back that one capability on purpose.
3–4. Passwords from .env: everyone has to create their own .env first, and Compose refuses to start without it. Two passwords to manage instead of one.
No 3306 on the host: I can't open the DB from a desktop tool, so I use docker compose exec db mysql -u root -p instead.
Read-only and limits: if the app writes outside /tmp it breaks, and a memory limit set too low could kill it under load.


Step 3 – Scan findings

Finding	Decision	Reason	Owner
SYNTHETIC-1, HTTP parser, critical	Fix now, block the release until it's patched	Anyone can reach it through public requests, and a patch exists, so there's no reason to wait	Developer team: upgrade, rebuild, rescan
SYNTHETIC-2, build-only compiler, high	Check, then remove or accept	It's only a risk if it's in the final runtime image. [I checked with docker compose exec web which gcc: result ___]. If it's absent, accept it. If it's present, use a multi-stage Dockerfile	DevOps (owns the build)
SYNTHETIC-3, optional library, medium	Accept for now, review in 2 weeks	No patch yet and reachability unknown. First check whether the app uses it, remove it if not, and otherwise watch for a patch	Developer (component owner)

Step 4 – Red → green CI
Not done yet.
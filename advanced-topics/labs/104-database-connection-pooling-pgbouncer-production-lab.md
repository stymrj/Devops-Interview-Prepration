# Database Connection Pooling & PgBouncer in Production — Hands-On Lab

Nine drills that turn pooling answers into real experience. Each exercise gives you a goal, the steps, what you should see, and why it matters in the interview.

You need Docker. Everything runs locally with throwaway containers — never practise pool exhaustion or session killing on a production database.

```bash
docker network create pool-lab
docker run -d --name pool-pg --network pool-lab \
  -e POSTGRES_PASSWORD=labpass -e POSTGRES_DB=appdb postgres:16-alpine
```

---

## Exercise 1: Count the cost of raw connections

**Goal:** See one backend process per connection (Q1).

**Steps:** Open several sessions and inspect `pg_stat_activity`.

```bash
for i in 1 2 3 4 5; do
  docker run -d --rm --network pool-lab postgres:16-alpine \
    psql "postgres://postgres:labpass@pool-pg/appdb" -c "select pg_sleep(60);"
done
docker exec pool-pg psql -U postgres -d appdb \
  -c "select state, count(*) from pg_stat_activity group by state;"
```

**You should see:** Several active backends, one per client session.

**Why it matters:** This is the resource pooling exists to bound.

---

## Exercise 2: Put PgBouncer in front

**Goal:** Route clients through a transaction-mode pool (Q4).

**Steps:** Start PgBouncer with a small server pool and connect through it.

```bash
docker run -d --name pool-bouncer --network pool-lab -p 6432:6432 \
  -e DATABASES_HOST=pool-pg -e DATABASES_PORT=5432 \
  -e DATABASES_USER=postgres -e DATABASES_PASSWORD=labpass \
  -e DATABASES_DBNAME=appdb -e POOL_MODE=transaction \
  -e DEFAULT_POOL_SIZE=5 -e MAX_CLIENT_CONN=100 \
  edoburu/pgbouncer:latest
psql "postgres://postgres:labpass@localhost:6432/appdb" -c "select 1;"
```

**You should see:** The query succeeds through port 6432.

**Why it matters:** Clients now talk to the pooler, not the database.

---

## Exercise 3: Multiplex many clients onto few servers

**Goal:** Prove 20 clients can share 5 server connections (Q2, Q6).

**Steps:** Fire 20 short queries in parallel, then check server connections.

```bash
for i in $(seq 1 20); do
  psql "postgres://postgres:labpass@localhost:6432/appdb" -c "select pg_sleep(2);" &
done; wait
docker exec pool-pg psql -U postgres -d appdb \
  -c "select count(*) from pg_stat_activity where datname='appdb';"
```

**You should see:** Far fewer database backends than the 20 clients.

**Why it matters:** This multiplexing is the whole point of the pooler.

---

## Exercise 4: Watch the queue form

**Goal:** Observe clients waiting when the pool is full (Q7, Q11).

**Steps:** Hold all 5 server connections with long sleeps, then run one more query and check the admin console.

```bash
for i in 1 2 3 4 5; do
  psql "postgres://postgres:labpass@localhost:6432/appdb" -c "select pg_sleep(15);" &
done
sleep 1
psql "postgres://postgres:labpass@localhost:6432/pgbouncer" -c "SHOW POOLS;"
wait
```

**You should see:** Waiting clients (`cl_waiting`) above zero while servers are busy.

**Why it matters:** Client wait is your earliest saturation signal.

---

## Exercise 5: Break session state on purpose

**Goal:** Feel what transaction mode breaks (Q5).

**Steps:** Set a session variable in one transaction and read it in the next.

```bash
psql "postgres://postgres:labpass@localhost:6432/appdb" \
  -c "set myapp.tenant = 'acme';" -c "show myapp.tenant;"
```

**You should see:** The second statement may fail or show nothing, because a different server connection served it.

**Why it matters:** This is the audit you must do before switching modes.

---

## Exercise 6: Use SET LOCAL instead

**Goal:** Fix Exercise 5 the transaction-safe way (Q5).

**Steps:** Set the variable inside one transaction.

```bash
psql "postgres://postgres:labpass@localhost:6432/appdb" \
  -c "begin; set local myapp.tenant = 'acme'; show myapp.tenant; commit;"
```

**You should see:** The value is visible inside the transaction.

**Why it matters:** `SET LOCAL` is the standard migration path.

---

## Exercise 7: Find idle-in-transaction sessions

**Goal:** Spot the app bug that holds connections hostage (Q12).

**Steps:** Open a transaction, leave it idle, and query for it.

```bash
psql "postgres://postgres:labpass@localhost:6432/appdb" \
  -c "begin; select 1; select pg_sleep(20); commit;" &
sleep 2
docker exec pool-pg psql -U postgres -d appdb -c \
  "select pid, state, now() - xact_start as age from pg_stat_activity where state like 'idle in transaction%';"
wait
```

**You should see:** The session listed with a growing transaction age.

**Why it matters:** This query is the first move in a connection incident.

---

## Exercise 8: Compare session and transaction mode

**Goal:** See why session mode pools poorly (Q4).

**Steps:** Restart PgBouncer with `POOL_MODE=session`, repeat Exercise 3, and compare backend counts.

**You should see:** More server connections held for the whole client session.

**Why it matters:** Mode choice is a capacity decision, not a preference.

---

## Exercise 9: Clean up and write the runbook line

**Goal:** Leave no lab behind and capture the lesson (Q11, Q12).

**Steps:** Remove containers and note the three numbers you would alert on.

```bash
docker rm -f pool-bouncer pool-pg
docker network rm pool-lab
```

**You should see:** Containers and network removed.

**Why it matters:** In the interview, name the alerts: client wait time, waiting clients, idle-in-transaction age.

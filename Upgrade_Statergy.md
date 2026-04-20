# PostgreSQL Upgrade Strategy

## 1. Migration Process

1. Clone the production database to staging and create a new database with the new version. Then, try to dump and restore the data from the old staging to the new one. Check everything properly to make sure the data moved correctly and is working perfectly.

2. Do a practice run on staging to see how much downtime we will have. Then, in production, create a new version database and do the dump and restore. Keep the old database for safety. Once everything is working and tests pass, point the application to the new database. Keep the old one as a backup for a few days.

---

## 2. Critical Audit Checklist

We have to check these things because they changed in the newer versions of PostgreSQL. These are some examples of the important things to check. We should also check any other special features we are using in our database.

1. **Date/Time data types**       -> abstime, reltime, tinterval columns
2. **tsearch2 extension**         -> check installed extensions
3. **pg_stat_activity columns**   -> monitoring, Grafana dashboards
4. **PostGIS extension**          -> version, spatial functions, spatial indexes
5. **Java / Hibernate / JDBC**    -> driver version, dialect, auto DDL setting
6. **GIN indexes & performance**  -> rebuild after migration, compare query speeds
7. **WITH OIDS tables**           -> check all tables
8. **Stored procedures/triggers** -> test all business logic


## 3. Phase 1: Pre-Upgrade Audit SQL

We need to run SQL queries like these before we start. These are some examples of the main checks to find possible upgrade issues based on AWS and other sources.

1. **Check for Old Data Types** (abstime, reltime, tinterval)
This data cannot be migrated to version 12+. Must be converted.

```sql
SELECT table_schema, table_name, column_name, udt_name
FROM information_schema.columns
WHERE udt_name IN ('abstime', 'reltime', 'tinterval');
```

2. **Check for Tables with OIDs**
PostgreSQL 12 removed OIDs. These tables will fail to upgrade.

```sql
SELECT n.nspname AS schema, c.relname AS table
FROM pg_class c
JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE c.relhasoids = true
AND n.nspname NOT IN ('pg_catalog', 'information_schema');
```

3. **Check for the tsearch2 extension**
This extension is removed in version 10+. Must be rewritten.

```sql
SELECT * FROM pg_extension WHERE extname = 'tsearch2';
```

4. **Check for Prepared Transactions** (Must be 0)
These block the upgrade and cause DMS to fail.

```sql
SELECT count(*) FROM pg_catalog.pg_prepared_xacts;
```

5. **Check for "Large Objects"** (Memory Risk)
If > 25 Million, you need an RDS instance with 32GB+ RAM.

```sql
SELECT count(*) FROM pg_largeobject_metadata;
```

6. **Check for Role Names Starting with pg_**
Role names starting with pg_ should be reviewed because PostgreSQL and AWS use pg_ names for system roles.

```sql
SELECT rolname FROM pg_roles WHERE rolname LIKE 'pg_%';
```

7. **Check for Objects depending on pg_stat_activity**
Since column names changed, any View using this will break.

```sql
SELECT schemaname, viewname, definition
FROM pg_views
WHERE definition ILIKE '%pg_stat_activity%';
```

---

## 4. Migration Approaches Overview

We have 6 approaches to version upgrade/migrate.

1) **Logical Migration** (pg_dump / pg_restore)
2) **AWS Database Migration Service** (DMS)
3) **In-Place Major Version Upgrade**
4) **AWS Blue/Green Deployment**
5) **Native Logical Replication**
6) **Snapshot Restore & Upgrade**

*   **Methods 1 & 2** are the best for very old versions (10.1).
*   **Methods 3 & 6** are the easiest but have higher risk of errors during the jump.
*   **Methods 4 & 5** are the most modern but have the strictest version requirements (Method 4 needs 11.1+, and major-version-upgrade Blue/Green has higher patch-level requirements; Method 5 needs 10+).

---

### 1) Logical Migration (pg_dump / pg_restore)

Logical migration involves creating a new target database and migrating all schema and data from the source to the target instance while maintaining full data integrity.

We need two tools to do this logical migration:
1. pg_dump : Extracts the database schema and data into a portable format. This is the primary extraction tool.
2. pg_restore : it takes the dump file and re-plays the instructions to create the tables and insert the data into new pg 17.

There are two ways to save the data in file when you run pg_dump:
1. .sql : it is just a massive list of SQL commands (it is very slow and the file size is huge).
2. .dump or -Fc : this is the professional way. It is a compressed, binary file. It supports parallel restoring.

steps:
1) run pg_dump
2) create a new database
3) run pg_restore using parallel jobs (multiple CPU cores) to ensure the fastest possible data restoration.
4) run the ANALYZE command to regenerate database statistics for optimal query performance.

### Challenges:
*   **1) Downtime** : The database must be offline for all write operations during the entire process to prevent data inconsistency.
*   **2) Disk Space** : Sufficient storage is required on the jump-server to hold the temporary .dump file.
*   **3) Large Objects** : Migrating legacy OID-based large objects can be very slow and may require additional RAM on the restoration instance.


### 2) AWS Database Migration Service (DMS)

**"Live Data Synchronizer"**

DMS acts as a bridge between the old and new databases. It works in two steps:

1.  **Full Load:** DMS copies all your existing data from the old tables to the new PostgreSQL 17 database.
2.  **CDC (Live Sync):** After copying the old data, DMS watches for any new changes (Inserts, Updates, Deletes) in the old database and copies them to the new one in real-time. This keeps both databases synced.

*Note: While Full Load works for version 10.1, official CDC (Live Sync) support generally requires PostgreSQL 9.4 or higher.*

#### Advantages:
*   **Near-Zero Downtime:** Production remains live while data is synced. Cutover involves a minimal delay (5-10 minutes) for the final URL switch.
*   **Managed Service:** AWS manages the replication instance and synchronization engine.

#### Disadvantages:
*   **Primary Key Requirement:** Tables without primary keys cannot handle live **Updates or Deletes** during the CDC phase.
    *   *Pro Tip: While DMS can technically sync tables without Primary Keys using `REPLICA IDENTITY FULL`, it is extremely slow and generally not recommended for high-traffic production databases.*
*   **Data Type Translation:** Complex or custom data types (like PostGIS or legacy Blobs) can sometimes be corrupted or fail during translation.
*   **Cost Efficiency:** You must pay for a temporary **Replication Instance** for the duration of the migration.

### 3) In-Place Major Version Upgrade

This means clicking the **"Modify"** button in AWS and choosing the new version. AWS does the upgrade in the background.

**Important:** AWS does not let us jump from 10.1 to 17 in one click. We have to do it in steps (hops).
*   *Example only:* 10.1 -> some middle version -> 17. We must check AWS documents for the real steps.

#### Advantages:
*   **Same Endpoint:** The DNS endpoint remains identical; no application connection string changes are required.
*   **AWS Managed:** AWS automatically takes an "Insurance" snapshot before starting and handles internal file movements.

#### Disadvantages:
*   **Forced Downtime:** The database is offline for the entire duration of all version hops. No read or write access is possible.
*   **No Rollback Point:** If the upgrade reaches 90% and fails, it cannot be "undone." You must restore the entire database from a snapshot, causing massive downtime.
*   **Manual Configuration:** You must create and tune a new **Parameter Group** for every version jump.
*   **Extension Conflicts:** Extensions like **PostGIS** must be updated manually *before* the version jump or the process will fail.
*   **Read Replicas:** Read replicas are normally upgraded along with the primary. If we do not want that, we should promote or delete them before starting.
*   **Large Object Risk:** If the database has 25M+ large objects, the metadata rewrite phase will be extremely slow.


### 4) AWS Blue/Green Deployment

This is the **"Stunt Double"** method for our database upgrade process.
*   **Blue:** Our current production environment.
*   **Green:** An exact mirror copy that AWS creates and manages.

**Process:**
1.  AWS provisions the Green environment (a synchronized mirror of current DB).
2.  Data is synced from Blue to Green in real-time using AWS-managed replication.
3.  We perform the upgrade to PostgreSQL 17 on the Green instance only.
4.  Full application testing is performed on the Green database while production remains high-available on Blue.
5.  When satisfied, we execute a **Switchover**; AWS swaps the URLs in roughly 60 seconds.

#### Advantages:
*   **Zero Risk to Production:** No changes are made to the live database until the very last second.
*   **Near-Zero Downtime:** The final cutover is a DNS switch, lasting only seconds.
*   **Simplified Rollback:** If performance issues arise post-switchover, we can immediately point back to the Blue instance.

#### Disadvantages:
*   **Version Incompatibility:** This feature is supported for RDS PostgreSQL version **11.1 and higher**, but major-version-upgrade Blue/Green requires newer patch levels. We cannot use this for our current v10.1 instance.
*   **Infrastructure Cost:** We must budget for two identical database clusters during the testing and sync phase.
*   **Sync Delays:** Heavy write traffic on the Blue database can cause replication lag, which blocks the final switchover until caught up.

### 5) Native Logical Replication

This is a built-in PostgreSQL feature using the **"Publish and Subscribe"** model.

**Process:**
1.  Configure the old database to support logical data capture.
2.  Set up the old database to **publish** specific tables.
3.  Set up the new database to **subscribe** to that publication.
4.  Data flows from the old database to the new one in real-time.

#### Advantages:
*   **Total Control:** You can choose exactly which tables to move and skip old data to save space.
*   **Near-Zero Downtime:** Only a simple URL switch is needed for the final cutover.
*   **No Extra AWS Costs:** You do not have to pay for an additional replication instance.

#### Disadvantages:
*   **Version Requirement:** This feature requires **PostgreSQL 10 or higher**. Our current v10.1 source meets this requirement, but the setup is more manual than AWS DMS.
*   **Highly Manual:** Requires writing manual SQL commands to set up the link.
*   **Data-Only Sync:** This method only moves data. You must manually create the empty tables in the new database before you start.


### 6) Snapshot Restore & Upgrade

This is like an **"Insurance Policy"**. We create a copy of the database and do the upgrade there safely.

**Process:**
1.  Take a **Snapshot** of the current production database.
2.  Restore that snapshot to a **new RDS instance** (this creates a copy).
3.  On the new instance, do the version hops like 10.1 -> some middle version -> 17. We must check AWS documents for the real steps.
4.  Test everything on this new upgraded copy while production is still running on the old one.
5.  If everything is perfect, point the application to the new instance.

#### Advantages:
*   **Zero Risk to Production:** We don't touch the live database until the end.
*   **Unlimited Testing:** We can take as much time as we want to check the data on the new version.
*   **Safe Practice:** It is the safest way to practice the upgrade.

#### Disadvantages:
*   **Pay for two databases:** We have to pay for the new database copy while we are testing.
*   **New data problem:** Any data added to production while we are upgrading the copy must be moved later.
*   **Slow:** Restoring a snapshot and doing multiple jumps is the slowest way to upgrade.

---

## 5. Final Recommendation: AWS DMS

For our specific case, **AWS DMS** is the best choice. It allows for near-zero downtime using CDC (Live Sync) and is a very safe way to migrate.

### How the DMS Process Works:

1. We set up DMS, and in DMS we have two steps: Full Load and CDC.
2. The Replication Instance starts and tells the old database it is ready. It then requests a replication slot.
3. The old database creates a replication slot and locks the WAL files so they are not deleted until the replication slot confirms they can be deleted.
4. Now it starts the Full Load. For example, it begins with the big tables.
5. It starts sending the tables in chunks to the replication instance buffer, then it sends them to the new database and the buffer is cleared.
6. Now the Full Load completes and it has migrated all the existing data.
7. Now CDC starts. It starts sending the data in the WAL to the WAL buffer, then to the WAL sender, then to the replication buffer, and finally to the new database.
8. Now the databases are identical.
9. We have to stop the application for some time and wait for the WAL changes to complete, then we change the URL to the new one.
10. We have to fix the sequences. In the old database, the IDs are at a high number, but in the new database, the counter is reset to 1. If a new request comes, it will try to write at ID 1, which already exists, and will crash. This is why we have to run a command on all tables like `setval`.
11. Finally, drop the replication slot. Otherwise, the old database is still writing changes to the WAL. When you delete the slot, it will finally delete those WAL files.

---

**Note:** After the migration is finished, we must run a command to fix the sequence IDs for all tables in the new database. This is to make sure the ID counters are correct and our application doesn't try to use IDs that are already taken.

**Reference Video:** https://youtu.be/5mJv38RpOlo?si=34RXBrkl1c3SvkoQ

# Upgrade to 12.2.0

## Upgrading the database

If your Zonemaster database uses schema version 1, use the following
instructions to upgrade it to schema version 2.

> You may need to run this command with root privileges.

### Migration script

```sh
perl `perl -MFile::ShareDir -le 'print File::ShareDir::dist_dir("Zonemaster-Backend")'`/patch/patch_db_schema_version_2.pl
```

## Derivation of lifecycle states for existing jobs

Database schema version 1 does not have an explicit column for [job lifecycle]
states. When upgrading from schema version 1, the lifecycle state of each job
(test) is derived from the `progress` value.

| Progress | Derived lifecycle state |
| ---:     | ---                     |
| `0`      | `waiting`               |
| `1`-`99` | `running`               |
| `100`    | `completed`             |

The migration script is not able to reliably distinguish between `completed`,
`cancelled`, and `crashed` jobs. It defaults to classifying all such jobs as
`completed`.

## Hash batch IDs for existing batches

Database schema version 1 only identifies a batch by an integer [batch id].
Schema version 2 adds a [hash batch id], e.g. `B-3fa9c1e07b42d5a8`, which
replaces the integer.

The migration script generates a hash batch id for each existing batch and
prints a list of the integer ids and the corresponding hash batch ids. If you
need the list later, it can be retrieved from the database:

```sql
SELECT id, hash_batch_id, username, created_at FROM batch_jobs ORDER BY id;
```

Integer batch ids can still be used with the API method `batch_status`, but this
is deprecated and will be removed in release v2027.1. Update any client that
stores integer batch ids to use the hash batch ids instead.

## Updates to the configuration file in this version

Review the `[RPCAPI]` section of the configuration file (`backend_config.ini`)
before starting the daemons. See the [configuration documentation] for details.

* The following experimental setting has been removed. **The daemons will not
  start if it is still present.**
  * `enable_user_create`
* The following settings in the configuration file are deprecated to be removed
  in release v2027.1 and a warning will be printed to the log file if either of
  settings are present:
  * `enable_add_api_user`
  * `enable_add_batch_job`
* The following settings are new to the configuration file:
  * `batch_api_key` ("none" by default)
  * `enable_batch_create` ("true" by default)
  * `max_anonymous_batch_size` (5 by default)
* The following two settings may not co-exist in the configuration file.  **The
  daemons will not start if both are present.**
  * `enable_add_batch_job`
  * `enable_batch_create`

## Updates to the RPCAPI in this version

The release also has some changes to the RPCAPI, where some of which are related
to the configuration setting changes above. See [RPCAPI Reference] for details.

* The following experimental API method has been removed:
  * `user_create`
* The following API methods are deprecatde to be removed in release v2027.1:
  * `add_api_user`
  * `add_batch_job`
  * `test_progress`
* The following API method have been added:
  * `batch_create` (1)
  * `conf_max_anonymous_batch_size`
  * `job_status` (1)

(1) `batch_create` and `job_status` where previously defined as experimental API
methods by name only. They have now been redefined with explicit definition in
[RPCAPI Reference].

## Anonymous batches

API method `batch_create` is enabled by default and accepts small batches
**without an API key**. The maximum size is set by `max_anonymous_batch_size`.
Set it to `0` to require an API key for batches of any size.


[Batch id]:                        ../../using/backend/rpcapi-reference.md#batch-id
[Configuration documentation]:     ../../configuration/backend.md
[Hash batch id]:                   ../../using/backend/rpcapi-reference.md#hash-batch-id
[Job lifecycle]:                   ../../using/backend/job-lifecycle.md
[RPCAPI Reference]:                ../../using/backend/rpcapi-reference.md

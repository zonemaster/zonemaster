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


[Job lifecycle]: ../../using/backend/job-lifecycle.md

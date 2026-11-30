# Formal Test States

Each test in the `test_results` table always has exactly one `formal state`.
The state is stored in the `state` column and is restricted to the following
values:

| State | Meaning | Progress | Timestamps |
| --- | --- | --- | --- |
| `waiting` | The test has been created and is waiting for a worker. | `0` | `started_at` and `ended_at` are unset. |
| `running` | A worker has claimed the test and is processing it. | `1`-`99` | `started_at` is set; `ended_at` is unset. |
| `completed` | The test finished normally. | `100` | `started_at` and `ended_at` are set. |
| `cancelled` | The test was terminated because it exceeded the Backend configured maximum execution time. | `100` | `started_at` and `ended_at` are set. |
| `crashed` | The worker processing the test died before the test was completed. | `100` | `started_at` and `ended_at` are set. |

The state is authoritative for the lifecycle of a test. The `progress` column
indicates processing progress while a test is running and is set to `100` for
every terminal state. It cannot be used to distinguish the three terminal states `completed`,
`cancelled`, and `crashed`.

## State Transitions

The only valid transitions are:

```text
waiting -> running  |-> completed
                    |-> cancelled
                    |-> crashed
```

All other state changes are invalid. A test can enter `cancelled` when
Backend's maximum execution time is exceeded. A test can enter `crashed` when
the test worker dies. These terminal states include the corresponding Backend
result entries:

- `cancelled`: `BACKEND_TEST_AGENT:UNABLE_TO_FINISH_TEST`
- `crashed`: `BACKEND_TEST_AGENT:TEST_DIED`

## Database Operations

The lifecycle transitions are performed by the following database operations:

| Operation | Transition |
| --- | --- |
| `create_new_test()`, `add_batch_job()` | Creates a `waiting` test. |
| `claim_test()` | `waiting` to `running`. |
| `store_results()` | `running` to `completed`. |
| `process_unfinished_tests()` | `running` to `cancelled`. |
| `process_dead_test()` | `running` to `crashed`. |

The state constants are exported by `Zonemaster::Backend::DB`:

```perl
$TEST_WAITING
$TEST_RUNNING
$TEST_COMPLETED
$TEST_CANCELLED
$TEST_CRASHED
```

## Migration

When migrating an existing database without `Formal State`, the initial state is derived from the
`progress` value. The state value is not encoded in the database.

| Progress value | Derived legacy state value | `Formal State` value migrated to |                                                                
| ---:           |                            | ---                              |                                                                 
| `0`            | `waiting`                  | `waiting`                        |                                                                 
| `1`-`99`       | `running`                  | `running`                        |                                                                 
| `100`          | `completed`                | `completed`                      |     

Existing tests, during migration, cannot be identified as neither `cancelled` nor `crashed` 
because these states were previously represented as `progress = 100`.

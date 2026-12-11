# Job lifecycle

When a job (test) is submitted, it starts in the `waiting` state. A job is
always in one of the following states.

| State       | Meaning |
|-------------|---------|
| `waiting`   | The job is queued and waiting for a worker. |
| `running`   | The job has been claimed by a worker for processing. |
| `completed` | The job has finished normally. |
| `cancelled` | The job has exceeded the maximum allowed execution time and has been terminated. |
| `crashed`   | The worker processing the job terminated unexpectedly before the job finished. |

`completed`, `cancelled` and `crashed` are final states. Once a job reaches one
of these states, its state does not change.

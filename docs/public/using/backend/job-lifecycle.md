# Job lifecycle

When a job (test) is submitted, it starts in the `waiting` state. A job is
always in one of the following states.

| State       | Meaning                                                                                                     |
|-------------|-------------------------------------------------------------------------------------------------------------|
| `waiting`   | The job is queued and waiting for a worker.                                                                 |
| `running`   | The job has been claimed by a worker for processing.                                                        |
| `completed` | The job has finished normally.                                                                              |
| `cancelled` | The job was cancelled. E.g., by the Test Agent because the job exceeded the maximum allowed execution time. |
| `crashed`   | The worker processing the job terminated unexpectedly before the job finished.                              |

`completed`, `cancelled` and `crashed` are final states. Once a job reaches one
of these states, its state does not change. The state of a job can be inspected
by API method `job_status` (see the [Zonemaster-Backend JSON-RPC API reference]).


[Zonemaster-Backend JSON-RPC API reference]:          ./rpcapi-reference.md#api-method-job_status

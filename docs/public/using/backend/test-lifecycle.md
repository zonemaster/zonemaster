# Test lifecycle

When a test is submitted, it starts in the `waiting` state. A test is always in
one of the following states.

| State       | Meaning |
|-------------|---------|
| `waiting`   | The test is queued and waiting for a worker. |
| `running`   | The test has been claimed by a worker for processing. |
| `completed` | The test has finished normally. |
| `cancelled` | The test has exceeded the maximum allowed execution time and has been terminated. |
| `crashed`   | The worker processing the test terminated unexpectedly before the test finished. |

`completed`, `cancelled` and `crashed` are final states. Once a test reaches one
of these states, its state does not change.

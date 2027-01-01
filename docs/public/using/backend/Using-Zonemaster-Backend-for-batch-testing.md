# Using Zonemaster-Backend for batch testing

## Table of contents

* [Introduction](#introduction)
* [Combining GUI and batch](#combining-gui-and-batch)
* [Configuration to run batches](#configuration-to-run-batches)
* [Run a batch job](#run-a-batch-job)
  * [Start a batch job](#start-a-batch-job)
  * [Status of a batch job](#status-of-a-batch-job)
* [Scale out](#scale-out)
  * [Enable global cache](#enable-global-cache)
  * [Increase the worker pool size](#increase-the-worker-pool-size)
  * [Add more Test Agent services](#add-more-test-agent-services)
  * [Add more test servers](#add-more-test-servers)
* [Queues](#queues)
* [Appendix: Add more JSON-RPC API services]

## Introduction

In [Using the Backend JSON-RPC API] it is shown how a test of a single domain name
(zone) can be started using the JSON-RPC API to Zonemaster-Backend. It is also
possible to start a batch of domain names at the same time. In principle such
a batch is the same thing as running the `start_domain_test` individually for each
domain name in the batch.

This document describes how batches of domain name tests can be run and what
to think about when running batches, especially large ones.

Zonemaster-Backend uses a database to store enqueued tests and
results from tests. It is possible to use SQLite as the database backend for
small installations and test installations, but that is not appropriate for running
real batches on. Therefore in this document it is assumed that Backend has been
installed with [MariaDB/MySQL] or [PostgreSQL].

## Combining GUI and batch

Both GUI and batch uses Zonemaster-Backend that stores the data in the database.
If the same database is used, then all tests run, regardless if they are
started via GUI or a batch, will be available in the GUI interface
using the `get_test_history` (see relevant section in
[Using the Backend JSON-RPC API][Using#find-previous-tests]). Depending on the
situation, running batches on the same Backend as GUI may be desirable or not
recommended. If the results are expected to be available through GUI then the batches must be
run on the same Backend. If the batches are run with a reduced set of test cases
then it can be confusing since the results are not fully comparable with
those from tests started from GUI. If the results from batch tests should not be
mixed with tests from normal GUI tests, a separate installation of Backend is
required, and that might not need any GUI at all.

Test prioritization is another aspect of mixing tests from batches and GUI on the
same Backend. By default Backend will run tests from GUI (or rather by
`start_domain_test`) before test from a batch. In this way interactive GUI users
run tests do not have to wait for a batch to complete. A large batch might run
for days.

## Configuration to run batches

To start a batch job, setting `enable_batch_create` in [backend_config.ini] must
be enabled (*enabled* by default). Moreover a `Batch API Key` must be configured
in [backend_config.ini] (`batch_api_key = ` to be able to create a batch, unless
the batch is small (default for "small" is 5 or fewer domain names in the batch).
It is possible to set several `Batch API Keys` in [backend_config.ini].

After changing these settings, the JSON-RPC API service (running as a daemon)
must be restarted.

## Run a batch job

The `zmb` tool is used for that purpose. A batch job can be started with just a few
domain names or a list of millions of domain names.

### Start a batch job

Batches are created using `batch_create`:

```
$ zmb batch_create --batch-api-key 12345abcde --domain zonemaster.net --domain zonemaster.se --domain zonemaster.fr | jq
{
  "id": 1,
  "jsonrpc": "2.0",
  "result": "B-ea9e7a3d7460427d"
}
```

Options that are mandatory are `--batch-api-key` and `--domain`. Option
`--domain` is repeated for every domain name in the batch. The other options are
optional. For all options see `zmb man`. We here assume that we should create
batches that are larger than "small batches".

The batch ID is found in "result", which is "B-ea9e7a3d7460427d" in this case.
The ID is created by hashing some values, and that is to make it hard to guess
a valid batcb ID.

Listing the domain names one by one is however cumbersome unless it is a very
small batch as above. A better alternative for a larger batch is to create text
file of the domain names to test, one domain name per line. Comments starting
with `#` are permitted, which makes it possible to add meta information to the
file.

```
cat batchfile.txt
# Example batch
zonemaster.net
zonemaster.se
zonemaster.fr
```

Now we can run the same batch as above, but from the file:

```
zmb batch_create --batch-api-key 12345abcde --file batchfile.txt | jq -S
{
  "id": 1,
  "jsonrpc": "2.0",
  "result": "B-3ae415aa863e770d"
}
```

Starting the batch with the domain names one by one or in the file gives exactly
the same result. Also in this case, IDN domain names can be entered both with
A-label and U-label (UTF-8 is assumed).

### Status of a batch job

To check the status of a batch job the batch ID is required ("B-3ae415aa863e770d"
in the case above), using `batch_status`:

```
$ zmb batch_status --batch-id B-ea9e7a3d7460427d | jq
{
  "id": 1,
  "result": {
    "finished_count": 0,
    "running_count": 2,
    "waiting_count": 1
  },
  "jsonrpc": "2.0"
}
```

Two tests are running, one is waiting to be started and none has been completed
yet. `finnished_count` includes `completed`, `cancelled` and `crashed` jobs
(tests). See [Job lifecycle].

To get the test IDs of the the tests in each of the categories, add one or more
of the "--lw" (list waiting), "--lr" (list running) or "--lf" (list finished)
option to the previous call:

```
$ zmb batch_status --batch-id B-ea9e7a3d7460427d --lw --lr --lf| jq
{
  "id": 1,
  "result": {
    "finished_count": 0,
    "running_count": 2,
    "waiting_count": 1,
    "waiting_tests": [
      "b26b874493ed4b57"
    ],
    "running_tests": [
      "9af528070fa2551a",
      "708f82b5176261dc"
    ]
  },
  "jsonrpc": "2.0"
}
```

There is no "finished_tests" since that category is empty.

After some time running the command again (with "--lf") gives:

```json
{
  "id": 1,
  "result": {
    "finished_count": 3,
    "running_count": 0,
    "waiting_count": 0,
    "finished_tests": [
      "9af528070fa2551a",
      "708f82b5176261dc",
      "b26b874493ed4b57"
    ]
  },
  "jsonrpc": "2.0"
}
```

Or without "--lf":

```json
{
  "id": 1,
  "result": {
    "finished_count": 3,
    "running_count": 0,
    "waiting_count": 0
  },
  "jsonrpc": "2.0"
}
```

Now all tests in the batch are completed. The test IDs in `finished_tests`
can be used to get the results with `get_test_results`.

## Scale out

Running a batch can take a long time and if that is a problem then it is possible
to increase the performance by:

* Enabling global cache
* Increasing `number_of_processes_for_batch_testing`
* Adding one or more Test Agent service
* Adding one or more test servers

### Enable global cache

For each domain name in a batch job, a test run is executed.
Each test run keeps its own cache to avoid sending the same query twice.
However these caches are never shared between test runs.
This may result in large numbers of redundant queries for large batches where
the domain name directly (or indirectly) share data with other domain names.
To share responses between test runs, you can enable the global cache feature
which works like a second level cache.

For interactive tests via GUI the global cache is probably not desired. If a user
changes the DNS configuration of a domain then the following tests results should
not be based on old data.

To enable global cache a custom profile must be used. See the instructions in
[Configuration: Global cache in Zonemaster-Engine][Global-cache].

The custom profile is assumed to be `/etc/zonemaster/profile-batch.json`
(Linux) or `/etc/local/zonemaster/profile-batch.json` (FreeBSD).

The custom profile file, say `profile-batch.json`, must be added to the Backend
configuration to be made available for the tests. In `backend_config.ini` look
for the section `[PRIVATE PROFILES]`. Under that add the following line for
Linux:

```
batch=/etc/zonemaster/profile-batch.json
```

For FreeBSD add:

```
batch=/usr/local/etc/zonemaster/profile-batch.json
```

After updating the Backend configuration, restart both JSON-RPC API service and
Test Agent service (all daemons of both services if there are more than one of
each).

Now you can start a batch -- using the same batch file as above -- with:

```
zmb batch_create --batch-api-key 12345abcde --file batchfile.txt | jq -S
{
  "id": 1,
  "jsonrpc": "2.0",
  "result": "B-3af413aa763e770d"
}
```

### Increase the worker pool size

A standard Backend installation has a single Test Agent service. Each Test Agent
service maintains a pool of workers. Test Agents monitor the Backend database for
tests and assigns them to workers.

Increasing the size of the worker pool can improve the testing performance. The
improvement is limited by CPU, I/O, memory and the ability of the Test Agent
service to keep its workers busy, so monitor these factors to find the best
configuration.

To adjust the worker pool size, set `number_of_processes_for_batch_testing` in
the [backend_config.ini] configuration file.

### Add more Test Agent services

If the increase of `number_of_processes_for_batch_testing` does not help anymore
and the server has free resources (IO, CPU and RAM) then adding another Test
Agent services (with its pool of workers) can help.

The default Test Agent service is started by the start script
`/etc/systemd/system/zm-testagent.service` (Rocky Linux),
`/etc/init.d/zm-testagent` (Debian/Ubuntu) or `/usr/local/etc/rc.d/zm_testagent`
(FreeBSD). Create a copy so that the additional Test Agent service has a new
name, new PID file and new log file. Also see the
[Backend installation instructions]. Each Test Agent service will be its own
daemon.

Start the new daemon and now a second Test Agent service is running.
Additional Test Agent services can be added by repeating the steps above.

Unless the different Test Agent services should process different
[queues](#queues) the same configuration file can be used.

### Add more test servers

Adding more servers is a generalization of adding more Test Agent daemons.

* Configure the database to listen on an external interface. The database can
  also be moved to a dedicated server.
* Install Backend on the new Test Agent server, but disable JSON-RPC API service. 
* Update configuration to use the external database server.
* Consider adding more Test Agent services.
* If global cache is used, configure Redis to listen on an external interface.
  The Redis server can also be moved to a dedicated server.
* Consider moving JSON-RPC API service to a dedicated server. If so, update the
  configuration to use the external database server.
* If applicable, configure all parts to use external database server and external
  Redis server.

## Queues

Every enqueued test has a [queue tag][JSON-RPC API#queue]. In the
[configuration][Config#lock_on_queue] file it is set which queue should be
processed by the Test Agent service. Only tests with matching queue value
(default 0) will be processed. Queue tag is set by the JSON-RPC API methods
`start_domain_test` and `batch_create`, respectively (default 0 in both cases).

If desirable it is possible to create a batch with another queue value and then
let a dedicated Test Agent service, possibly on a dedicated server, process the
tests in the batch, while another Test Agent service processes tests from GUI.

It is important to note that if a test is tagged with a queue value that no
Test Agent service uses it will never be processed.

In the end, all completed tests will end up in the same database and will be
mixed when looking for completed tests for the same domain name
(`get_test_history`).

## Appendix: Add more JSON-RPC API services

The JSON-RPC API service listens by default on 127.0.0.1 on port 5000. That is
governed by the start script for the JSON-RPC API service which is
`/etc/systemd/system/zm-rpcapi.service` (Rocky Linux), `/etc/init.d/zm-rpcapi`
(Ubuntu and Debian) or `/usr/local/etc/rc.d/zm_rpcapi` (FreeBSD). Create a copy
so that the additional service (daemon) has a new name, new PID file, new log
file and listens to a new port. Also see the [Backend installation instructions].

Start the new daemon and now a second JSON-RPC API service is running.

To be useful, the second JSON-RPC API service should probably have a different
configuration file too. The configuration file is found as
`/etc/zonemaster/backend_config.ini` (Linux) or as
`/usr/local/etc/zonemaster/backend_config.ini` (FreeBSD). The database settings
must not be changed, or else the two JSON-RPC API services will not be part of
the same Zonemaster Backend. Examples of settings that could be different between
the two JSON-RPC API services are:

* enable_add_api_user
* Available profiles

Restart the JSON-RPC API services to use the updated configuration files.


[Appendix: Add more JSON-RPC API services]:     #appendix-add-more-json-rpc-api-services
[Backend installation instructions]:            ../../installation/zonemaster-backend.md
[Backend_config.ini]:                           ../../configuration/backend.md
[Global-cache]:                                 ../../configuration/global-cache.md
[Job lifecycle]:                                ./job-lifecycle.md
[MariaDB/MySQL]:                                ../../installation/zonemaster-backend.md#7-installation-with-mariadb
[PostgreSQL]:                                   ../../installation/zonemaster-backend.md#8-installation-with-postgresql
[Using the Backend JSON-RPC API]:               Using-Zonemaster-Backend-JSON-RPC-API.md
[Using#find-previous-tests]:                    Using-Zonemaster-Backend-JSON-RPC-API.md#find-previous-tests
[JSON-RPC API#queue]:                           rpcapi-reference.md#queue
[Config#lock_on_queue]:                         ../../configuration/backend.md#lock_on_queue

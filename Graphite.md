# Setting Up Graphite Analytics

In order to enable Graphite events reporting, you must provide necessary settings, like socket and event name prefix, via [queue configuration](https://github.com/avito-tech/Emcee/wiki/Queue-Server-Run-Configuration).

# Events

All events will be prefixed by a string from queue configuration.

## `[prefix].queue.workers.utilizable.count.<emcee_version>.<queue_host>.reserved.reserved.reserved`

Indicates how many workers are utilizable by the given queue host and version. This metric describes how worker sharing feature is behaving.

## `[prefix].queue.buckets.dequeue.<worker_id>.<emcee_version>.reserved.reserved.reserved`

An event of dequeueing a single bucket by the given `worker_id`.

## `[prefix].queue.tests.dequeue.<worker_id>.<emcee_version>.reserved.reserved.reserved`

An event of dequeueing a number of tests by the given `worker_id`. Test count depends on how many tests are in the dequeued bucket.

## `[prefix].queue.buckets.enqueue.<emcee_version>.reserved.reserved.reserved`

An event of bucket enqueueing. Happens when you schedule a job with tests. Each bucket may contain an arbitrary number of tests.

## `[prefix].queue.tests.enqueue.<emcee_version>.reserved.reserved.reserved`

An event of test enqueueing. Happens when you schedule a job with tests. 

## `[prefix].queue.job.count.<queue_host>.<emcee_version>.reserved.reserved.reserved`

An event indicating how many jobs are scheduled onto the queue. When job completes, it is removed. Each job usually represents a single test run. This metric can be used to estimate how many test run jobs are happening at the same time.
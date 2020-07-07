# Setting Up Graphite Analytics

In order to enable Graphite events reporting, you must provide necessary settings, like socket and event name prefix, via [queue configuration](https://github.com/avito-tech/Emcee/wiki/Queue-Server-Run-Configuration).

# Events

All events will be prefixed by a string from queue configuration.

***
```
[prefix].queue.workers.utilizable.count.<emcee_version>.<queue_host>.reserved.reserved.reserved
```

Indicates how many workers are utilizable by the given queue host and version. This metric describes how worker sharing feature is behaving.

***
```
[prefix].queue.buckets.dequeue.<worker_id>.<emcee_version>.reserved.reserved.reserved
```

An event of dequeueing a single bucket by the given `worker_id`.

***
```
[prefix].queue.tests.dequeue.<worker_id>.<emcee_version>.reserved.reserved.reserved
```

An event of dequeueing a number of tests by the given `worker_id`. Test count depends on how many tests are in the dequeued bucket.

***
```
[prefix].queue.buckets.enqueue.<emcee_version>.reserved.reserved.reserved
```

An event of bucket enqueueing. Happens when you schedule a job with tests. Each bucket may contain an arbitrary number of tests.

***
```
[prefix].queue.tests.enqueue.<emcee_version>.reserved.reserved.reserved
```

An event of test enqueueing. Happens when you schedule a job with tests. 

***
```
[prefix].queue.jobs.count.<queue_host>.<emcee_version>.reserved.reserved.reserved
```

An event indicating how many jobs are scheduled onto the queue. When job completes, it is removed. Each job usually represents a single test run. This metric can be used to estimate how many test run jobs are happening at the same time.

***
```
[prefix].queue.jobs.state.dequeued.<queue_host>.<job_id>.<emcee_version>.reserved.reserved.reserved
```

Current number of dequeued buckets for a given `job_id` on a queue running on `queue_host`, with `emcee_version` version. This metric can indicate how many devices (simulators) are busy performing the given job.

***
```
[prefix].queue.jobs.state.dequeued.<queue_host>.<job_id>.<emcee_version>.reserved.reserved.reserved
```

Current number of enqueued buckets for a given `job_id` on a queue running on `queue_host`, with `emcee_version` version. 
While workers are performing tests from the given `job_id`, this metric will decrease. 

***
```
[prefix].queue.state.dequeued.<queue_host>.<emcee_version>.reserved.reserved.reserved
```

This is a global metric for all jobs across the queue running on `queue_host` and with `emcee_version` version. This metric can indicate how many devices (simulators) are busy executing jobs from the specified queue. If queue is empty, and all devices are idle, this metric will have value of 0. If queue has some buckets enqueues, and all devices are busy, this metric will indicate how many devices are processing buckets.

***
```
[prefix].queue.state.enqueued.<queue_host>.<emcee_version>.reserved.reserved.reserved
```

This is a global metric for all jobs across the queue running on `queue_host` and with `emcee_version` version. This metric indicates how many buckets are enqueued. Each bucket may have an arbitrary number of tests in it.

***
```
[prefix].queue.buckets.stuck.<reason>.<queue_host>.<emcee_version>.reserved.reserved.reserved
```

This event happens when a queue running on `queue_host` and with `emcee_version` version detects a stuck bucket, and it re-enqueues it back to the queue. `reason` indicates why queue decided to re-enqueue the bucket: it can be because worker process is silent (e.g. crashed) or because it lost its bucket (switched to processing another bucket without retuning back the testing results).


***
```
[prefix].tests.time_to_start.<test_class_name>.<test_method_name>.<emcee_version>.reserved.reserved.reserved
```

This event indicates a duration between when test `test_class_name/test_method_name` is enqueued to the queue and it starts executing. This metric indicates how long the test was held in the queue. Generally it does not matter which exact test has been held. Holding tests in queue for long durations means workers are not serving the queue fast enough, and that jobs are moving slower for the users.

***
```
[prefix].queue.worker.status.<worker_id>.<status>.<emcee_version>.reserved
```

This event indicates a `status` of `worker_id` for queue with `emcee_version` version. Queue host must be added as well, but it is not there yet.
Workers may have different statuses, e.g. `notRegistered` when worker has failed to start (or still starting), `disabled` when worker has been explicitly disabled, `silent` when worker has started but became unresponsive, and `alive` when worker appears to be working normally.


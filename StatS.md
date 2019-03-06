# Overview

**StatS** is a standalone subsystem part of the **CGRateS** infrastructure, designed to aggregate and calculate statistical metrics for the generic *Events* (hashmaps) it receives. 

Both receiving of *Events* as well as *Metrics* displaying is performed via a complete set of [RPC](Home#remote-management) **APIs**.

Since it's real-time nature, **StatS** are designed towards high throughput being able to process thousands of *Events* per second. This is doable since each *StatQueue* is a very light object, held in memory and eventually backed up in *DataDB*.

# Processing logic

When a new *Event* is received, **StatS** will pass it to [FilterS](FilterS) in order to find all *StatProfiles* matching the *Event*. 

As a result of the selection process we will further get an ordered list of *StatProfiles* which are matching the *Event* and are active at the request time. 

For each of these profiles we will further calculate the metrics it has configured for the *Event* received. If *ThresholdIDs* are not *\*none*, we will include the *Metrics* into special *StatUpdate* events, defined internally, and pass them further to the [ThresholdS](ThresholdS) for processing.

Depending on configuration each *StatQueue* can be backed up regularly and asynchronously to DataDB so it can survive process restarts.

# Parameters

## StatQueueProfile

* _Tenant_: is the tenant on the platform (one can see the tenant as partition ID).
* _ID_: identifier for the StatQueueProfile_, unique within a _Tenant_.
* _FilterIDs_: list of _FilterProfiles_ which should match in order to consider the _StatQueueProfile_ matching the event.
* _ActivationInterval_: the time interval when this profile becomes active. If undefined, the profile is always active. Other options are start time, end time or both.
* _QueueLength_: maximum number of items stored in the queue. Once the _QueueLength_ is reached, new items entering will cause oldest one to be dropped (FIFO mode).
* _TTL_: time duration causing items in the queue to expire and be removed automatically from the queue.
* _Metrics_: list of statistical metrics to build for items within this *StatQueue*. See [bellow](#statqueue-metrics) for possible values here.
* _ThresholdIDs_: list of threshold IDs to check on when new items are updating the queue metrics.
* _Blocker_: do not process further *StatQueues*.
* _Stored_: enable offline backups for this *StatQueue*
* _Weight_: order the *StatQueues* matching the event. Higher value - higher priority.
* _MinItems_: display metrics only if the number of items in the queue is higher than this.

## StatQueue Metrics

Following metrics are implemented:
* _*asr_: [answer-seizure ratio](https://en.wikipedia.org/wiki/Answer-seizure_ratio). Relies on *AnswerTime* field in the *Event*.
* _*acd_:  [average call duration](https://en.wikipedia.org/wiki/Average_call_duration). Uses *AnswerTime* and *Usage* fields in the *Event*.
* _*tcd_: total call duration. Uses *Usage* out of *Event*.
* _*acc_: average call cost. Uses *Cost* field out of *Event*.
* _*tcc_: total call cost. Uses *Cost* field out of *Event*.
* _*pdd_: [post dial delay.](https://www.voip-info.org/pdd/). Uses *PDD* field in the event.
* _*ddc_: distinct destination count will keep the number of unique destinations found in _Events_. Relias on *Destination* field in the *Event*
* _*sum_: generic metric to calculate mathematical sum for a specific field in the *Events*. Format: <_*sum#FieldName_>.
* _*average_: generic metric to calculate the mathematical average of a specific field in the *Events*. Format: <_*average#FieldName_>.
* _*distinct_: generic metric to return the distinct number of appearance of a field name within *Events*. Format: <_*distinct#FieldName_>.

# Use cases

* Aggregate various traffic metrics for traffic transparency.
* Revenue assurance applications.
* Fraud detection by aggregating specific billing metrics during sensitive time intervals (*acc, *tcc, *tcd).
* Building call patterns.
* Building statistical information to train systems capable of artificial intelligence.
* Building quality metrics used in traffic routing.

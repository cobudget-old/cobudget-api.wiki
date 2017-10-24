# The bucket state model at October 2017

## The pre-2017 model


## Notes from a conversation with Juliana

Cobudget bucket types

1. **Ideas**
    1. status - "draft"
2. **Funding**
    1. status - "live"
    2. `live_at` not NULL
3. **Funded**
    1. status - "funded"
    2. `live_at` not NULL
    3. `funded_at` not NULL
4. **Complete**
    1. status - "funded"
    2. `live_at` not NULL
    3. `funded_at` not NULL
    4. `paid_at` not NULL
    5. legacy buckets - might have `archived_at` 
5. **Cancelled**
    1. status - ANY including "refunded", but not "funded" (see #6 if status is funded)
    2. `archived_at` not NULL
   3. might have any of the other `at`s EXCEPT for `paid_at`
6. **Cancelled (previously archived)** - legacy funded buckets that got archived
    1. status - funded
    2. `funded_at`
    3. `archived_at`
    4. *might* have a `live_at`.. seems like that was added later
    5. `paid_at` is NULL
    6. will have contributions associated with it
    7. these buckets can either be *refunded*, which deletes contributions and makes the bucket truly cancelled aka archived OR marked as complete, and moved to the completed section

If someone marks a #6 as refunded, then the status will change to **Cancelled**

If someone marks a #6 as complete, then it gets a `paid_at` and goes to the complete section (will still have an `archived_at`)

So if the status is “funded” and `archived_at` is not NULL, it can be either 4 or 6 - and the way to distinguish between these two is to check if there’s a `paid_at`

State 1 and 5 should not have any contributions connected to the bucket. For the rest there can be contributions.
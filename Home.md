Welcome to the cobudget-api wiki!

A brief description of the current state a bucket can be in:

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
    1. 1. status - ANY including "refunded", but not "funded" (see #6 if status is funded)
    2. `archived_at` not NULL
   3. might have any of the other `at`s EXCEPT for `paid_at`
6. **Cancelled (previously archived)** - legacy funded buckets that got archived
    1. status - funded
    2. `funded_at`
    3. `archived_at`
    4. *might* have a `live_at`.. seems like that was added later
    5. will have contributions associated with it
    6. these buckets can either be *refunded*, which deletes contributions and makes the bucket truly cancelled aka archived OR marked as complete, and moved to the completed section

Currently I'm a bit confused as for the how to decide if a bucket is in state 4,5 or 6
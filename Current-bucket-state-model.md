# The bucket state model at October 2017

The purpose of these changes was to make it clear how much money was needed to be available in the group. To do that it was necessary to add information about whether the money contributed to a bucket was paid out or not.

The changes was done in way that did not require changes to all bucket records in the database.

These are the states a bucket can be in:

* **Idea** - New bucket. Only used for discussion at this point. The target is not fixed yet.
    * `status == 'draft'` 
    * `archived_at` not set.
    * It can transition to **Funding** or **Cancelled**.
    * No contributions should exist.
* **Funding** - People can start contributing to the bucket. The bucket is not yet fully funded and not cancelled.
    * `status == 'live'`
    * `archived_at` not set.
    * It can transition to **Funded** or **Cancelled**.
    * Contributions can exist.
	* `target` is now fixed and can’t be changed.
	* If a `contribution` is added that makes the sum of contribution go over `target`, it will be adjusted down. Thus no buckets should have contributions that are over `target`. This is an invariant.
	* If a contribution is added that makes the sum of contributions equal to `target` the `status` get set to `funded`
* **Funded** - The bucket is fully funded. It’s not completed and it's not cancelled.
    * `status == 'funded'`
    * `paid_at` not set.
    * It can transition to **Completed** or **Cancelled**.
    * Contributions can exist.
    * `archived_at` can be set or not. If `archived_at` is set, it means the bucket was **Archived** in the old state model.
* **Completed** - The bucket is funded and the money has been paid. It's less visible on the group page.
    * `status == 'funded'`
    * `paid_at` is set.
    * There's no transition out of this state.
    * Contributions can exist.
    * `archived_at` can be set or not. If `archived_at` is set, it means the bucket was **Archived** in the old state model.
* **Cancelled** - The bucket is cancelled. It’s not possible to contribute to it. Any previous contributions has been deleted. It’s less visible on the group page.
    * `archived_at` is set.
    * `paid_at` is not set.
    * `(status == 'draft') || (status == 'live') || (status == 'refunded')`
    * There's no transition out of this state. 
    * No contributions should exist.


## The change from the old state model to the new state model

| Old state | New state | Comments |
| --------- | --------- | -------- |
| Idea | Idea |  |
| Funding | Funding |  |
| Funded | Funded | `paid_at` is null at creation, so it stays in the same state |
| Archived | Funded | We're just ignoring `archived_at` since we know it's not cancelled |
| Cancelled | Cancelled | `paid_at` is null. Old **Archived** buckets that get's cancelled set `status = 'refunded'` |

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
# Designing a Deduplication Layer for 500M Events per Day

For this scenario, I would choose a **hybrid approach: lightweight deduplication during streaming ingestion, followed by authoritative deduplication using Delta Lake MERGE before publishing the Silver layer.**

I would not rely exclusively on a `ROW_NUMBER()` view or Spark's streaming watermark.

The reason is simple: duplicates can arrive several days after the original event. We need a durable mechanism that remembers previously processed event IDs, not just a temporary streaming state.

## 1. Understand the Scale First

We are processing:

- 500 million events per day.
- Approximately 5,787 events per second on average.
- Potentially much higher traffic during peak periods.
- Frequent duplicates caused by producer retries, network failures, and upstream reprocessing.
- Late-arriving duplicates that can appear days after the original event.

Our primary objectives are:

1. Each logical event should appear only once in the canonical dataset.
2. Late-arriving duplicates should not create additional records.
3. The pipeline should support retries without generating duplicates.
4. Deduplication should not become a performance bottleneck.
5. We should preserve the original records for auditing and recovery.

One important distinction: **event deduplication is different from keeping the latest version of a record.**

For example:

| event_id | customer_id | amount | event_time |
|---|---|---:|---|
| E101 | C101 | 500 | 09:00 |
| E102 | C102 | 300 | 09:05 |
| E101 | C101 | 500 | 09:00 |
| E103 | C103 | 700 | 09:10 |
| E102 | C102 | 300 | 09:05 |

Here, E101 and E102 are duplicate events.

We want:

| event_id | customer_id | amount | event_time |
|---|---|---:|---|
| E101 | C101 | 500 | 09:00 |
| E102 | C102 | 300 | 09:05 |
| E103 | C103 | 700 | 09:10 |

The challenge is ensuring this remains true even when E101 arrives again three days later.

## 2. Recommended Architecture

For a Databricks and Delta Lake environment, I would design the pipeline like this:

```text
             Event Producers
                    |
                    v
                  Kafka
                    |
                    v
        +----------------------+
        |    Bronze Layer      |
        |                      |
        | Append-only raw data |
        | Preserve duplicates  |
        +----------------------+
                    |
                    v
        +----------------------+
        | Streaming Processing |
        |                      |
        | Validate event_id    |
        | Basic deduplication  |
        | Watermark-based      |
        | filtering            |
        +----------------------+
                    |
                    v
        +----------------------+
        | Staging / Microbatch |
        |                      |
        | ROW_NUMBER           |
        | Remove batch-level   |
        | duplicates           |
        +----------------------+
                    |
                    v
        +----------------------+
        |    Silver Layer      |
        |                      |
        | Delta MERGE          |
        | Durable dedup        |
        | One record/event_id  |
        +----------------------+
                    |
                    v
        +----------------------+
        |     Gold Layer       |
        |                      |
        | Aggregations         |
        | Business analytics   |
        +----------------------+
```

Let's understand why each step exists.

## 3. Bronze Layer: Never Discard the Original Data

I would keep Bronze as an append-only layer.

It should retain both original and duplicate events.

A possible table structure:

```sql
CREATE TABLE bronze.events (
    event_id STRING,
    customer_id STRING,
    amount DECIMAL(18,2),
    event_time TIMESTAMP,
    ingestion_time TIMESTAMP,
    source_system STRING,
    payload_hash STRING
);
```

Notice two different timestamps:

- **event_time:** When the actual business event occurred.
- **ingestion_time:** When our pipeline received the event.

Why do we need both?

Consider this scenario:

| event_id | event_time | ingestion_time |
|---|---|---|
| E101 | Dec 1, 09:00 | Dec 1, 09:01 |
| E101 | Dec 1, 09:00 | Dec 4, 11:30 |

The second record is a duplicate received three days late.

If we only store ingestion time, we lose the original event's temporal context.

Bronze gives us the ability to investigate duplicates, replay data, and correct downstream processing without depending on the original producer.

## 4. Identify Duplicates Correctly

This is one of the most important design decisions.

We need a reliable deduplication key.

My preference would be:

```text
event_id
```

Ideally, the producer generates a globally unique and stable event ID.

For example:

```text
E10001
E10002
E10003
```

When a producer retries an event, it must resend the same event ID.

What happens when the source doesn't provide an event ID?

We can generate a deterministic composite key using business attributes.

For example:

```sql
SELECT
    SHA2(
        CONCAT_WS(
            '|',
            source_system,
            transaction_id,
            customer_id,
            event_type
        ),
        256
    ) AS event_id
FROM bronze.events;
```

However, hashing the entire payload is not always a good solution.

Two legitimate events might have identical payloads but represent different business transactions.

Therefore, the best approach is to establish event identity with the source system rather than relying solely on payload hashing.

I would also maintain a `payload_hash` separately.

Why?

Suppose the same `event_id` arrives with different amounts.

| event_id | amount | payload_hash |
|---|---:|---|
| E101 | 500 | ABC123 |
| E101 | 500 | ABC123 |
| E101 | 700 | XYZ456 |

This is no longer a straightforward duplicate.

It could be an upstream correction, data corruption, or an event ID reuse problem.

We need a defined business rule to resolve it.

## 5. First Level of Deduplication: Streaming Deduplication

During streaming ingestion, we can use Spark Structured Streaming's watermark-based deduplication.

Example using PySpark:

```python
from pyspark.sql.functions import *

deduplicated_stream = (
    spark.readStream
    .table("bronze.events")

    .withWatermark("event_time", "1 hour")

    .dropDuplicatesWithinWatermark(["event_id"])
)
```

What happens here?

Suppose events arrive as follows:

| event_id | event_time | Arrival |
|---|---|---|
| E101 | 09:00 | 09:01 |
| E101 | 09:00 | 09:10 |
| E102 | 09:15 | 09:16 |
| E101 | 09:00 | 12:00 |

The first occurrence of E101 is remembered in the streaming state.

The subsequent occurrence within the watermark retention period is identified as a duplicate.

But eventually, Spark removes old keys from its state store.

This is important.

Once the key is evicted, another occurrence of E101 can pass through the streaming deduplication step.

That is why watermark-based deduplication cannot provide unlimited duplicate protection.

The watermark controls how long Spark retains deduplication state. Databricks documents that `dropDuplicatesWithinWatermark` is intended for duplicates arriving within the configured watermark delay.

### Why Not Use a Seven-Day Watermark?

Because we are processing 500 million events daily.

A seven-day retention period could potentially mean maintaining state for billions of event IDs.

That increases:

- State-store storage requirements.
- Memory and disk pressure.
- Checkpoint size.
- State cleanup overhead.
- Recovery time.

I would select the watermark based on observed duplicate arrival patterns.

For example, suppose 99% of duplicates arrive within 30 minutes. A 30-minute watermark might eliminate most duplicates early.

The remaining duplicates would be handled by our second deduplication layer.

**The key principle: Watermark-based deduplication is an optimization, not our final source of truth.**

## 6. Second Level: ROW_NUMBER Within Each Microbatch

Before writing data to Silver, I would deduplicate the incoming microbatch.

Why?

Suppose a single microbatch contains:

| event_id | amount |
|---|---:|
| E101 | 500 |
| E101 | 500 |
| E102 | 300 |
| E103 | 700 |
| E103 | 700 |

If we directly execute a MERGE, multiple source records might match the same target record.

Databricks explicitly requires preprocessing the source to eliminate ambiguous multiple matches in MERGE operations.

We can use `ROW_NUMBER()`:

```sql
WITH ranked_events AS
(
    SELECT
        *,
        ROW_NUMBER() OVER (
            PARTITION BY event_id
            ORDER BY ingestion_time ASC
        ) AS rn
    FROM staging.events
)

SELECT *
FROM ranked_events
WHERE rn = 1;
```

Output:

| event_id | amount |
|---|---:|
| E101 | 500 |
| E102 | 300 |
| E103 | 700 |

One important detail: the ordering rule must be deterministic.

For immutable events, we could select the earliest valid received record.

For events that support corrections, we should use a source-provided sequence number or version:

```sql
ROW_NUMBER() OVER (
    PARTITION BY event_id
    ORDER BY source_version DESC, ingestion_time DESC
)
```

This ensures we select the authoritative version rather than simply an arbitrary record.

## 7. Third Level: MERGE Into the Silver Layer

This is the most important part of our design.

The Silver table becomes our durable record of previously processed event IDs.

Unlike streaming state, this information is retained in the target table for as long as we retain the corresponding event records.

Consider the following existing Silver data:

| event_id | customer_id | amount |
|---|---|---:|
| E101 | C101 | 500 |
| E102 | C102 | 300 |

Our next microbatch contains:

| event_id | customer_id | amount |
|---|---|---:|
| E102 | C102 | 300 |
| E103 | C103 | 700 |
| E104 | C104 | 900 |

We execute:

```sql
MERGE INTO silver.events AS target

USING staging.deduplicated_events AS source

ON target.event_id = source.event_id

WHEN NOT MATCHED THEN
    INSERT (
        event_id,
        customer_id,
        amount
    )
    VALUES (
        source.event_id,
        source.customer_id,
        source.amount
    );
```

What happens?

| event_id | Result |
|---|---|
| E102 | Already exists — ignored |
| E103 | New event — inserted |
| E104 | New event — inserted |

The final Silver table contains:

| event_id | customer_id | amount |
|---|---|---:|
| E101 | C101 | 500 |
| E102 | C102 | 300 |
| E103 | C103 | 700 |
| E104 | C104 | 900 |

Notice that E102 does not get inserted again.

This is called **sink-based deduplication** because the target table itself remembers which keys have already been processed.

### What If an Existing Event Arrives With a Correction?

Then our MERGE logic needs to distinguish duplicates from legitimate updates.

For example:

```sql
MERGE INTO silver.events AS target

USING staging.deduplicated_events AS source

ON target.event_id = source.event_id

WHEN MATCHED
 AND source.source_version > target.source_version
THEN UPDATE SET *

WHEN NOT MATCHED THEN
    INSERT *;
```

This implements a latest-version-wins strategy.

For immutable events, I would not update an existing record just because another copy arrives.

## 8. How Do We Handle Duplicates Arriving Several Days Later?

This is the most interesting part of the interview question.

Consider this timeline:

### December 1

Original event arrives.

```text
event_id = E101
event_time = December 1
ingestion_time = December 1
```

It passes through our pipeline and gets inserted into Silver.

### December 4

The producer retries the original event.

```text
event_id = E101
event_time = December 1
ingestion_time = December 4
```

Our streaming watermark may have already expired E101 from its state.

Therefore, the duplicate might pass the streaming stage.

However, when it reaches MERGE:

```sql
ON target.event_id = source.event_id
```

The original event is still present in Silver.

Therefore:

```text
E101 already exists
        |
        v
MERGE identifies matching record
        |
        v
WHEN NOT MATCHED condition is false
        |
        v
No insertion
```

The late-arriving duplicate is rejected.

This is exactly why I prefer having the durable MERGE layer.

### An Important Performance Consideration

At 500 million events per day, we cannot casually scan the entire Silver table for every incoming microbatch.

I would optimize the target lookup.

There are two possible situations.

**Situation A: Event date is immutable**

Suppose the same event ID always maps to the same event date.

We can partition the target table by event date and use:

```sql
ON target.event_id = source.event_id
AND target.event_date = source.event_date
```

A duplicate arriving on December 4 still contains the original event date of December 1.

The MERGE can therefore look in the December 1 partition rather than searching the entire table.

This is a useful optimization, provided that `event_date` is guaranteed to be stable for a given event ID.

**Situation B: Event date is not reliable**

Suppose the producer can resend the same event ID with a different event date.

Then adding event date to the matching condition could cause the duplicate to be inserted again.

In that case, I would maintain a separate event identity registry or indexed key-lookup structure keyed by `event_id`.

For very large workloads, this registry could be hash-sharded by event ID, or maintained in a storage system designed for high-volume key lookups.

The important point is that the matching strategy must never compromise correctness for the sake of partition pruning.

## 9. ROW_NUMBER View Versus MERGE: Detailed Comparison

Both methods can remove duplicates, but they solve the problem differently.

### Approach A: ROW_NUMBER in a View

Example:

```sql
CREATE OR REPLACE VIEW silver.deduplicated_events AS

SELECT *
FROM (
    SELECT
        *,
        ROW_NUMBER() OVER (
            PARTITION BY event_id
            ORDER BY ingestion_time ASC
        ) AS rn

    FROM bronze.events
) ranked

WHERE rn = 1;
```

Whenever someone queries the view, the database calculates which record should be retained.

**Advantages**

- Bronze remains untouched.
- No separate write-time deduplication process.
- Late-arriving duplicates are automatically considered when the view is queried.
- Easy to implement and modify.
- Useful for audits and historical reconciliation.

**Disadvantages**

- Window calculations are repeated when the view is queried.
- Large datasets require significant processing.
- Downstream queries can become expensive.
- Deduplication logic is executed repeatedly instead of being performed once and persisted.

For Spark, `ROW_NUMBER()` typically involves a shuffle by `event_id` followed by sorting within the shuffled partitions. It does not require one global sort of the entire dataset, but it still needs to process the relevant input records.

At 500 million events per day, repeatedly applying this operation over the complete historical dataset would be expensive.

### Approach B: MERGE

With MERGE, we maintain a physically deduplicated Silver table.

**Advantages**

- Deduplication happens during ingestion rather than every time someone queries.
- Downstream queries become simpler and faster.
- Late-arriving duplicates can be rejected using previously stored event IDs.
- Supports incremental processing.
- Can handle insert and update logic together.

**Disadvantages**

- MERGE introduces write overhead.
- Matching against historical records can become expensive.
- Poor partitioning or clustering can cause unnecessary file scanning.
- Concurrent writes and transaction conflicts require careful management.
- Source duplicates must be eliminated before MERGE.

### Comparison Table

| Criteria | ROW_NUMBER View | MERGE |
|---|---|---|
| Deduplication | At read time | At write time |
| Storage | No separate deduplicated copy | Maintains canonical table |
| Late duplicates | Automatically considered when queried | Rejected if existing key is found |
| Query performance | Potentially expensive | Generally faster downstream |
| Write performance | Low overhead | Additional write overhead |
| Historical processing | Can process all records | Can process incrementally |
| Operational complexity | Relatively low | Higher |
| Best use case | Auditing and smaller datasets | Large production pipelines |

One more important detail: `ROW_NUMBER()` requires a deterministic tie-breaking rule. If multiple records have the same event ID and ordering timestamp, the selected record is not guaranteed to be the same every time.

## 10. Performance Optimization at 500M Events per Day

Even a correct deduplication strategy can fail if it is not optimized for this volume.

I would focus on the following areas.

### 1. Avoid Unnecessary Full-Table MERGE Scans

Use stable event dates or a separate key registry to locate existing records efficiently.

### 2. Avoid Partitioning by event_id

Event IDs have high cardinality. Creating a partition for every event ID would produce an impractical table layout.

Prefer event-date partitioning where appropriate, combined with clustering on frequently searched keys.

### 3. Process Microbatches

Rather than running MERGE for every individual event, accumulate records into manageable microbatches.

For example:

```text
Kafka
  |
  v
Microbatch 1
  |
  v
Deduplicate batch
  |
  v
MERGE into Silver
  |
  v
Microbatch 2
  |
  v
Deduplicate batch
  |
  v
MERGE into Silver
```

The batch size should be selected according to ingestion latency, throughput, and MERGE performance.

### 4. Control Small Files

Frequent writes can create many small files.

Use appropriate compaction and table-layout maintenance.

For Databricks Delta tables, liquid clustering may be useful for high-cardinality lookup patterns, while low-shuffle MERGE can reduce unnecessary shuffle work during updates.

### 5. Control Concurrent Writes

Ensure that events with the same identity are routed consistently. Where necessary, use deterministic sharding or serialize writes for overlapping key ranges.

Also monitor and handle Delta transaction conflicts.

## 11. What Would I Monitor?

I would establish operational metrics for the deduplication layer.

| Metric | Why monitor it? |
|---|---|
| Total incoming events | Understand pipeline volume |
| Unique event IDs | Measure actual business events |
| Duplicate percentage | Identify upstream issues |
| Late-arriving duplicate count | Understand lateness distribution |
| Conflicting payloads | Identify event ID reuse or incorrect data |
| Watermark state size | Detect streaming-state growth |
| MERGE execution time | Identify performance degradation |
| Rows inserted versus matched | Measure deduplication effectiveness |
| End-to-end processing latency | Monitor SLA compliance |

I would also schedule periodic reconciliation against Bronze to identify any duplicate event IDs that escaped the normal pipeline.

## 12. My Final Recommendation

For this scenario, I would use the following combination:

| Layer | Technique | Responsibility |
|---|---|---|
| Bronze | Append-only ingestion | Preserve original events |
| Streaming | Watermark + dropDuplicatesWithinWatermark | Remove common, recent duplicates |
| Staging | ROW_NUMBER | Eliminate duplicates within each microbatch |
| Silver | Delta MERGE | Enforce durable event-level deduplication |
| Gold | Aggregations | Consume canonical data |
| Reconciliation | Periodic ROW_NUMBER | Detect and repair historical inconsistencies |

The most important design decision is that **the Silver layer must be the authoritative source for determining whether an event has already been processed.**

A watermark alone cannot guarantee deduplication when duplicates arrive days later. A ROW_NUMBER view can identify duplicates, but repeatedly calculating it over hundreds of millions of records is expensive.

MERGE gives us an incremental, persistent approach, provided we optimize how existing event IDs are located.

One final caveat: Delta MERGE is not a substitute for a database-enforced unique constraint. I would also design for retries, concurrent writers, and deterministic key routing so that the target cannot accumulate duplicates under overlapping executions.

## Interview-Ready Answer

If the interviewer asks you to summarize your design in 60–90 seconds, I would answer:

> I would implement a hybrid deduplication strategy using Bronze, Silver, and Gold layers.
>
> First, I would keep Bronze append-only so that we never lose the original events. I would ensure every event has a stable, globally unique event ID.
>
> During streaming ingestion, I would use watermark-based deduplication to remove common duplicates and reduce downstream processing.
>
> Before writing to Silver, I would use ROW_NUMBER within each microbatch to eliminate duplicates present in that batch.
>
> Then I would use Delta MERGE against the Silver table as the authoritative deduplication mechanism. The Silver table maintains previously processed event IDs, so even if a duplicate arrives three days later and has already passed the streaming watermark, MERGE identifies the existing event and prevents another insertion.
>
> For performance, I would optimize the matching strategy using event-date partitioning where the event date is immutable, appropriate clustering, and manageable microbatch sizes.
>
> I would use ROW_NUMBER views primarily for historical reconciliation and auditing rather than repeatedly executing them over the complete dataset.
>
> This gives us scalable, incremental, and durable deduplication while preserving the original data.

**The key takeaway for a Senior Data Engineer interview:** Don't just explain how `ROW_NUMBER()` or `MERGE` removes duplicates. Explain how your design remembers an event across multiple days, how it scales to billions of keys, and how it avoids compromising correctness when optimizing performance.

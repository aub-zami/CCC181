# Week 6 Performance: Indexes and EXPLAIN ANALYZE

Query tested (200,000+ rows in `tickets`):

```sql
EXPLAIN ANALYZE
SELECT id FROM tickets
WHERE service_id = 2 AND status = 'waiting'
ORDER BY created_at, id;
```

## Before (no custom indexes)

```text
                                                     QUERY PLAN
---------------------------------------------------------------------------------------------------------------------
 Sort  (cost=5626.31..5651.20 rows=9955 width=12) (actual time=36.020..36.939 rows=9992 loops=1)
   Sort Key: created_at, id
   Sort Method: quicksort  Memory: 749kB
   ->  Seq Scan on tickets  (cost=0.00..4965.24 rows=9955 width=12) (actual time=0.056..30.008 rows=9992 loops=1)
         Filter: ((service_id = 2) AND ((status)::text = 'waiting'::text))
         Rows Removed by Filter: 190020
 Planning Time: 0.720 ms
 Execution Time: 37.335 ms
(8 rows)
```

## After (`ix_tickets_waiting` partial composite index)

```text
                                                                  QUERY PLAN
-----------------------------------------------------------------------------------------------------------------------------------------------
 Incremental Sort  (cost=0.35..3473.48 rows=10018 width=12) (actual time=0.088..9.603 rows=9992 loops=1)
   Sort Key: created_at, id
   Presorted Key: created_at
   Full-sort Groups: 313  Sort Method: quicksort  Average Memory: 26kB  Peak Memory: 26kB
   ->  Index Scan using ix_tickets_waiting on tickets  (cost=0.29..3022.67 rows=10018 width=12) (actual time=0.068..7.367 rows=9992 loops=1)
         Index Cond: (service_id = 2)
 Planning Time: 0.258 ms
 Execution Time: 10.174 ms
(8 rows)
```

## Comparison

Before adding the index, PostgreSQL ran a `Seq Scan` across the entire `tickets` table, discarding 190,020 non-matching rows before sorting the remaining 9,992 rows in memory (749 kB) for a total execution time of 37.335 ms. After adding the partial composite index `ix_tickets_waiting` on `(service_id, created_at) WHERE status = 'waiting'`, PostgreSQL switched to an `Index Scan` that jumped straight to the waiting tickets for service 2 already ordered by `created_at`. Because the rows arrived presorted on `created_at`, PostgreSQL only needed a lightweight `Incremental Sort` (26 kB peak memory) to break ties by `id`, reducing total execution time to 10.174 ms (~3.7x faster).
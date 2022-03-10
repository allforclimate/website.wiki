
## All time stats

Recorded in this [spreadsheet](https://docs.google.com/spreadsheets/d/18gAdwFXVv8mGYFNPcUT33tmxViBEU_aM1a6rrQ7UFnw/edit#gid=0).

```sql
with hosted_collectives as (
--  SELECT id FROM "Collectives" WHERE "HostCollectiveId" = 73495
  
    SELECT "CollectiveId" as id, max(c.type) as "type", max(c.slug) as "slug", max(m."since") as "hostedSince"
    FROM "Members" m 
    LEFT JOIN "Collectives" c ON c.id = m."CollectiveId"
    WHERE m."MemberCollectiveId" = 73495
      AND m.role='HOST' --364
      AND m."deletedAt" IS NULL --230
	GROUP BY m."CollectiveId" --227
),
total_credits as (
  SELECT '1' as "alltime", 
  count(id) as "credits",
  count(distinct "CollectiveId") as "collectives",
  sum(amount) / 100 as "total credits" FROM "Transactions" t
  WHERE t."CollectiveId" IN (SELECT id from hosted_collectives)
    AND t."deletedAt" IS NULL
    AND t.type = 'CREDIT'
    AND t."HostCollectiveId" = 73495
),
total_debits as (
  SELECT '1' as "alltime", 
  count(id) as "debits",
  count(distinct "CollectiveId") as "collectives",
  sum(amount) / 100 as "total debits" FROM "Transactions" t
  WHERE t."CollectiveId" IN (SELECT id from hosted_collectives)
    AND t."deletedAt" IS NULL
    AND t.type = 'DEBIT'
    AND t."HostCollectiveId" = 73495
),
total_orders as (
	SELECT '1' as "alltime", 
	count(o.id) as "number of donations", count(DISTINCT "FromCollectiveId") as "number of donors", count(DISTINCT "CollectiveId") as "number of collectives", SUM("totalAmount") / 100 as "total orders in EUR"
	FROM "Orders" o 
	LEFT JOIN hosted_collectives hc ON hc.id = o."CollectiveId"
	WHERE "CollectiveId" IN (SELECT id FROM hosted_collectives)
	  AND status = 'PAID'
	  AND o."createdAt" > hc."hostedSince"
	  AND "deletedAt" IS NULL
),
total_expenses as (
	SELECT '1' as "alltime", 
	count(id) as "number of expenses", count(DISTINCT "CollectiveId") as "active collectives", count(DISTINCT "UserId") as "number of activists", SUM(amount) / 100 as "total expenses in EUR"
	FROM "Expenses" e 
	WHERE "CollectiveId" IN (SELECT id FROM hosted_collectives)
	  AND status = 'PAID'
	  AND "deletedAt" IS NULL
),
onboarded_collectives as (
	SELECT '1' as "alltime", 
	count(id)
	FROM "Members" m
	WHERE "MemberCollectiveId" = 73495
	  AND role = 'HOST'
	  AND "deletedAt" IS NULL
)

SELECT * FROM total_credits tc 
  LEFT JOIN total_debits td ON td.alltime = tc.alltime
  LEFT JOIN total_orders o ON tc.alltime = o.alltime
  LEFT JOIN total_expenses te ON tc.alltime = te.alltime
  ;
```

## Yearly stats

Recorded in this [spreadsheet](https://docs.google.com/spreadsheets/d/18gAdwFXVv8mGYFNPcUT33tmxViBEU_aM1a6rrQ7UFnw/edit#gid=0).

```sql
with hosted_collectives as (
--  SELECT id FROM "Collectives" WHERE "HostCollectiveId" = 73495
  
    SELECT "CollectiveId" as id, max(c.type) as "type", max(c.slug) as "slug", max(m."since") as "hostedSince"
    FROM "Members" m 
    LEFT JOIN "Collectives" c ON c.id = m."CollectiveId"
    WHERE m."MemberCollectiveId" = 73495
      AND m.role='HOST' --364
      AND m."deletedAt" IS NULL --230
	GROUP BY m."CollectiveId" --227
),
total_donations as (
	SELECT to_char(date_trunc('week', o."createdAt"), 'YYYY') as "year",
	count(o.id) as "number of donations", count(DISTINCT "FromCollectiveId") as "number of donors", count(DISTINCT "CollectiveId") as "number of collectives", SUM("totalAmount") / 100 as "total received in EUR"
	FROM "Orders" o 
	LEFT JOIN hosted_collectives hc ON hc.id = o."CollectiveId"
	WHERE "CollectiveId" IN (SELECT id FROM hosted_collectives)
	  AND o.status = 'PAID'
	  AND o."deletedAt" IS NULL
	  AND o."createdAt" > hc."hostedSince"
	GROUP BY year
	ORDER BY year DESC
),
total_expenses as (
	SELECT to_char(date_trunc('week', e."createdAt"), 'YYYY') as "year",
	count(e.id) as "number of expenses", count(DISTINCT "CollectiveId") as "active collectives", count(DISTINCT "UserId") as "number of activists", SUM(amount) / 100 as "total paid out in EUR"
	FROM "Expenses" e 
	LEFT JOIN hosted_collectives hc ON hc.id = e."CollectiveId"
	WHERE "CollectiveId" IN (SELECT id FROM hosted_collectives)
	  AND e.status = 'PAID'
	  AND e."deletedAt" IS NULL
	  AND e."createdAt" > hc."hostedSince"
	GROUP BY year
	ORDER BY year DESC
),
onboarded_collectives as (
	SELECT to_char(date_trunc('week', m."createdAt"), 'YYYY') as "year",
	count(id)
	FROM "Members" m
	WHERE "MemberCollectiveId" = 73495
	  AND role = 'HOST'
	GROUP BY year
	ORDER BY year DESC
)

SELECT * FROM total_donations td LEFT JOIN total_expenses te
ON td.year = te.year
```

## Monthly stats

Recorded in this [spreadsheet](https://docs.google.com/spreadsheets/d/18gAdwFXVv8mGYFNPcUT33tmxViBEU_aM1a6rrQ7UFnw/edit#gid=0).

```sql
with hosted_collectives as (
--  SELECT id FROM "Collectives" WHERE "HostCollectiveId" = 73495
  
    SELECT "CollectiveId" as id, max(c.type) as "type", max(c.slug) as "slug", max(m."since") as "hostedSince"
    FROM "Members" m 
    LEFT JOIN "Collectives" c ON c.id = m."CollectiveId"
    WHERE m."MemberCollectiveId" = 73495
      AND m.role='HOST'
      AND m."deletedAt" IS NULL
    GROUP BY m."CollectiveId"
),
total_donations as (
	SELECT to_char(date_trunc('week', o."createdAt"), 'YYYY-mm') as "month"
	, count(id) as "number of donations", count(DISTINCT "FromCollectiveId") as "number of donors", count(DISTINCT "CollectiveId") as "number of collectives", SUM("totalAmount") / 100 as "total received in EUR"
	FROM "Orders" o 
	WHERE "CollectiveId" IN (SELECT id FROM hosted_collectives)
	  AND status = 'PAID'
	  AND "deletedAt" IS NULL
	GROUP BY month
	ORDER BY month DESC
),
total_expenses as (
	SELECT to_char(date_trunc('week', e."createdAt"), 'YYYY-mm') as "month"
	, count(id) as "number of expenses", count(DISTINCT "CollectiveId") as "active collectives", count(DISTINCT "UserId") as "number of activists", SUM(amount) / 100 as "total paid out in EUR"
	FROM "Expenses" e 
	WHERE "CollectiveId" IN (SELECT id FROM hosted_collectives)
	  AND status = 'PAID'
	  AND "deletedAt" IS NULL
	GROUP BY month
	ORDER BY month DESC
),
onboarded_collectives as (
	SELECT to_char(date_trunc('week', m."createdAt"), 'YYYY-mm') as "month", count(id)
	FROM "Members" m
	WHERE "MemberCollectiveId" = 73495
	  AND role = 'HOST'
	  AND "deletedAt" IS NULL
	GROUP BY month
	ORDER BY month DESC
)

SELECT * FROM total_donations td LEFT JOIN total_expenses te
ON td.month = te.month
```
# PulsePay DBMS Extension Report

## Scope
This document extends the existing PulsePay banking system design without changing the core stack. The architecture remains:

- Frontend: React
- Backend: Node.js with Express
- ORM: Prisma
- Database: PostgreSQL

The focus is on DBMS concepts for a course report: ER modeling, normalization, SQL showcase, XML integration, OQL mapping, deadlock documentation, indexing, and PostgreSQL triggers/stored procedures. It also includes admin access and analytics notes so the report matches the project goals.

## 0. System Goal
PulsePay is a digital money transfer system that supports:

- user registration and login
- account creation and balance management
- money transfers between users
- transaction history
- admin login for monitoring all transactions
- analytics dashboards for basic visualizations
- ACID-compliant updates with rollback on failure
- deadlock handling with retry and ordered locking

---

## 1. ER Diagram and Schema Design

### 1.1 ER Model
The core entities are:

- User
- Account
- Transaction
- Admin
- Log

### 1.2 ER Relationships

- A User can own one or more Accounts.
- An Account can participate in many Transactions.
- A Transaction has a sender account and a receiver account.
- An Admin can view and audit all Transactions.
- A Log entry records important system events such as transfer success, failure, rollback, retry, and deadlock handling.

### 1.3 Mermaid ER Diagram

```mermaid
erDiagram
    USER ||--o{ ACCOUNT : owns
    ACCOUNT ||--o{ TRANSACTION : sends
    ACCOUNT ||--o{ TRANSACTION : receives
    ADMIN ||--o{ LOG : reviews
    TRANSACTION ||--o{ LOG : produces

    USER {
        string id PK
        string fullName
        string email UK
        string passwordHash
        string role
        datetime createdAt
    }

    ACCOUNT {
        string id PK
        string userId FK
        string accountNumber UK
        decimal balance
        string currency
        string status
        datetime createdAt
    }

    TRANSACTION {
        string id PK
        string senderAccountId FK
        string receiverAccountId FK
        decimal amount
        string status
        string reference
        datetime createdAt
        datetime updatedAt
    }

    ADMIN {
        string id PK
        string email UK
        string passwordHash
        string displayName
        datetime createdAt
    }

    LOG {
        string id PK
        string transactionId FK
        string adminId FK
        string actionType
        string message
        datetime createdAt
    }
```

### 1.4 Relational Schema
Below is a normalized relational schema that matches the ER model.

#### USER
- id (PK)
- full_name
- email (UNIQUE)
- password_hash
- role
- created_at

#### ACCOUNT
- id (PK)
- user_id (FK -> USER.id)
- account_number (UNIQUE)
- balance
- currency
- status
- created_at

#### TRANSACTION
- id (PK)
- sender_account_id (FK -> ACCOUNT.id)
- receiver_account_id (FK -> ACCOUNT.id)
- amount
- status
- reference
- created_at
- updated_at

#### ADMIN
- id (PK)
- email (UNIQUE)
- password_hash
- display_name
- created_at

#### LOG
- id (PK)
- transaction_id (FK -> TRANSACTION.id, nullable if system-wide log)
- admin_id (FK -> ADMIN.id, nullable if automated system log)
- action_type
- message
- created_at

### 1.5 3NF Justification
The schema is in Third Normal Form because:

- 1NF: each column stores atomic values.
- 2NF: every non-key attribute depends on the whole primary key, not a part of it.
- 3NF: non-key attributes depend only on the key and not on other non-key attributes.

Examples:

- User email is stored only in USER, not repeated in ACCOUNT or TRANSACTION.
- Account balance is stored only in ACCOUNT.
- Transaction status is stored only in TRANSACTION.
- Admin audit data is separated into ADMIN and LOG.

This reduces redundancy and prevents update anomalies.

### 1.6 Prisma Mapping Note
The schema maps naturally to Prisma models:

- `User`
- `Account`
- `Transaction`
- `Admin`
- `Log`

Prisma relations represent foreign keys directly, so the ER design stays compatible with the current ORM-based implementation.

---

## 2. SQL Query Showcase

The following SQL examples are suitable for banking operations and DBMS viva demonstrations.

### 2.1 SELECT with Conditions
Find successful high-value transactions in the last 30 days:

```sql
SELECT id, sender_account_id, receiver_account_id, amount, status, created_at
FROM transactions
WHERE status = 'SUCCESS'
  AND amount >= 10000
  AND created_at >= NOW() - INTERVAL '30 days'
ORDER BY created_at DESC;
```

Find accounts with low balances:

```sql
SELECT id, user_id, account_number, balance
FROM accounts
WHERE balance < 5000
ORDER BY balance ASC;
```

### 2.2 JOIN Queries
Show user name with each account and balance:

```sql
SELECT u.full_name, u.email, a.account_number, a.balance, a.currency
FROM accounts a
JOIN users u ON a.user_id = u.id
ORDER BY u.full_name;
```

Show full transaction details with sender and receiver owners:

```sql
SELECT
  t.id,
  t.amount,
  t.status,
  t.created_at,
  su.full_name AS sender_name,
  ru.full_name AS receiver_name,
  sa.account_number AS sender_account,
  ra.account_number AS receiver_account
FROM transactions t
JOIN accounts sa ON t.sender_account_id = sa.id
JOIN users su ON sa.user_id = su.id
JOIN accounts ra ON t.receiver_account_id = ra.id
JOIN users ru ON ra.user_id = ru.id
ORDER BY t.created_at DESC;
```

### 2.3 GROUP BY and Aggregation
Transaction count and total amount by status:

```sql
SELECT status, COUNT(*) AS total_transactions, SUM(amount) AS total_amount
FROM transactions
GROUP BY status
ORDER BY total_amount DESC;
```

Daily transaction volume:

```sql
SELECT DATE(created_at) AS transaction_date, COUNT(*) AS tx_count, SUM(amount) AS daily_volume
FROM transactions
GROUP BY DATE(created_at)
ORDER BY transaction_date DESC;
```

Top users by transfer volume:

```sql
SELECT u.id, u.full_name, SUM(t.amount) AS total_sent
FROM transactions t
JOIN accounts a ON t.sender_account_id = a.id
JOIN users u ON a.user_id = u.id
WHERE t.status = 'SUCCESS'
GROUP BY u.id, u.full_name
ORDER BY total_sent DESC
LIMIT 10;
```

### 2.4 Nested Queries
Users who have sent at least one transaction above 50000:

```sql
SELECT id, full_name, email
FROM users
WHERE id IN (
    SELECT a.user_id
  FROM transactions t
  JOIN accounts a ON t.sender_account_id = a.id
    WHERE t.amount > 50000
      AND t.status = 'SUCCESS'
);
```

Accounts with above-average balance:

```sql
SELECT id, account_number, balance
FROM accounts
WHERE balance > (
  SELECT AVG(balance) FROM accounts
);
```

Transactions above the global average transfer amount:

```sql
SELECT id, amount, status, created_at
FROM transactions
WHERE amount > (
    SELECT AVG(amount)
  FROM transactions
    WHERE status = 'SUCCESS'
);
```

### 2.5 Admin Analytics Queries
These are useful for the admin dashboard.

Failed transactions in the last 7 days:

```sql
SELECT id, amount, reference, created_at
FROM transactions
WHERE status = 'FAILED'
  AND created_at >= NOW() - INTERVAL '7 days'
ORDER BY created_at DESC;
```

Transactions per day for charting:

```sql
SELECT DATE(created_at) AS day, COUNT(*) AS total
FROM transactions
GROUP BY DATE(created_at)
ORDER BY day;
```

---

## 3. XML Data Integration

### 3.1 Feature Goal
Export transaction data into XML for reporting, archival, and DBMS demonstration purposes. This can be implemented as a backend endpoint in Express that queries PostgreSQL through Prisma and serializes the result to XML.

### 3.2 Sample XML Structure

```xml
<transactions exportedAt="2026-04-18T12:00:00Z">
  <transaction id="tx_001">
    <senderAccount>ACC1001</senderAccount>
    <receiverAccount>ACC1002</receiverAccount>
    <amount>25000</amount>
    <currency>INR</currency>
    <status>SUCCESS</status>
    <createdAt>2026-04-18T10:20:00Z</createdAt>
    <reference>PAY-001</reference>
  </transaction>
  <transaction id="tx_002">
    <senderAccount>ACC1003</senderAccount>
    <receiverAccount>ACC1004</receiverAccount>
    <amount>1500</amount>
    <currency>INR</currency>
    <status>FAILED</status>
    <createdAt>2026-04-18T10:30:00Z</createdAt>
    <reference>PAY-002</reference>
  </transaction>
</transactions>
```

### 3.3 Express + Prisma XML Export Example

```ts
import { Builder } from 'xml2js';

app.get('/admin/transactions/export/xml', async (req, res) => {
  const transactions = await prisma.transaction.findMany({
    include: {
      senderAccount: true,
      receiverAccount: true,
    },
    orderBy: { createdAt: 'desc' },
  });

  const xmlObj = {
    transactions: {
      $: { exportedAt: new Date().toISOString() },
      transaction: transactions.map((t) => ({
        $: { id: t.id },
        senderAccount: t.senderAccount.accountNumber,
        receiverAccount: t.receiverAccount.accountNumber,
        amount: t.amount.toString(),
        currency: t.senderAccount.currency,
        status: t.status,
        createdAt: t.createdAt.toISOString(),
        reference: t.reference,
      })),
    },
  };

  const builder = new Builder();
  const xml = builder.buildObject(xmlObj);
  res.setHeader('Content-Type', 'application/xml');
  res.send(xml);
});
```

### 3.4 XPath Examples
Filter high-value transactions:

```xpath
/transactions/transaction[number(amount) >= 10000]
```

Retrieve failed transactions:

```xpath
/transactions/transaction[status = 'FAILED']
```

### 3.5 XQuery Examples
High-value transactions:

```xquery
for $t in doc('transactions.xml')/transactions/transaction
where xs:decimal($t/amount) >= 10000
return $t
```

Failed transactions:

```xquery
for $t in doc('transactions.xml')/transactions/transaction
where $t/status = 'FAILED'
return $t
```

### 3.6 Integration Explanation
XML export does not replace PostgreSQL. It is a read-only representation generated from relational data. In the app, the admin panel can call the export endpoint when the user clicks "Download XML". This demonstrates data transformation without changing the database model.

---

## 4. OQL Mapping

### 4.1 Conceptual Mapping
OQL is traditionally used in object-oriented databases, but the idea maps well to Prisma because Prisma exposes structured objects.

Mapping:

- User -> object with fields like name, email, accounts
- Account -> object with balance and related transactions
- Transaction -> object with senderAccount and receiverAccount references
- Admin -> object with permissions and audit access
- Log -> object describing system events

### 4.2 OQL-Style Query Examples
All successful transactions above 10000:

```sql
SELECT t
FROM Transaction t
WHERE t.status = 'SUCCESS' AND t.amount >= 10000
```

All accounts belonging to a user:

```sql
SELECT a
FROM Account a
WHERE a.user.id = :userId
```

Transaction with sender and receiver details:

```sql
SELECT t.senderAccount.accountNumber, t.receiverAccount.accountNumber, t.amount
FROM transactions t
WHERE t.createdAt > :startDate
```

### 4.3 Viva Explanation
You can explain OQL as follows:

- SQL works on tables.
- OQL works on objects and object relationships.
- Prisma behaves like an object mapper, so the app logic can be described using object-style queries even though the actual storage is relational.

---

## 5. Deadlock Scenario Documentation

### 5.1 Scenario
Two users try to transfer money at the same time:

- User A sends money to User B.
- At the same time, User B sends money to User A.

### 5.2 How Deadlock Occurs
Assume the transfer logic locks sender first, then receiver.

1. Transaction T1 starts for A -> B.
2. T1 locks Account A.
3. Transaction T2 starts for B -> A.
4. T2 locks Account B.
5. T1 now tries to lock Account B, but B is already locked by T2.
6. T2 now tries to lock Account A, but A is already locked by T1.
7. Both transactions wait forever unless the DBMS detects the cycle.

This is a classic circular wait deadlock.

### 5.3 Resolution Strategy
The system should use one or more of these techniques:

- lock accounts in a deterministic order, such as ascending account id
- use a transaction timeout
- retry failed transactions after rollback
- let PostgreSQL deadlock detection abort one transaction

### 5.4 Ordered Locking Fix
Always lock the smaller account id first:

```ts
const [firstId, secondId] = [senderAccountId, receiverAccountId].sort();
```

This prevents circular wait because every transfer acquires locks in the same order.

### 5.5 Retry and Rollback Mechanism
If PostgreSQL raises a deadlock or serialization error:

1. rollback the transaction
2. log the failure
3. wait briefly
4. retry the transfer a limited number of times

Example retry idea:

```ts
for (let attempt = 1; attempt <= 3; attempt++) {
  try {
    await prisma.$transaction(async (tx) => {
      // ordered locking and balance update here
    });
    break;
  } catch (error) {
    if (attempt === 3) throw error;
  }
}
```

### 5.6 Viva Explanation
A deadlock happens when two transactions wait on each other’s locks. Our fix is to keep lock ordering consistent and use rollback plus retry so the system remains correct and available.

---

## 6. Indexing and Optimization

### 6.1 Recommended Indexes
These indexes improve lookup speed in transaction-heavy banking workflows.

```sql
CREATE INDEX idx_account_user_id ON account(user_id);
CREATE INDEX idx_account_account_number ON account(account_number);
CREATE INDEX idx_transaction_sender_account_id ON transaction(sender_account_id);
CREATE INDEX idx_transaction_receiver_account_id ON transaction(receiver_account_id);
CREATE INDEX idx_transaction_status_created_at ON transaction(status, created_at DESC);
CREATE INDEX idx_transaction_reference ON transaction(reference);
CREATE INDEX idx_log_transaction_id ON log(transaction_id);
CREATE INDEX idx_log_admin_id ON log(admin_id);
```

### 6.2 Why Indexing Helps
Indexing improves performance by reducing full table scans.

- user_id index speeds up account lookup per user
- account_number index speeds up account validation
- transaction indexes accelerate transfer history and admin filtering
- composite status and created_at index improves dashboard queries and report generation

### 6.3 Viva Explanation
Indexes are like shortcuts for the database. They make reads faster, especially for frequent queries such as transaction history, admin reports, and account lookups. The tradeoff is slightly slower inserts and updates because the index must also be maintained.

---

## 7. Triggers and Stored Procedures

### 7.1 Trigger: Automatic Transaction Logging
This trigger inserts a log entry whenever a transaction row is created.

```sql
CREATE OR REPLACE FUNCTION log_transaction_insert()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
  INSERT INTO logs (transaction_id, action_type, message, created_at)
  VALUES (
    NEW.id,
    'TRANSACTION_CREATED',
    'Transaction inserted into transaction table',
    NOW()
  );
  RETURN NEW;
END;
$$;

CREATE TRIGGER trg_log_transaction_insert
AFTER INSERT ON transactions
FOR EACH ROW
EXECUTE FUNCTION log_transaction_insert();
```

### 7.2 Stored Procedure: Safe Money Transfer
This PostgreSQL procedure performs a transfer with checks and atomicity.

```sql
CREATE OR REPLACE FUNCTION transfer_money(
  p_sender_account_id UUID,
  p_receiver_account_id UUID,
  p_amount NUMERIC,
  p_reference TEXT
)
RETURNS VOID
LANGUAGE plpgsql
AS $$
DECLARE
  sender_balance NUMERIC;
BEGIN
  IF p_amount <= 0 THEN
    RAISE EXCEPTION 'Transfer amount must be positive';
  END IF;

  IF p_sender_account_id = p_receiver_account_id THEN
    RAISE EXCEPTION 'Sender and receiver cannot be the same';
  END IF;

  IF p_sender_account_id < p_receiver_account_id THEN
    PERFORM 1 FROM accounts WHERE id = p_sender_account_id FOR UPDATE;
    PERFORM 1 FROM accounts WHERE id = p_receiver_account_id FOR UPDATE;
  ELSE
    PERFORM 1 FROM accounts WHERE id = p_receiver_account_id FOR UPDATE;
    PERFORM 1 FROM accounts WHERE id = p_sender_account_id FOR UPDATE;
  END IF;

  SELECT balance INTO sender_balance
  FROM accounts
  WHERE id = p_sender_account_id;

  IF sender_balance < p_amount THEN
    RAISE EXCEPTION 'Insufficient balance';
  END IF;

  UPDATE accounts
  SET balance = balance - p_amount
  WHERE id = p_sender_account_id;

  UPDATE accounts
  SET balance = balance + p_amount
  WHERE id = p_receiver_account_id;

  INSERT INTO transactions (id, sender_account_id, receiver_account_id, amount, status, reference, created_at, updated_at)
  VALUES (gen_random_uuid(), p_sender_account_id, p_receiver_account_id, p_amount, 'SUCCESS', p_reference, NOW(), NOW());
END;
$$;
```

### 7.3 Practical Note for Prisma
If your current app already handles transfers in Node.js with Prisma transactions, keep that implementation. The stored procedure is best used as a DBMS demonstration or an optional alternative path for safer database-side transfer execution.

If you use `gen_random_uuid()` in PostgreSQL, enable the `pgcrypto` extension first.

### 7.4 Viva Explanation
A trigger automates logging. A stored procedure encapsulates a safe multi-step transfer. Both strengthen consistency and show DBMS-level logic beyond ordinary CRUD.

---

## 8. Admin Login and Visualization Extension

### 8.1 Admin Role Design
Use role-based access control:

- user: standard transfer and account actions
- admin: full transaction visibility and analytics

The admin should be able to:

- view all transactions
- filter by status, amount, and date
- inspect failed or suspicious transfers
- export transaction data to XML
- view charts for daily volume, success rate, and high-value transfers

### 8.2 Suggested Admin API Endpoints

- GET /admin/transactions
- GET /admin/transactions/export/xml
- GET /admin/analytics/summary
- GET /admin/analytics/daily-volume
- GET /admin/analytics/failure-rate

### 8.3 Suggested React Views

- AdminLoginPage
- AdminDashboard
- TransactionsTable
- TransactionFilters
- AnalyticsCards
- ChartsSection

### 8.4 Suggested Chart Data
Basic visualizations that work well in a DBMS project:

- bar chart: transactions per day
- pie chart: success vs failed transactions
- line chart: transfer volume over time
- table: top 10 high-value transactions

### 8.5 Viva Explanation
The admin panel demonstrates data retrieval, aggregation, and reporting. It shows that the system is not only a payment app but also a transactional database application with monitoring and analytics.

---

## 9. Short Viva Notes by Topic

### 9.1 ER and Schema
The ER model organizes banking data into users, accounts, transactions, admins, and logs. The schema is normalized to reduce duplication and protect consistency.

### 9.2 SQL Queries
The SQL examples show how the database supports filtering, joins, aggregation, and nested queries for realistic banking reporting.

### 9.3 XML Integration
XML export is a read-only reporting feature. It converts relational transaction data into a structured format for interchange and documentation.

### 9.4 OQL Mapping
OQL is object-oriented in style. Prisma already exposes object-like relations, so its data access pattern is easy to explain using OQL concepts.

### 9.5 Deadlock Handling
Deadlocks occur when two transactions wait on each other’s locks. Ordered locking, rollback, and retry prevent permanent blocking.

### 9.6 Indexing
Indexes improve lookup speed for accounts, users, and transaction reports. They are important in banking systems because reads and filters are frequent.

### 9.7 Triggers and Procedures
Triggers automatically run on events. Stored procedures encapsulate complex business rules inside the database to improve consistency.

### 9.8 Admin Dashboard
The admin panel provides full visibility into transactions and summarizes the system through charts and reports.

---

## 10. Implementation Steps Summary

1. Keep the existing Prisma schema and add any missing relations or indexes.
2. Add admin-only backend routes for listing and exporting transactions.
3. Add XML export from the backend using transaction query results.
4. Add dashboard charts in React using analytics endpoints.
5. Keep transfer logic inside Prisma transactions or a PostgreSQL procedure.
6. Add ordered locking and retry logic to handle deadlocks.
7. Add database logs through a trigger or application-level logging.
8. Use the SQL examples and viva notes directly in the report.

---

## 11. Suggested Conclusion for the Report
PulsePay demonstrates a full banking workflow backed by PostgreSQL and Prisma. The design highlights DBMS principles such as normalization, ACID transactions, deadlock handling, indexing, triggers, stored procedures, and structured data export. The admin analytics layer further shows how transactional systems can also support reporting and decision-making.

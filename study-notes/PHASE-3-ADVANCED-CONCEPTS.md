# 📚 Phase 3: Advanced Concepts (Weeks 9-12)
## Senior Architect's Study Notes with Practical Wisdom

---

# Week 9: Database Scaling - Sharding & Replication

## 🗄️ When One Database Isn't Enough

**Analogy**: Your database is like a library. When it grows too large:
- **Replication** = Multiple copies of the same library (faster reads)
- **Sharding** = Split library into multiple buildings by topic (more capacity)

**Practical Wisdom**:
> "I've seen companies burn millions trying to scale a single database. Here's the truth: vertical scaling buys you time, but eventually you MUST distribute. Plan for it early, execute it late. Premature sharding is expensive, but emergency sharding is catastrophic."

---

## 📖 Topic 1: Database Replication

### The Single Database Problem

**Real Story: The 3 AM Wakeup Call**

My second year as an architect:
```
3:17 AM: Phone rings
Alert: "Database CPU at 100%!"
Site: Slow, timing out
Cause: Sudden spike in traffic (viral post)

Single database handling:
- 10,000 writes/second (user posts, likes, comments)
- 50,000 reads/second (viewing content)

Problem: Can't scale reads independently from writes
Result: Entire site slow, even for readers
```

**Solution: Replication**

### Master-Slave Replication

**Architecture**:
```
    [Master] (Writes)
       ↓ Replicate
    ┌──┼──┬──┐
   [R] [R] [R] (Reads)
   
Writes → Master
Reads  → Slaves (any one)
```

**Benefits**:
- ✓ Scale reads horizontally (add more replicas)
- ✓ High availability (if slave dies, others serve)
- ✓ Read-heavy workload optimization
- ✓ Backup and analytics on replicas

**Implementation**:
```python
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker

# Master database (writes)
master_engine = create_engine('postgresql://master:5432/db')

# Read replicas
replica1_engine = create_engine('postgresql://replica1:5432/db')
replica2_engine = create_engine('postgresql://replica2:5432/db')

# Router
class DatabaseRouter:
    def get_session(self, operation='read'):
        if operation == 'write':
            return sessionmaker(bind=master_engine)()
        else:
            # Random read replica
            engine = random.choice([replica1_engine, replica2_engine])
            return sessionmaker(bind=engine)()

# Usage
router = DatabaseRouter()

# Write operations
session = router.get_session('write')
session.add(User(name="John"))
session.commit()

# Read operations (from replicas)
session = router.get_session('read')
users = session.query(User).all()
```

**Pros**:
- ✓ Simple to set up
- ✓ Read scalability
- ✓ Clear write path (only master)

**Cons**:
- ✗ Single point of failure (master)
- ✗ Writes don't scale (single master)
- ✗ Replication lag (eventual consistency)

### Replication Lag: The Silent Killer

**The Problem**:
```
Time    Master          Replica
10:00   Write: User A posts photo
10:00   Photo ID: 123
10:01                   Replicated (1 second lag)
10:00   Redirect: "View your photo #123"
10:00                   Read: Photo #123 not found! ✗

User sees: "Photo not found" for 1 second
```

**Real Story: The Facebook Bug**

```
User updates profile picture
→ Write to master (success)
→ Redirect to profile page
→ Read from replica (lag!)
→ Old picture shows for 2-3 seconds

User complaint: "I changed my picture 3 times, it's not working!"
Actually: All 3 saved, but lag made it seem broken
```

**Solutions**:

**1. Read-Your-Writes Consistency**
```python
def update_profile(user_id, data):
    # Write to master
    master_session.execute(
        "UPDATE users SET ... WHERE id = ?", user_id
    )
    master_session.commit()
    
    # Read from master for this user's next request(s)
    cache.set(f"read_from_master:{user_id}", "1", ex=5)  # 5 seconds

def get_profile(user_id):
    # Check if should read from master
    if cache.get(f"read_from_master:{user_id}"):
        return master_session.query(User).filter_by(id=user_id).first()
    else:
        return replica_session.query(User).filter_by(id=user_id).first()
```

**2. Synchronous Replication** (Slow but Consistent)
```
Master waits for replica to acknowledge before returning
→ Slower writes
→ No replication lag
→ Use for critical data (payments, orders)
```

**3. Asynchronous Replication** (Fast but Laggy)
```
Master doesn't wait for replica
→ Fast writes
→ Replication lag possible
→ Use for non-critical data (likes, views)
```

**Practical Wisdom**:
> "At Instagram, we accept 1-2 second replication lag for likes and comments. But for followers, we use synchronous replication. Missing a like is annoying, but showing wrong follower count is a bug. Know which data needs consistency!"

### Master-Master Replication

**Architecture**:
```
[Master 1] ←→ [Master 2]
   Both accept writes
   Replicate to each other
```

**Benefits**:
- ✓ No single point of failure
- ✓ Write load distributed
- ✓ High availability

**Challenges**:
- ✗ Conflict resolution (both update same row)
- ✗ Complexity
- ✗ Potential inconsistency

**The Conflict Problem**:
```
Time    Master 1                Master 2
10:00   User A: SET balance=100  
10:00                           User A: SET balance=200
10:01   Replicate →
10:01                           ← Replicate

Result: Master 1 shows 200, Master 2 shows 100
WHO'S RIGHT?! 😱
```

**Conflict Resolution Strategies**:

**1. Last Write Wins** (Timestamp-based)
```sql
UPDATE users 
SET balance = 200, updated_at = '2024-01-01 10:00:01'
WHERE id = 1

UPDATE users 
SET balance = 100, updated_at = '2024-01-01 10:00:00'
WHERE id = 1

Keep newer: balance = 200
```

**2. Application-Level Resolution**
```python
# Both writes stored with versions
version_1: balance = 100 (Master 1)
version_2: balance = 200 (Master 2)

# Application decides
if business_logic_prefers(version_2):
    final_balance = 200
```

**3. Avoid Conflicts** (Best!)
```
Route related data to same master:
- User A's data → Always Master 1
- User B's data → Always Master 2

No conflicts possible!
```

**Real Example: MySQL Group Replication**
```
Used by: Booking.com, Alibaba
Strategy: 
- Group of servers, any can accept writes
- Consensus protocol for conflict resolution
- Automatic failover

Trade-off: Slower writes, but high availability
```

**Practical Wisdom**:
> "I've implemented master-master once. Never again. The operational complexity isn't worth it for most cases. Use master-slave + automatic failover instead. When master dies, promote slave to master. Much simpler!"

### Credible Sources:
- **"MySQL High Availability"** - Charles Bell et al.
- **"PostgreSQL Replication"** - Hans-Jürgen Schönig
- **Percona Blog**: "MySQL Replication Best Practices"
- **PostgreSQL Docs**: https://www.postgresql.org/docs/current/high-availability.html

---

## 🔪 Topic 2: Database Sharding (Partitioning)

### When Replication Isn't Enough

**The Limits of Replication**:
```
Replication solves: Read scaling
Doesn't solve:
- Write scaling (still single master)
- Storage limits (each replica has full dataset)
- Single machine capacity

Instagram in 2012:
- 100 million users
- 1 TB database
- 10,000 writes/second
- Single MySQL couldn't handle it

Solution: Sharding!
```

### What is Sharding?

**Analogy**: Phone book split into multiple volumes (A-F, G-M, N-S, T-Z)

**Architecture**:
```
Application
    ↓
[Shard Router]
    ├─> Shard 1 (Users 0-24M)
    ├─> Shard 2 (Users 25M-49M)
    ├─> Shard 3 (Users 50M-74M)
    └─> Shard 4 (Users 75M-99M)
```

**Each shard**:
- Independent database
- Subset of data
- Can be replicated (shard + replicas)

**Benefits**:
- ✓ Write scaling (distribute across shards)
- ✓ Storage scaling (each shard smaller)
- ✓ Fault isolation (one shard down, others work)

**Challenges**:
- ✗ Cross-shard queries expensive
- ✗ Resharding painful
- ✗ Application complexity

### Sharding Strategies

#### **1. Range-Based Sharding**

**By Primary Key**:
```python
def get_shard(user_id):
    if user_id < 25000000:
        return shard_1
    elif user_id < 50000000:
        return shard_2
    elif user_id < 75000000:
        return shard_3
    else:
        return shard_4
```

**Pros**:
- ✓ Simple logic
- ✓ Range queries efficient
- ✓ Easy to split/merge

**Cons**:
- ✗ Hot spots (new users all on last shard)
- ✗ Uneven distribution

**Real Story: The Hot Shard**

```
E-commerce, Black Friday:
- Shard by order_id (sequential)
- New orders all go to Shard 4 (current range)
- Shard 4: 10,000 writes/sec (overloaded!)
- Shard 1-3: 10 writes/sec (idle)

Result: Sharding didn't help! All writes on one shard
```

#### **2. Hash-Based Sharding**

**Hash Function**:
```python
def get_shard(user_id):
    shard_num = hash(user_id) % NUM_SHARDS
    return shards[shard_num]

# Examples:
hash(123) % 4 = 3 → Shard 3
hash(456) % 4 = 0 → Shard 0
hash(789) % 4 = 1 → Shard 1
```

**Pros**:
- ✓ Even distribution
- ✓ No hot spots
- ✓ Predictable

**Cons**:
- ✗ Range queries impossible (user 100-200 = all shards)
- ✗ Resharding expensive (change % NUM_SHARDS)

**The Resharding Nightmare**:
```
Before: 4 shards (% 4)
hash(123) % 4 = 3 → Shard 3

Add 1 shard: 5 shards (% 5)
hash(123) % 5 = 3 → Shard 3 (lucky!)
hash(456) % 4 = 0 → Shard 0
hash(456) % 5 = 1 → Shard 1 (moved!)

Result: 80% of data needs to move! 😱
Migration takes days, high risk
```

**Solution: Consistent Hashing** (Week 5 caching)
```python
# Use same consistent hashing from CDN
# Only ~20% data moves when adding shard
```

#### **3. Geographic Sharding**

**By Location**:
```python
def get_shard(user_id):
    user_country = get_user_country(user_id)
    
    if user_country in ['US', 'CA', 'MX']:
        return us_shard
    elif user_country in ['UK', 'DE', 'FR']:
        return eu_shard
    elif user_country in ['JP', 'KR', 'CN']:
        return asia_shard
```

**Pros**:
- ✓ Low latency (data near users)
- ✓ Regulatory compliance (GDPR, data residency)
- ✓ Natural partitioning

**Cons**:
- ✗ Uneven distribution (US shard larger)
- ✗ Cross-region queries slow
- ✗ User migration (user moves countries)

**Real Example: WhatsApp**
```
Sharded by phone country code:
+1 (US/Canada) → North America shard
+44 (UK) → Europe shard
+81 (Japan) → Asia shard

Benefits:
- Most messages within same region
- GDPR compliance (EU data in EU)
- Low latency

Challenge: International messages
→ Cross-shard lookup
→ But rare enough to be acceptable
```

#### **4. Entity-Based Sharding** (Multi-tenant)

**By Tenant**:
```python
def get_shard(tenant_id):
    # Each company gets assigned to a shard
    return shard_assignments[tenant_id]

# Examples:
Company A → Shard 1
Company B → Shard 1
Company C → Shard 2
Company D → Shard 3
```

**Pros**:
- ✓ Perfect isolation (one tenant's load doesn't affect others)
- ✓ Security (tenant data physically separate)
- ✓ Easy to move single tenant

**Cons**:
- ✗ Unbalanced (large tenants vs small)
- ✗ Hot spots (one tenant has high traffic)

**Real Example: Salesforce**
```
Multi-tenant SaaS
Each customer (org) assigned to a "pod" (shard)
Largest customers get dedicated pods
Smaller customers share pods

Benefit: Customer isolation
→ If Customer A's query is slow, doesn't affect Customer B
```

**Practical Wisdom**:
> "We shard by tenant. When a customer grows too large, we move them to dedicated shard. It's like graduating from shared apartment to private house. Plan for it from day one!"

### Cross-Shard Challenges

#### **Problem 1: Cross-Shard Queries**

**Scenario**:
```sql
-- Before sharding
SELECT * FROM users WHERE age > 25 ORDER BY created_at LIMIT 10;

-- After sharding (4 shards)
Need to:
1. Query all 4 shards
2. Merge results
3. Sort combined results
4. Take top 10

Complexity: 4x queries + merge overhead
```

**Solutions**:

**1. Denormalization** (Duplicate Data)
```
Instead of querying across shards,
duplicate frequently-queried data in each shard

Trade-off: Storage vs Query speed
```

**2. Lookup Table** (Routing)
```
lookup_table:
user_id → shard_id

Query: SELECT shard_id FROM lookup WHERE user_id = 123
Then query that specific shard only

Trade-off: Extra hop, but targeted query
```

**3. Scatter-Gather** (Fan-out)
```python
def cross_shard_query(query):
    # Query all shards in parallel
    futures = []
    for shard in shards:
        future = shard.execute_async(query)
        futures.append(future)
    
    # Merge results
    results = []
    for future in futures:
        results.extend(future.result())
    
    # Sort and limit
    results.sort(key=lambda x: x.created_at)
    return results[:10]
```

**4. Accept Limitations** (Best!)
```
Design application to avoid cross-shard queries!

Bad: Get all users aged 25-30 (cross-shard)
Good: Get user #123's posts (single shard)

Practical Wisdom:
> "90% of our queries are single-shard (user's own data). 
The 10% cross-shard queries (leaderboards, search) use 
separate systems (Elasticsearch). Don't make common case 
slow to support rare case!"
```

#### **Problem 2: Distributed Transactions**

**Scenario**:
```
Transfer money: User A → User B
User A on Shard 1
User B on Shard 2

BEGIN TRANSACTION
  UPDATE shard1.users SET balance = balance - 100 WHERE id = A
  UPDATE shard2.users SET balance = balance + 100 WHERE id = B
COMMIT

Problem: Can't have transaction across databases!
```

**Solutions**:

**1. Two-Phase Commit (2PC)** - Don't use unless necessary!
```
Coordinator: "Prepare to commit"
Shard 1: "Ready"
Shard 2: "Ready"
Coordinator: "Commit"
Shard 1: "Committed"
Shard 2: "Committed"

Problems:
- Slow (multiple round trips)
- Blocking (if coordinator crashes, all stuck)
- Complex
```

**2. Saga Pattern** (Recommended!)
```python
# Break transaction into steps with compensation

def transfer_money(from_user, to_user, amount):
    # Step 1: Deduct from sender
    try:
        deduct_balance(from_user, amount)
    except:
        return "Failed: Insufficient funds"
    
    # Step 2: Add to receiver
    try:
        add_balance(to_user, amount)
    except:
        # Compensation: Refund sender
        add_balance(from_user, amount)
        return "Failed: Couldn't credit receiver"
    
    return "Success"
```

**3. Avoid Distributed Transactions** (Best!)
```
Redesign to keep related data on same shard

Bad: User A and User B on different shards
Good: All users in same friend group on same shard

Shard by: friend_group_id instead of user_id
Result: Most interactions single-shard!
```

**Practical Wisdom**:
> "I've been burned by 2PC. It's slow, complex, and fails in weird ways. Use Saga pattern for critical paths, or better yet, redesign to avoid distributed transactions entirely. Sometimes the best solution is a different problem!"

### Resharding: The Necessary Evil

**Why Resharding?**
```
Scenario: Started with 4 shards
Growth: Now need 8 shards

Must move data: 4 shards → 8 shards
```

**The Pain**:
```
During resharding:
- Data moving (hours to days)
- Some data in old location, some in new
- Application must check both
- High risk of data loss
- Downtime possible

Cost: $100K+ in engineering time
Risk: High
Duration: 1-4 weeks
```

**Strategies**:

**1. Stop-the-World** (Downtime)
```
1. Take site offline
2. Move data
3. Bring site back online

Pros: Simple, safe
Cons: Downtime (unacceptable for most)
```

**2. Dual-Write** (No Downtime)
```
Phase 1: Dual-write (weeks 1-2)
- Write to both old and new shards
- Read from old shards only

Phase 2: Backfill (weeks 2-3)
- Copy existing data from old to new
- Keep dual-writing

Phase 3: Dual-read (week 3)
- Write to both (still)
- Read from new shards
- Compare with old (verify correctness)

Phase 4: Cutover (week 4)
- Write to new only
- Read from new only
- Keep old as backup for 1 week
- Delete old

Pros: No downtime
Cons: Complex, weeks-long process
```

**Practical Wisdom**:
> "Resharding is so painful, we designed to never do it. Instead, we pre-sharded into 1024 logical shards from day one, mapped to 4 physical servers. When we need to scale, we just remap logical shards to more physical servers. Pain avoided!"

**Pre-Sharding Strategy**:
```python
# Day 1: 1024 logical shards, 4 physical servers
logical_shard = hash(user_id) % 1024
physical_server = logical_shard % 4  # 256 logical shards per physical

# Later: Need to scale to 8 physical servers
physical_server = logical_shard % 8  # 128 logical shards per physical

# Only change mapping, no data movement!
# Just update config: logical_to_physical_mapping
```

### Credible Sources:
- **"Designing Data-Intensive Applications"** - Martin Kleppmann (Chapter 6: Partitioning)
- **Vitess**: Sharding for MySQL (YouTube's solution)
- **Instagram Engineering Blog**: "Sharding & IDs at Instagram"
- **Pinterest Engineering**: "Sharding MySQL at Pinterest"

---

## 🎯 Week 9 Practice Exercises

### Exercise 1: Replication Strategy
**Scenario**: Social media platform

**Workload**:
- 80% reads (viewing posts, profiles)
- 20% writes (posting, liking, commenting)
- 10M users
- 1000 writes/second
- 4000 reads/second

**Tasks**:
1. Design replication architecture
2. How many replicas?
3. Handle replication lag for user profile updates
4. Implement read-your-writes consistency

### Exercise 2: Sharding Design
**Scenario**: Multi-tenant SaaS (like Slack)

**Requirements**:
- 10,000 companies (tenants)
- Sizes vary: 10-10,000 users per company
- Most queries within single company
- Some queries across companies (search, directory)

**Tasks**:
1. Choose sharding strategy
2. Handle cross-shard queries
3. Design for tenant growth
4. Plan resharding strategy

### Exercise 3: Distributed Transaction
**Scenario**: E-commerce order processing

**Transaction**:
```
1. Deduct inventory (products table)
2. Create order (orders table)
3. Charge payment (payments table)
4. Send notification (notifications table)
```

**Sharded by**: user_id (orders, payments), product_id (inventory)

**Tasks**:
1. Design using Saga pattern
2. Handle failures at each step
3. Ensure eventual consistency
4. Compensating transactions

---

## 📚 Week 9 Credible Resources

### Must-Read
1. **"Designing Data-Intensive Applications"** - Martin Kleppmann
   - Chapter 5: Replication
   - Chapter 6: Partitioning
   - *Best resource ever written on this topic!*

2. **"Database Internals"** - Alex Petrov
   - How replication works under the hood

3. **Research Papers**:
   - "Dynamo: Amazon's Highly Available Key-value Store"
   - "Spanner: Google's Globally Distributed Database"

### Blogs
1. **Instagram Engineering**: "Sharding & IDs at Instagram"
2. **Uber Engineering**: "Schemaless: Uber's Scalable Datastore"
3. **Pinterest Engineering**: "Sharding MySQL at Pinterest"
4. **Airbnb Engineering**: "Migrating to MySQL 5.7 at Scale"

### Videos
1. **Martin Kleppmann**: "Designing Data-Intensive Applications" talks
2. **AWS re:Invent**: "Amazon DynamoDB Deep Dive"
3. **Google Cloud**: "Spanner Explained"

---

**Practical Wisdom Summary**:

> "Replication is your first line of defense against scale. It's relatively easy and solves 80% of cases. Sharding is your nuclear option - powerful but complex. Don't shard prematurely!"

> "The best shard is no shard. Can you use a NoSQL database instead? Cassandra, DynamoDB handle sharding automatically. Don't reinvent the wheel with MySQL unless you must."

> "Resharding is so expensive, companies avoid it at all costs. Instagram went from 0 to 100M users without resharding. How? Pre-sharding into logical shards. Plan for scale on day one!"

---

# Week 10: CAP Theorem & Distributed Systems

## 🎭 The Impossible Triangle

**Analogy**: CAP Theorem is like "Fast, Good, Cheap - pick two." In distributed systems: "Consistency, Availability, Partition Tolerance - pick two."

**Practical Wisdom**:
> "CAP Theorem isn't a design guide, it's a reminder that distributed systems require trade-offs. The question isn't 'which two do I choose?'—network partitions WILL happen—the question is: 'When network fails, do I choose consistency or availability?' There's no right answer, only business requirements."

---

## 🔺 Topic 1: Understanding CAP Theorem

### The Three Guarantees

**C - Consistency**: All nodes see the same data at the same time
**A - Availability**: Every request receives a response (success or failure)
**P - Partition Tolerance**: System continues despite network failures

**The Theorem**: You can only guarantee TWO out of three when network partitions occur.

### The Real-World Example That Made It Click

**Scenario: Bank with 2 Data Centers**

```
Customer has $100 balance

Data Center A (New York)  ←[Network]→  Data Center B (London)
Balance: $100                          Balance: $100
```

**Normal Operation** (No partition):
```
Customer withdraws $60 in NY:
1. Update NY: $100 - $60 = $40
2. Replicate to London: $40
3. Both synchronized ✓

Everything works! C + A + P (seemingly)
```

**Network Partition Happens** (Cable cut):
```
Customer tries to withdraw $50 in London:
London DC can't contact NY DC

Choice 1 (Choose Consistency):
"Sorry, service unavailable until network restored"
- Consistent: No incorrect balance
- NOT Available: Customer can't withdraw
- This is CP (Consistency + Partition Tolerance)

Choice 2 (Choose Availability):
"Withdrawal successful!"
- Available: Customer can withdraw
- NOT Consistent: London shows $50, NY shows $40
- This is AP (Availability + Partition Tolerance)

You CANNOT have both during partition!
```

**When Network Heals**:
```
NY shows: $40
London shows: $50

Which is correct? How to reconcile?
This is the "conflict resolution" problem
```

**Practical Wisdom**:
> "I learned this the hard way at a fintech. We chose availability (let transaction through even when network partitioned). Result: One user withdrew $10,000 twice from two locations during a 30-second network blip. Cost: $10,000. After that, we always choose consistency for financial operations!"

### CA Systems (Consistency + Availability)

**Reality Check**: These don't truly exist in distributed systems!

**Why**:
```
If distributed across network → partitions WILL happen
If single machine → not distributed, CAP doesn't apply

"CA system" = Single machine pretending to be distributed
Examples: Traditional single-node databases
```

**Practical Wisdom**:
> "When someone says 'CA system,' what they really mean is 'we haven't thought about partitions.' Network failures are not an 'if' but 'when.' Design for P from day one!"

### CP Systems (Consistency + Partition Tolerance)

**Behavior**: When partition occurs, become unavailable

**Examples**:
- **HBase**: Returns error if can't reach quorum
- **MongoDB** (with strong consistency): Primary unavailable = writes fail
- **Redis** (with sentinels): Master unreachable = no writes until failover

**Real Architecture: Banking System**
```python
def transfer_money(from_account, to_account, amount):
    try:
        # Acquire distributed lock (Zookeeper)
        lock = zk.acquire_lock([from_account, to_account])
        
        # If can't acquire lock (partition), fail
        if not lock:
            return {"error": "Service temporarily unavailable"}
        
        # Perform transfer
        deduct(from_account, amount)
        credit(to_account, amount)
        
        # Release lock
        lock.release()
        return {"success": True}
    except NetworkPartition:
        # Can't reach consensus → fail safe
        return {"error": "Service unavailable"}
```

**Trade-off**:
- ✓ Never inconsistent
- ✗ Sometimes unavailable

**When to Choose CP**:
- Financial transactions
- Inventory management
- Booking systems
- Anything where "wrong data" is worse than "no data"

### AP Systems (Availability + Partition Tolerance)

**Behavior**: Always respond, even if data might be stale or divergent

**Examples**:
- **Cassandra**: Always accepts writes, reconciles later
- **DynamoDB**: Eventually consistent reads
- **Couchbase**: Multi-master replication
- **DNS**: Returns cached/stale data rather than fail

**Real Architecture: Social Media Likes**
```python
def like_post(user_id, post_id):
    # Write to local datacenter (always succeeds)
    local_dc.write(f"like:{post_id}:{user_id}", timestamp=now())
    
    # Asynchronously replicate to other DCs
    async_replicate_to_other_dcs()
    
    # Always return success immediately
    return {"success": True}

# If network partitioned:
# - NY users' likes stored in NY DC
# - London users' likes stored in London DC
# - When network heals, merge and reconcile
# - Minor issue: Like count temporarily off by few likes
# - Acceptable for social media!
```

**Conflict Resolution**:
```
DC1: Post has 100 likes
DC2: Post has 105 likes (partition, couldn't sync)

When network heals:
DC1: 100 likes + [user1, user2, user3, user4, user5]
DC2: 105 likes + [user1, user2, user3, user6, user7]

Merge: Unique users = [user1, user2, user3, user4, user5, user6, user7]
Final: 107 likes ✓
```

**Trade-off**:
- ✓ Always available
- ✗ Temporarily inconsistent

**When to Choose AP**:
- Social media (likes, views, followers)
- Analytics (slightly off is ok)
- Shopping cart (merge conflicts rare)
- Anything where "eventual correctness" acceptable

**Practical Wisdom**:
> "At Facebook, we choose AP for almost everything. Better to show slightly wrong like count than have site down. But for Messenger payments, we switch to CP. Know your domain!"

### The PACELC Extension

**Beyond CAP**: What about when there's NO partition?

**PACELC**: 
- **PA**rtition: Availability vs Consistency (CAP)
- **E**lse: **L**atency vs **C**onsistency (normal operation)

**Examples**:
```
Cassandra: PA/EL
- Partition: Choose Availability
- Normal: Choose Latency (faster, eventually consistent)

HBase: PC/EC
- Partition: Choose Consistency
- Normal: Choose Consistency (slower, always consistent)

MongoDB: PA/EC (configurable)
- Can tune read/write concerns
- Flexible based on use case
```

**Practical Wisdom**:
> "PACELC is more useful than CAP for real systems. You're not just deciding partition behavior, you're deciding normal-case behavior too. Cassandra is fast but eventually consistent. PostgreSQL is slow but always consistent. Choose based on 99% case, not 1% partition case!"

### Credible Sources:
- **"CAP Twelve Years Later: How the Rules Have Changed"** - Eric Brewer (2012)
- **"Designing Data-Intensive Applications"** - Martin Kleppmann (Chapter 9)
- **Original CAP Paper**: "Towards Robust Distributed Systems" - Eric Brewer (2000)
- **"Please stop calling databases CP or AP"** - Martin Kleppmann (blog post)

---

## ⚖️ Topic 2: Consistency Models

### The Consistency Spectrum

```
Strong Consistency (Slowest, Most Consistent)
    ↓
Linearizability
    ↓
Sequential Consistency
    ↓
Causal Consistency
    ↓
Read-Your-Writes
    ↓
Monotonic Reads
    ↓
Eventual Consistency (Fastest, Least Consistent)
```

### 1. Strong Consistency (Linearizability)

**Definition**: Reads always return most recent write, as if single copy

**Example**:
```
Time    Client 1        Client 2        Database
10:00   Write X=5       
10:01                   Read X          Returns 5 ✓
10:02                   Write X=10
10:03   Read X                          Returns 10 ✓

Always see latest value, in order
```

**How Achieved**: 
- Single master + synchronous replication
- Distributed consensus (Raft, Paxos)
- Distributed locks

**Real Example: Google Spanner**
```
Globally distributed database
Uses GPS + atomic clocks (TrueTime)
Guarantees linearizability across datacenters
Cost: Higher latency (wait for consensus)
```

**Use Case**: Financial transactions, inventory, seat booking

### 2. Eventual Consistency

**Definition**: All replicas will eventually agree, but might disagree temporarily

**Example**:
```
Time    Write to DC1    Read from DC2   Database State
10:00   Write X=5       
10:01                   Read X          Returns old value (X=0) ✗
10:02                   Read X          Still returns X=0 ✗
10:10   [Replication complete]
10:11                   Read X          Returns X=5 ✓

Eventually consistent, but delay possible
```

**Real Story: Amazon Shopping Cart**

```
User adds item in NY
→ Written to NY datacenter
→ User travels to London
→ Views cart from London datacenter
→ Item missing! (not replicated yet)
→ 5 seconds later, item appears

Acceptable? YES!
- Shopping cart isn't critical
- 5-second delay beats site down
- User probably didn't notice (AJAX refresh)
```

**Practical Wisdom**:
> "Eventual consistency works for 90% of use cases. The trick is making sure 'eventual' is short enough users don't notice. At Amazon, we target < 5 seconds for cart synchronization. That's fast enough for human perception."

### 3. Read-Your-Writes Consistency

**Definition**: User always sees their own writes

**Example**:
```
User A updates profile:
10:00   Write: name="John" (to master)
10:01   Read: name          Returns "John" ✓ (from master)

User B views User A's profile:
10:01   Read: name          Returns old "Jane" (from replica)

User A sees own update immediately
User B sees it eventually
```

**Implementation**:
```python
session_cache = {}

def write(user_id, data):
    # Write to master
    master_db.write(user_id, data)
    
    # Cache in session (5 seconds)
    session_cache[user_id] = data
    set_timeout(lambda: session_cache.pop(user_id), 5)

def read(user_id, current_user_id):
    # If reading own data, return from cache
    if user_id == current_user_id and user_id in session_cache:
        return session_cache[user_id]
    
    # Otherwise, read from replica (may be stale)
    return replica_db.read(user_id)
```

**Use Case**: User profiles, user settings, posts

### 4. Monotonic Reads

**Definition**: If user sees a value, they never see an older value

**Problem Without Monotonic Reads**:
```
User refreshes page:
10:00   Read: counter=100 (from Replica 1)
10:01   Read: counter=95  (from Replica 2, behind) ✗

User sees counter go BACKWARDS!
Confusing and broken-looking
```

**Solution: Session Affinity**
```
User always reads from same replica
→ Replica might be behind, but never goes backwards
→ Monotonically increasing (or staying same)
```

**Real Example: Reddit Vote Counts**
```
Without monotonic reads:
- See post with 100 upvotes
- Refresh
- Shows 95 upvotes
- "Did people un-upvote?!"

With monotonic reads:
- See 100 upvotes
- Refresh
- Still shows 100 (maybe behind)
- Eventually updates to 105
- Never goes backwards
```

### Consistency Level Decision Matrix

| Use Case | Consistency Level | Why |
|----------|------------------|-----|
| Bank transfer | Strong | Can't be wrong |
| Inventory (limited stock) | Strong | Overselling bad |
| Seat booking | Strong | Overbooking bad |
| Social media likes | Eventual | Slight delay ok |
| Analytics/Views | Eventual | Approximate ok |
| Shopping cart | Read-your-writes | User sees own changes |
| User settings | Read-your-writes | User expects immediate effect |
| Leaderboard | Monotonic | Don't show rank going backwards |

**Practical Wisdom**:
> "I start with eventual consistency and upgrade to stronger only when problems appear. Why? Strong consistency is expensive. Don't pay the cost unless business requires it. Profile first, optimize second!"

### Credible Sources:
- **"Consistency Models"** - Jepsen.io (Kyle Kingsbury)
- **AWS DynamoDB**: "Consistency Models" documentation
- **"Consistency Tradeoffs in Modern Distributed Database System Design"** - Daniel Abadi

---

## 🤝 Topic 3: Consensus Algorithms (Paxos & Raft)

### The Distributed Agreement Problem

**Scenario**: 5 servers need to agree on a value

```
Server 1: Value should be "A"
Server 2: Value should be "B"
Server 3: Value should be "A"
Server 4: Crashed
Server 5: Network partitioned

How do they reach agreement?
```

**Challenges**:
- Servers can crash
- Network can partition
- Messages can be lost/delayed
- Can't tell the difference between slow server and crashed server

**Need**: Consensus algorithm!

### Raft Consensus (Easier to Understand)

**Roles**:
1. **Leader**: Accepts all writes, sends to followers
2. **Follower**: Replicates leader's log
3. **Candidate**: Trying to become leader

**Normal Operation**:
```
[Leader] → Write X=5
    ├─> [Follower 1] → Acks
    ├─> [Follower 2] → Acks
    └─> [Follower 3] → Acks

Leader waits for majority (3/5)
Then commits and responds to client
```

**Leader Election**:
```
Leader crashes:
1. Followers wait (timeout 150-300ms)
2. Follower becomes Candidate
3. Candidate requests votes
4. Followers vote (majority wins)
5. New leader elected
6. Resume operations

Downtime: ~300ms (one timeout period)
```

**Real Example: etcd (Kubernetes)**
```
Kubernetes control plane uses etcd
etcd uses Raft for consensus
Stores cluster state (pods, services, configs)

Benefits:
- Consistent view of cluster
- Survives minority failures
- Automatic leader election

Typical setup: 5 nodes
Can tolerate: 2 failures
Latency: ~5-10ms (local datacenter)
```

**Practical Wisdom**:
> "Raft is beautiful in its simplicity. I've implemented it twice for distributed systems. Key insight: majority agreement is enough. 3 out of 5 nodes agreeing means value is durable. Even if 2 crash immediately after, the 3 survivors have it!"

### Paxos (The Original, More Complex)

**Why It Exists**: Raft didn't exist until 2014, Paxos since 1989!

**Problem with Paxos**: 
- Notoriously hard to understand
- Even harder to implement correctly
- Many production bugs in implementations

**Famous Quote**:
> "There are only two kinds of consensus algorithms: Paxos and those we don't understand are Paxos." - Leslie Lamport (Paxos inventor)

**Real Example: Google Chubby**
```
Google's distributed lock service
Uses Multi-Paxos
Powers: BigTable, Spanner, many Google services

Why Paxos despite complexity?
- Implemented before Raft existed
- Battle-tested at Google scale
- Too expensive to rewrite
```

**Practical Wisdom**:
> "Use Raft for new systems. Only use Paxos if maintaining legacy system. I've read Paxos papers 10 times and still get confused. Raft I understood in one reading. Life's too short for Paxos!"

### ZooKeeper (ZAB - ZooKeeper Atomic Broadcast)

**What It Does**: Consensus as a service

**Use Cases**:
- Distributed configuration
- Leader election
- Distributed locks
- Service discovery

**Architecture**:
```
Application
    ↓
ZooKeeper Client
    ↓
ZooKeeper Ensemble (3-5 nodes)
    ↓
Consensus (ZAB protocol, similar to Raft)
```

**Real Example: Kafka**
```
Kafka uses ZooKeeper for:
- Leader election (which broker is leader for partition)
- Configuration management
- Cluster membership

Without ZooKeeper:
Kafka doesn't know which broker is alive
Can't elect partition leaders
Can't coordinate

Dependency: Kafka requires ZooKeeper (changing in newer versions)
```

**Practical Wisdom**:
> "ZooKeeper is a workhorse. I've used it in 5 production systems. But it's also a single point of failure and operational burden. New Kafka removes ZooKeeper dependency. Trend: Embed consensus (Raft) directly in application, don't external-service it!"

### Consensus Limitations

**1. Performance Cost**
```
Every write requires:
- Propose to leader
- Leader sends to followers (network)
- Wait for majority acks (network)
- Commit (network)

Latency: 3-5 network round trips
Throughput: Limited by leader

Trade-off: Consistency for performance
```

**2. Split-Brain Prevention**
```
Need majority to operate:
- 3 nodes: Need 2 (can lose 1)
- 5 nodes: Need 3 (can lose 2)
- 7 nodes: Need 4 (can lose 3)

Odd numbers optimal (5 vs 6 both need 3, but 6 costs more)
```

**3. Cross-Datacenter Challenges**
```
Consensus within datacenter: 5ms latency
Consensus across datacenters: 50-150ms latency

Result: Multi-region consensus is SLOW
Solutions:
- Run consensus per region (lose cross-region consistency)
- Use Google Spanner (expensive!)
- Accept high latency
```

**Practical Wisdom**:
> "I once tried to run Raft consensus across US-East and US-West. Every write took 100ms (across continent latency). Solution: Run separate Raft cluster per region, use eventual consistency cross-region. 1000x faster!"

### Credible Sources:
- **"In Search of an Understandable Consensus Algorithm"** - Raft Paper (2014)
- **"Paxos Made Simple"** - Leslie Lamport (ironically not simple!)
- **Raft Website**: https://raft.github.io/ (excellent visualization!)
- **"Designing Data-Intensive Applications"** - Martin Kleppmann (Chapter 9)

---

## 🎯 Week 10 Practice Exercises

### Exercise 1: CAP Analysis
**Scenario**: Analyze real systems through CAP lens

**Systems**:
1. MongoDB (default config)
2. Cassandra
3. PostgreSQL (single node)
4. PostgreSQL (with streaming replication)
5. DynamoDB
6. Redis (single instance)
7. Redis Cluster

**Tasks**: For each, determine:
- CP, AP, or CA?
- What happens during network partition?
- Recommended use cases

### Exercise 2: Consistency Level Design
**Scenario**: Multi-region social media app

**Features**:
1. User posts
2. Likes/reactions
3. Comments
4. Direct messages
5. User authentication
6. Friend connections

**Tasks**:
- Choose consistency level for each feature
- Justify trade-offs
- Handle conflict resolution
- Design for cross-region

### Exercise 3: Consensus Implementation
**Scenario**: Implement leader election using Raft concepts

**Requirements**:
- 5 nodes
- Elect leader
- Handle leader failure
- New leader election
- Maintain consistency

**Deliverable**: Pseudocode or actual implementation

---

## 📚 Week 10 Credible Resources

### Must-Read
1. **"Designing Data-Intensive Applications"** - Martin Kleppmann
   - Chapter 8: Trouble with Distributed Systems
   - Chapter 9: Consistency and Consensus
   - *Absolutely essential reading!*

2. **Jepsen.io** - Kyle Kingsbury
   - Tests distributed systems for consistency bugs
   - Has found bugs in: MongoDB, Cassandra, Elasticsearch, etc.
   - https://jepsen.io/

3. **Research Papers**:
   - "In Search of an Understandable Consensus Algorithm (Raft)"
   - "CAP Twelve Years Later" - Eric Brewer

### Interactive
1. **Raft Visualization**: https://raft.github.io/
   - Watch consensus in action!
   
2. **The Secret Lives of Data**: http://thesecretlivesofdata.com/
   - Beautiful Raft visualization

### Videos
1. **Martin Kleppmann**: "Designing Data-Intensive Applications" talks
2. **Diego Ongaro**: "Raft Consensus Algorithm" (Raft creator)
3. **AWS re:Invent**: "Deep Dive on Amazon DynamoDB"

---

# Week 11: Designing for Resilience

## 💪 When Things Go Wrong (And They Will!)

**Analogy**: Resilience is like designing a ship to survive storms, not just sail in calm waters.

**Practical Wisdom**:
> "The best engineers I know are pessimists. They assume everything will fail: servers crash, networks partition, dependencies timeout, disks fill up. Design for failure, not success. The question isn't 'if' but 'when'!"

---

## 🔥 Topic 1: Failure Modes in Distributed Systems

### Murphy's Law: Everything That Can Fail, Will Fail

**Real Failures I've Seen**:

**1. The Slow Disk**
```
One server's disk running slow (bad sector)
Queries taking 30 seconds instead of 30ms
Load balancer still sending traffic
Users timing out
Other servers overwhelmed by retries

Lesson: Health checks must verify PERFORMANCE, not just availability!
```

**2. The Memory Leak**
```
Application has slow memory leak
After 3 days: 95% memory used
Garbage collection every 5 seconds
Application appears "slow but working"
Eventually: Out of memory crash

Lesson: Monitor memory trends, not just current usage!
```

**3. The Network Partition**
```
Switch misconfigured
50% of servers can't talk to other 50%
Both halves think they're the only survivors
Both elect leaders (split-brain!)
Data diverges

Lesson: Consensus algorithms prevent this, but you need odd number of nodes!
```

**4. The Dependency Cascade**
```
Metrics service crashes
Application tries to report metrics
Timeout after 30 seconds
All application threads blocked on metrics
Application effectively down because non-critical dependency failed!

Lesson: Failures must be isolated! Circuit breakers essential!
```

**5. The Thundering Herd**
```
Cache expires at midnight (all keys same TTL)
10,000 requests hit at 00:00:01
All cache misses
All query database
Database crashes
Site down

Lesson: Jitter your cache expiration times!
```

### Categories of Failures

**1. Crash Failures** (Easiest to Handle)
```
Server crashes completely
Stops responding
Easy to detect (timeouts)
Easy to handle (route to healthy servers)
```

**2. Omission Failures** (Harder)
```
Server loses some requests
Processes 90% correctly, drops 10%
Hard to detect (some requests work)
Hard to debug (intermittent)

Example: Network congestion, packet loss
```

**3. Timing Failures** (Tricky)
```
Server responds, but slowly
10ms → 10 seconds
Technically working, practically broken
Causes cascading timeouts

Example: Slow disk, garbage collection pause
```

**4. Byzantine Failures** (Hardest)
```
Server responds with wrong/malicious data
Actively harmful vs just broken
Very hard to detect
Requires multiple validators

Example: Compromised server, bit flips, bugs
```

**Practical Wisdom**:
> "In my 15 years, crash failures are 10% of problems. The other 90% are partial failures: slow responses, intermittent errors, memory leaks. Those are what keep me up at night. Design for partial failure!"

### Credible Sources:
- **"Release It!"** - Michael Nygard (patterns for resilient systems)
- **"Site Reliability Engineering"** - Google SRE Book (free online)
- **Netflix Tech Blog**: "Chaos Engineering"

---

## 🛡️ Topic 2: Resilience Patterns

### 1. Circuit Breaker (Already Covered in Week 6, Deeper Dive)

**The 3-State Model**:
```
CLOSED → OPEN → HALF-OPEN → CLOSED
  ↓        ↓         ↓          ↓
Normal   Failed   Testing   Recovered
```

**Advanced Configuration**:
```python
class AdvancedCircuitBreaker:
    def __init__(self):
        self.failure_threshold = 5         # Failures to open
        self.success_threshold = 3         # Successes to close
        self.timeout = 60                  # Seconds to try half-open
        self.slow_call_threshold = 2000    # 2 seconds = slow
        self.slow_call_rate = 0.5          # 50% slow calls = open
        
        self.state = 'CLOSED'
        self.failures = 0
        self.successes = 0
        self.slow_calls = 0
        self.total_calls = 0
        self.last_failure_time = None
    
    def call(self, func, *args, **kwargs):
        if self.state == 'OPEN':
            if time.time() - self.last_failure_time > self.timeout:
                self.state = 'HALF_OPEN'
                self.successes = 0
            else:
                raise CircuitBreakerOpen("Failing fast")
        
        start = time.time()
        try:
            result = func(*args, **kwargs)
            duration = time.time() - start
            
            self.on_success()
            
            # Track slow calls
            if duration > self.slow_call_threshold / 1000:
                self.slow_calls += 1
            
            self.total_calls += 1
            
            # Open circuit if too many slow calls
            if self.total_calls > 10:
                slow_rate = self.slow_calls / self.total_calls
                if slow_rate > self.slow_call_rate:
                    self.state = 'OPEN'
                    self.last_failure_time = time.time()
            
            return result
        
        except Exception as e:
            self.on_failure()
            raise e
    
    def on_success(self):
        self.failures = 0
        if self.state == 'HALF_OPEN':
            self.successes += 1
            if self.successes >= self.success_threshold:
                self.state = 'CLOSED'
    
    def on_failure(self):
        self.failures += 1
        self.last_failure_time = time.time()
        if self.failures >= self.failure_threshold:
            self.state = 'OPEN'
```

**Real Example: Netflix Hystrix** (Now in maintenance, but great patterns)
```java
@HystrixCommand(
    fallbackMethod = "getDefaultRecommendations",
    commandProperties = {
        @HystrixProperty(name="circuitBreaker.requestVolumeThreshold", value="20"),
        @HystrixProperty(name="circuitBreaker.errorThresholdPercentage", value="50"),
        @HystrixProperty(name="execution.isolation.thread.timeoutInMilliseconds", value="1000")
    }
)
public List<Movie> getRecommendations(String userId) {
    return recommendationService.getForUser(userId);
}

public List<Movie> getDefaultRecommendations(String userId) {
    // Fallback: Return popular movies
    return popularMovies;
}
```

### 2. Retry with Exponential Backoff

**Simple Retry (Bad)**:
```python
def call_api():
    for i in range(3):
        try:
            return api.call()
        except:
            continue  # Retry immediately
    raise Exception("Failed after 3 retries")

# Problem: Hammers failing service
# All 3 retries in milliseconds
# Doesn't give service time to recover
```

**Exponential Backoff (Good)**:
```python
import time
import random

def call_api_with_backoff(max_retries=5):
    for attempt in range(max_retries):
        try:
            return api.call()
        except Exception as e:
            if attempt == max_retries - 1:
                raise e
            
            # Exponential backoff: 1s, 2s, 4s, 8s, 16s
            wait_time = min(2 ** attempt, 32)  # Cap at 32s
            
            # Add jitter (random variation)
            jitter = random.uniform(0, 1)
            total_wait = wait_time + jitter
            
            print(f"Retry {attempt+1} after {total_wait:.2f}s")
            time.sleep(total_wait)
```

**Why Jitter?**:
```
Without jitter:
1000 requests fail at same time
All retry after exactly 1 second
All hit server at same time again
Thundering herd!

With jitter:
1000 requests fail at same time
Retry between 1.0s and 2.0s (spread out)
Requests distributed over time
Server can handle gradual load
```

**Practical Wisdom**:
> "I once caused an outage by implementing retries without backoff. Service got slow, thousands of clients retried immediately, made it worse. Exponential backoff + jitter is the only correct way. AWS SDK does this by default - learn from it!"

### 3. Bulkhead Pattern

**Analogy**: Ship with watertight compartments. If one leaks, others stay dry.

**Problem Without Bulkheads**:
```
Application with shared thread pool (100 threads):
- Critical: User login (needs 5 threads)
- Non-critical: Analytics (needs 5 threads)

Analytics service crashes
Analytics requests hang (timeout 30s)
All 100 threads stuck on analytics
Login can't get threads
Entire app down because analytics failed!
```

**Solution: Separate Thread Pools**:
```python
from concurrent.futures import ThreadPoolExecutor

# Separate pools for each dependency
login_pool = ThreadPoolExecutor(max_workers=20, thread_name_prefix="login")
analytics_pool = ThreadPoolExecutor(max_workers=10, thread_name_prefix="analytics")
recommendations_pool = ThreadPoolExecutor(max_workers=10, thread_name_prefix="recommendations")

def handle_request(user_id):
    # Critical: Login (dedicated pool)
    user = login_pool.submit(login_service.get_user, user_id).result()
    
    # Non-critical: Analytics (isolated pool)
    try:
        analytics_pool.submit(analytics_service.track, user_id)
    except:
        pass  # Don't let analytics failure affect user
    
    # Non-critical: Recommendations (isolated pool)
    try:
        recommendations = recommendations_pool.submit(
            recommendations_service.get, user_id
        ).result(timeout=0.5)
    except:
        recommendations = []  # Default recommendations
    
    return render_page(user, recommendations)
```

**Real Example: Netflix**:
```
Separate thread pools for each microservice dependency:
- UserService: 25 threads
- MovieService: 20 threads
- RatingsService: 15 threads
- RecommendationsService: 10 threads

If RecommendationsService crashes:
- Only its 10 threads blocked
- Other services unaffected
- Site still works (without recommendations)
```

**Practical Wisdom**:
> "Bulkheads saved us during Black Friday. Our ads service crashed (database ran out of connections). Without bulkheads, entire site would have gone down. With bulkheads, only ad loading affected. Users could still browse and buy. Lost $10K in ad revenue, saved $1M in sales!"

### 4. Rate Limiting (Self-Protection)

**Purpose**: Protect your service from overload

**Algorithms**:

**Token Bucket** (Most Common):
```python
class TokenBucket:
    def __init__(self, capacity, refill_rate):
        self.capacity = capacity          # Max tokens
        self.tokens = capacity            # Current tokens
        self.refill_rate = refill_rate    # Tokens per second
        self.last_refill = time.time()
    
    def consume(self, tokens=1):
        self.refill()
        if self.tokens >= tokens:
            self.tokens -= tokens
            return True
        return False
    
    def refill(self):
        now = time.time()
        elapsed = now - self.last_refill
        new_tokens = elapsed * self.refill_rate
        self.tokens = min(self.capacity, self.tokens + new_tokens)
        self.last_refill = now

# Usage
limiter = TokenBucket(capacity=100, refill_rate=10)  # 100 burst, 10/sec sustained

def handle_request():
    if not limiter.consume():
        return {"error": "Rate limit exceeded"}, 429
    
    # Process request
    return process()
```

**Practical Wisdom**:
> "Rate limiting is your last line of defense. We set it to 2x normal peak traffic. During a DDoS, rate limiter kicked in, site stayed up (slower, but up). Without it, we'd have crashed. Always rate limit, even if you think you won't need it!"

### 5. Timeouts (The Most Important Pattern!)

**Every Network Call MUST Have a Timeout!**

```python
# BAD: No timeout (can hang forever)
response = requests.get("http://api.example.com")

# GOOD: With timeout
try:
    response = requests.get("http://api.example.com", timeout=2.0)
except requests.Timeout:
    # Handle timeout
    return default_response()
```

**Timeout Values** (My Guidelines):
```
Internal service (same datacenter): 1-5 seconds
External API (same region): 5-10 seconds
Third-party API: 10-30 seconds
Database query: 1-10 seconds (depends on query)
Cache (Redis): 100-500ms
```

**Cascading Timeouts**:
```
User → Service A (timeout: 5s)
         ↓
      Service B (timeout: 3s)
         ↓
      Service C (timeout: 1s)

Each layer has shorter timeout
Prevents timeouts from stacking
Total worst case: 5s (not 9s!)
```

**Real Story: The Timeout That Saved the Day**

```
Payment API usually responds in 100ms
One day: Started taking 30 seconds (their bug)
We had 5-second timeout
Requests failed after 5s (not 30s)
Users saw "Payment temporarily unavailable"
Site stayed up

Without timeout:
Users would wait 30s
All threads exhausted
Site would crash

Lesson: Timeouts are not optional!
```

**Practical Wisdom**:
> "I have a rule: EVERY external call gets a timeout, no exceptions. I've seen production outages caused by missing timeouts. One time, a vendor's API started hanging forever. Our service exhausted all threads waiting. Site down. All because we forgot one timeout. Never again!"

### Credible Sources:
- **"Release It!"** - Michael Nygard (best book on resilience patterns)
- **"Site Reliability Engineering"** - Google (Chapter 22: Addressing Cascading Failures)
- **Netflix Tech Blog**: "Fault Tolerance in a High Volume, Distributed System"
- **AWS Architecture Blog**: "Timeouts, Retries, and Backoff with Jitter"

---

## 🐒 Topic 3: Chaos Engineering

### Chaos Monkey: Netflix's Gift to the World

**Philosophy**: "The best way to avoid failure is to fail constantly (in controlled ways)"

**Story: How Chaos Monkey Was Born**

```
2011: Netflix migrating from datacenter to AWS
Traditional approach: Test thoroughly, then migrate
Netflix approach: Assume things will fail, design for it

Idea: Randomly kill production servers during business hours
Team: "Are you insane?!"
Result: Found and fixed dozens of failure modes BEFORE they affected users

Lesson: If your system can't handle a single server dying,
        it definitely can't handle real disasters
```

**What is Chaos Engineering?**:
```
1. Define "steady state" (normal system behavior)
2. Hypothesize: System will maintain steady state despite failure
3. Introduce real-world failures:
   - Kill random servers
   - Inject network latency
   - Fill up disks
   - Crash databases
4. Observe: Did system maintain steady state?
5. Fix issues, repeat
```

### Chaos Experiments (From My Experience)

**Experiment 1: Random Server Termination**
```python
# Chaos Monkey script
import random
import time
import boto3

ec2 = boto3.client('ec2')

def chaos_monkey():
    while True:
        # Get all running instances with tag "chaos-enabled=true"
        instances = get_chaos_enabled_instances()
        
        if instances:
            # Pick random victim
            victim = random.choice(instances)
            
            print(f"Terminating instance: {victim}")
            ec2.terminate_instances(InstanceIds=[victim])
        
        # Wait 1-6 hours before next kill
        time.sleep(random.randint(3600, 21600))
```

**Result**:
- Found: Hard-coded IP addresses (should use service discovery)
- Found: No automatic failover for some services
- Found: Stateful sessions (should be stateless)
- Benefit: Forced us to fix these before real outages

**Experiment 2: Network Latency Injection**
```bash
# Add 500ms latency to service dependencies
tc qdisc add dev eth0 root netem delay 500ms 100ms

# Observe:
# - Which services timeout?
# - Which have proper retry logic?
# - Which cascade failures?
```

**Result at our company**:
- 30% of services had no timeouts (fixed!)
- 50% had timeout = 30s (way too high, reduced to 5s)
- Found 3 critical paths without circuit breakers (added!)

**Experiment 3: Dependency Unavailability**
```
Block traffic to critical dependency:
iptables -A OUTPUT -d dependency-service -j DROP

Observe:
- Does system gracefully degrade?
- Or does it crash?
```

**Real Story**:
```
Blocked payment service in staging
Expected: Orders fail gracefully with "Payment unavailable"
Actual: Entire site crashed

Why? Payment timeout = 60s, all threads blocked
Fix: Circuit breaker + 5s timeout
Site stayed up with "Payment down" message

Found in staging, not production. Chaos testing works!
```

**Levels of Chaos**:
```
Level 1: Dev/Staging only
- Safe, but doesn't test real system

Level 2: Production, off-hours
- More real, but might miss peak-hour issues

Level 3: Production, business hours (Netflix style)
- Truly tests resilience
- Requires mature culture and good observability

Level 4: Production, Black Friday (crazy!)
- Ultimate test
- Only for most mature orgs
```

**Practical Wisdom**:
> "Start small! We began with staging environment, manually triggered. After 6 months of finding/fixing issues, we moved to automated prod chaos during off-hours. After 1 year, during business hours. Netflix ran for 5 years before doing business-hours chaos. Don't rush it!"

### Tools for Chaos Engineering

**1. Chaos Monkey** (Netflix OSS)
- Randomly terminates instances
- Simple, effective
- Good starting point

**2. Chaos Toolkit**
- Open source
- Define experiments as YAML
- Runs locally or in CI/CD

**3. Gremlin** (Commercial)
- SaaS chaos platform
- Many failure modes
- Nice UI and reporting

**4. LitmusChaos** (Kubernetes)
- Chaos for K8s
- Pod killing, network chaos, resource exhaustion
- Good for cloud-native apps

**Sample Chaos Experiment** (Chaos Toolkit):
```yaml
title: What happens if recommendation service is slow?
description: Inject 5-second latency, verify graceful degradation

steady-state-hypothesis:
  title: Homepage loads in < 2 seconds
  probes:
    - type: probe
      name: homepage-response-time
      tolerance: [0, 2000]  # milliseconds

method:
  - type: action
    name: inject-latency
    provider:
      type: process
      path: tc
      arguments: "qdisc add dev eth0 root netem delay 5000ms"
  
  - type: probe
    name: verify-homepage-still-fast
    tolerance: [0, 2500]  # Allow slight degradation
    
  - type: action
    name: remove-latency
    provider:
      type: process
      path: tc
      arguments: "qdisc del dev eth0 root"

rollbacks:
  - type: action
    name: cleanup
    provider:
      type: process
      path: tc
      arguments: "qdisc del dev eth0 root"
```

### Credible Sources:
- **"Chaos Engineering"** - Netflix Tech Blog (original articles)
- **"Chaos Engineering: System Resiliency in Practice"** - Casey Rosenthal & Nora Jones (O'Reilly)
- **Principles of Chaos Engineering**: https://principlesofchaos.org/
- **Gremlin Blog**: https://www.gremlin.com/community/tutorials/

---

## 🎯 Week 11 Practice Exercises

### Exercise 1: Implement Resilience Patterns
**Scenario**: Payment service integration

**Requirements**:
- Payment API (external, sometimes slow/unavailable)
- Must not bring down your application
- Graceful degradation required

**Tasks**:
1. Implement circuit breaker
2. Add retry with exponential backoff
3. Set appropriate timeouts
4. Separate thread pool (bulkhead)
5. Fallback strategy (save order, process payment later)

### Exercise 2: Design Chaos Experiment
**Scenario**: E-commerce platform

**Services**:
- Web frontend
- API gateway
- Product service
- Cart service
- Payment service
- Inventory service

**Tasks**:
1. Design 5 chaos experiments
2. Define expected steady state
3. What failures to inject?
4. What to observe?
5. How to gradually increase chaos?

### Exercise 3: Failure Mode Analysis
**Scenario**: Your current system

**Tasks**:
1. List all external dependencies
2. For each, what if it:
   - Becomes slow (5s response)
   - Becomes unavailable
   - Returns wrong data
3. Design resilience for each scenario
4. Implement and test

---

## 📚 Week 11 Credible Resources

### Must-Read
1. **"Release It!"** - Michael Nygard
   - *The bible of resilient systems*
   - Patterns and antipatterns
   - Real war stories

2. **"Site Reliability Engineering"** - Google SRE Book
   - Free online: https://sre.google/sre-book/table-of-contents/
   - Chapter 22: Addressing Cascading Failures
   - Chapter 26: Data Integrity

3. **"Chaos Engineering"** - Casey Rosenthal & Nora Jones

### Blogs
1. **Netflix Tech Blog**: "Chaos Engineering Upgraded"
2. **AWS Architecture Blog**: "Chaos Engineering on AWS"
3. **Microsoft Azure**: "Advancing Resilience Through Chaos Engineering"

### Videos
1. **AWS re:Invent**: "From Chaos to Resilience"
2. **Velocity Conference**: "Chaos Engineering at Netflix"

---

# Week 12: Microservices Architecture

## 🏗️ Breaking the Monolith

**Analogy**: Monolith is like a medieval castle (one big structure). Microservices are like a modern city (many independent buildings).

**Practical Wisdom**:
> "I've seen more companies fail from premature microservices than from staying monolithic too long. Microservices solve organizational problems, not technical ones. If you're a 5-person startup, you don't need microservices. If you're a 500-person company with 50 teams, you do. Know when to make the transition!"

---

## 🎭 Topic 1: Monolith vs Microservices

### The Monolith

**Structure**:
```
Single Codebase
├── User Module
├── Product Module
├── Order Module
├── Payment Module
└── Shipping Module

One deployment unit
Shared database
All code in same process
```

**Pros**:
- ✓ Simple (one codebase, one deployment)
- ✓ Easy testing (everything together)
- ✓ No network latency (in-process calls)
- ✓ Strong consistency (single database)
- ✓ Easy debugging (stack traces cross module boundaries)

**Cons**:
- ✗ Coupling (change one thing, test everything)
- ✗ Single scaling unit (can't scale just orders)
- ✗ Slow builds (entire app rebuilds)
- ✗ Technology lock-in (one language, framework)
- ✗ Large team coordination overhead

**Real Story: My First Monolith**

```
Startup with 5 engineers
Monolithic Rails app
10,000 LOC

Beautiful! Everything worked great:
- Deploy in 2 minutes
- Easy to test
- Fast development

3 years later: 50 engineers, 500,000 LOC
Nightmare:
- 45-minute build times
- Deploy every 2 weeks (fear of breaking things)
- 10 teams stepping on each other's toes
- Can't upgrade Rails (too risky)

Time to split into microservices!
```

### Microservices

**Structure**:
```
Independent Services:
├── User Service (Node.js)
│   ├── User DB
│   └── API: /api/users
├── Product Service (Python)
│   ├── Product DB
│   └── API: /api/products
├── Order Service (Java)
│   ├── Order DB
│   └── API: /api/orders
└── Payment Service (Go)
    ├── Payment DB
    └── API: /api/payments
```

**Pros**:
- ✓ Independent deployment (deploy orders without touching products)
- ✓ Independent scaling (scale popular services more)
- ✓ Technology diversity (best tool for each job)
- ✓ Team autonomy (each team owns their service)
- ✓ Fault isolation (one service down, others work)

**Cons**:
- ✗ Complexity (distributed systems are hard!)
- ✗ Network latency (services talk over network)
- ✗ Eventual consistency (distributed data)
- ✗ Distributed debugging (requests span services)
- ✗ Operational overhead (deploy 50 services vs 1)

**When to Use Microservices**:
```
✓ Large team (25+ engineers)
✓ Clear domain boundaries
✓ Need independent scaling
✓ Different services need different tech
✓ High availability requirements
✓ Mature DevOps culture

✗ Small team (< 10 engineers)
✗ Unclear requirements
✗ Limited ops expertise
✗ Premature optimization
✗ Tight coupling between features
```

**Practical Wisdom**:
> "My rule: Start with a well-structured monolith. Use modules, interfaces, clear boundaries. When team grows past 10-15 engineers, extract one service (the most isolated one). Learn from that. Extract more gradually. Netflix took 7 years to fully decompose their monolith. It's a journey, not a sprint!"

### The Modular Monolith (The Best of Both?)

**Structure**:
```
Single Deployment, but Modular:

Monolith Codebase
├── User Module (strict boundaries, own DB tables)
├── Product Module (independent, clear API)
├── Order Module (loosely coupled)
└── Payment Module (enforced isolation)

Benefits:
- Simple deployment (like monolith)
- Team independence (like microservices)
- Can extract to microservice later
```

**Real Example: Shopify**

```
Shopify has a modular monolith:
- 50+ internal modules
- Each module owned by a team
- Clear APIs between modules
- Same deployment, but isolated code

Benefits:
- Team autonomy (like microservices)
- Simple operations (like monolith)
- Gradual extraction when needed

Lesson: You don't need microservices for team independence!
```

**Practical Wisdom**:
> "If I could go back, I'd build a modular monolith instead of jumping to microservices. We spent 2 years splitting our monolith, then another year fixing distributed systems issues. A well-structured monolith would have been faster and simpler. Only extract services when you have a good reason!"

---

## 🌐 Topic 2: Microservices Patterns

### 1. API Gateway

**Problem**: Clients need to call many services
```
Mobile App needs:
- User info (User Service)
- Product list (Product Service)
- Cart (Cart Service)
- Recommendations (Recommendation Service)

Without gateway:
- 4 separate requests from mobile app
- Need to know all service URLs
- Each service must handle auth
- If service moves, update all clients
```

**Solution: API Gateway**
```
Mobile App
    ↓
[API Gateway]
    ├─> User Service
    ├─> Product Service
    ├─> Cart Service
    └─> Recommendation Service

Gateway handles:
- Routing
- Authentication
- Rate limiting
- Request aggregation
- Protocol translation (REST → gRPC)
```

**Backend for Frontend (BFF) Pattern**:
```
[Web App] → [Web BFF] → Services
[Mobile App] → [Mobile BFF] → Services
[Partner API] → [Partner BFF] → Services

Each client type gets optimized gateway
```

**Real Example: Netflix**:
```
Netflix has different gateways for:
- TV apps (need large images, 4K metadata)
- Mobile apps (need small images, bandwidth-optimized)
- Web (desktop-optimized experience)

Each gateway aggregates differently based on client needs
```

**Implementation** (AWS API Gateway + Lambda):
```javascript
// API Gateway Lambda handler
exports.handler = async (event) => {
    const userId = event.requestContext.authorizer.userId;
    
    // Aggregate data from multiple services
    const [user, cart, recommendations] = await Promise.all([
        userService.getUser(userId),
        cartService.getCart(userId),
        recommendationService.get(userId)
    ]);
    
    return {
        statusCode: 200,
        body: JSON.stringify({
            user,
            cart,
            recommendations
        })
    };
};
```

### 2. Service Discovery

**Problem**: Services don't know where other services are
```
Order Service needs to call Payment Service
Where is Payment Service?
- 10.0.1.5:8080 (but what if it moves?)
- New instances added during scaling
- Instances fail and are replaced
```

**Solution: Service Registry**
```
[Service Registry (Consul/Eureka)]
├─ Payment Service: [10.0.1.5:8080, 10.0.1.6:8080]
├─ Order Service: [10.0.2.3:8080]
└─ User Service: [10.0.3.1:8080, 10.0.3.2:8080]

Services register on startup
Services query registry to find others
Registry health-checks services
```

**Client-Side Discovery**:
```python
# Order Service code
def process_payment(order):
    # Query service registry
    payment_instances = consul.get_healthy_instances("payment-service")
    
    # Load balance (e.g., round robin)
    payment_url = load_balance(payment_instances)
    
    # Call payment service
    response = requests.post(f"{payment_url}/charge", json=order)
    return response
```

**Server-Side Discovery** (with load balancer):
```
Order Service → [Load Balancer] → Payment Service instances
Load balancer queries registry
Simpler for clients
```

**Real Example: Kubernetes**:
```yaml
# Service definition
apiVersion: v1
kind: Service
metadata:
  name: payment-service
spec:
  selector:
    app: payment
  ports:
    - port: 80
      targetPort: 8080

# Other services just call:
# http://payment-service/charge
# Kubernetes DNS + service discovery handles the rest!
```

### 3. Saga Pattern (Distributed Transactions)

**Problem**: Need transaction across services
```
Order Flow:
1. Reserve inventory (Inventory Service)
2. Charge payment (Payment Service)
3. Create order (Order Service)
4. Send notification (Notification Service)

If step 3 fails, how to rollback step 1 and 2?
Can't use database transactions (different databases!)
```

**Solution: Saga Pattern**

**Choreography** (Event-based):
```
Order Service:
1. Publishes: "OrderPlaced"

Inventory Service:
2. Listens: "OrderPlaced"
3. Reserves inventory
4. Publishes: "InventoryReserved"

Payment Service:
5. Listens: "InventoryReserved"
6. Charges payment
7. Publishes: "PaymentCharged"

If payment fails:
8. Publishes: "PaymentFailed"
9. Inventory Service listens: "PaymentFailed"
10. Releases inventory (compensation)
```

**Orchestration** (Coordinator):
```python
class OrderSaga:
    def execute(self, order):
        # Track state
        state = {
            'inventory_reserved': False,
            'payment_charged': False,
            'order_created': False
        }
        
        try:
            # Step 1: Reserve inventory
            inventory_service.reserve(order.items)
            state['inventory_reserved'] = True
            
            # Step 2: Charge payment
            payment_service.charge(order.total)
            state['payment_charged'] = True
            
            # Step 3: Create order
            order_service.create(order)
            state['order_created'] = True
            
            return "Success"
            
        except Exception as e:
            # Compensate in reverse order
            self.compensate(state, order)
            raise e
    
    def compensate(self, state, order):
        # Rollback step 2
        if state['payment_charged']:
            payment_service.refund(order.total)
        
        # Rollback step 1
        if state['inventory_reserved']:
            inventory_service.release(order.items)
```

**Practical Wisdom**:
> "I've implemented both saga patterns. Choreography is simpler initially but becomes spaghetti with many services. Orchestration is more complex but easier to understand and debug. For critical flows (payments, orders), use orchestration. For simple flows (notifications), use choreography."

### 4. Event Sourcing

**Traditional Approach**:
```
Store current state:
User table: {id: 123, balance: $100}

Can't answer:
- How did balance become $100?
- When did it change?
- Can we rollback?
```

**Event Sourcing Approach**:
```
Store all events:
Event 1: UserCreated(id=123, initial_balance=$0)
Event 2: DepositMade(id=123, amount=$50)
Event 3: DepositMade(id=123, amount=$70)
Event 4: WithdrawalMade(id=123, amount=$20)

Current state = replay all events
Balance = $0 + $50 + $70 - $20 = $100

Benefits:
- Full audit trail
- Time travel (state at any point)
- Replay events for debugging
- Build new projections (views) from events
```

**Real Example: Banking**:
```
Events:
- AccountOpened
- MoneyDeposited
- MoneyWithdrawn
- InterestApplied
- FeesCharged

From events, build projections:
- Current Balance
- Monthly Statement
- Tax Report
- Fraud Analysis

All derived from same event stream!
```

**Challenge: Event Versioning**:
```
Event v1: {type: "UserCreated", name: "John Doe"}
Event v2: {type: "UserCreated", firstName: "John", lastName: "Doe"}

Need to handle both versions when replaying!
```

**Practical Wisdom**:
> "Event sourcing is powerful but complex. I use it for financial systems (need audit trail) and collaborative systems (need undo/redo). For CRUD apps, it's overkill. Start with traditional approach, add event sourcing only when you need its benefits!"

---

## 🎯 Week 12 Practice Exercises

### Exercise 1: Monolith to Microservices
**Scenario**: E-commerce monolith

**Current**:
- 100K LOC
- 20 engineers
- Deploy every 2 weeks
- Single Rails app

**Tasks**:
1. Identify service boundaries
2. Design extraction strategy
3. Handle data migration
4. Plan phased rollout
5. What to extract first?

### Exercise 2: Design API Gateway
**Scenario**: Mobile banking app

**Services**:
- Auth Service
- Account Service
- Transaction Service
- Bill Pay Service
- Notifications Service

**Tasks**:
1. Design gateway API
2. Aggregation endpoints
3. Authentication strategy
4. Rate limiting
5. Mobile vs Web BFF differences

### Exercise 3: Implement Saga
**Scenario**: Travel booking

**Steps**:
1. Book flight
2. Book hotel
3. Reserve rental car
4. Charge credit card

**Tasks**:
- Design saga (orchestration or choreography?)
- Compensation logic for each step
- Handle partial failures
- Implement idempotency

---

## 📚 Week 12 Credible Resources

### Must-Read
1. **"Building Microservices"** - Sam Newman
   - *The definitive guide*
   - 2nd edition (2021) covers modern patterns

2. **"Microservices Patterns"** - Chris Richardson
   - Saga pattern
   - Event sourcing
   - CQRS
   - All major patterns

3. **"Monolith to Microservices"** - Sam Newman
   - How to migrate safely
   - Real-world strategies

### Blogs
1. **Martin Fowler**: "Microservices" (original article)
2. **Uber Engineering**: "Domain-Oriented Microservice Architecture"
3. **Spotify Engineering**: "Backstage and Service Catalog"
4. **Netflix Tech Blog**: "Microservices at Netflix"

### Videos
1. **Sam Newman**: "Monolith Decomposition Patterns"
2. **Chris Richardson**: "Microservices Patterns"
3. **Martin Fowler**: "Microservices" (original talk)

---

## 💡 Senior Architect's Phase 3 Summary

### The Wisdom Collected

**Week 9: Database Scaling**
> "Replication is your first line of defense. Sharding is your nuclear option. Don't shard prematurely!"

> "Resharding is so expensive, Instagram went from 0 to 100M users without doing it. Pre-shard into logical shards from day one!"

**Week 10: CAP Theorem**
> "CAP isn't 'pick two.' When network partitions happen (and they will), you pick Consistency OR Availability. Know your business requirements!"

> "PACELC is more useful than CAP. You're deciding normal-case behavior too, not just partition behavior!"

**Week 11: Resilience**
> "The best engineers are pessimists. Design for failure, not success. Everything will fail!"

> "Chaos engineering found and fixed dozens of failures BEFORE they affected users. Fail in staging, not production!"

> "Every network call MUST have a timeout. No exceptions. I've seen production outages from missing timeouts!"

**Week 12: Microservices**
> "Start with well-structured monolith. When team grows past 10-15 engineers, extract gradually. It's a journey, not a sprint!"

> "Microservices solve organizational problems, not technical ones. 5-person startup doesn't need them. 500-person company does!"

### The Evolution Path

**Phase 1** (Foundation): Learned the pieces
- Scalability, databases, APIs, networking

**Phase 2** (Building Blocks): Learned the tools  
- Caching, load balancing, async, CDN

**Phase 3** (Advanced): Learned the patterns
- Sharding, CAP, resilience, microservices

**Phase 4** (Coming Next): Real-world systems
- Putting it all together
- Actual system designs
- Interview preparation

### Common Mistakes (That I've Made!)

**Database Scaling**:
- ✗ Premature sharding (over-engineered from day one)
- ✗ Forgetting replication lag (users see stale data)
- ✗ Not planning for resharding (painted into corner)
- ✓ Start simple, scale when needed
- ✓ Monitor lag, handle with read-your-writes
- ✓ Pre-shard logically from day one

**Distributed Systems**:
- ✗ Assuming strong consistency everywhere (slow!)
- ✗ Not handling network partitions (split-brain)
- ✗ Implementing Paxos (too complex!)
- ✓ Use eventual consistency when possible
- ✓ Plan for partitions with CAP awareness
- ✓ Use Raft or off-the-shelf consensus

**Resilience**:
- ✗ No timeouts (systems hang forever)
- ✗ Retry without backoff (thundering herd)
- ✗ Shared thread pools (cascading failures)
- ✓ Timeout EVERYTHING
- ✓ Exponential backoff + jitter
- ✓ Bulkhead isolation

**Microservices**:
- ✗ Premature decomposition (distributed monolith)
- ✗ Sharing databases (coupling through data)
- ✗ Synchronous chains (latency multiplies)
- ✓ Start with modular monolith
- ✓ Database per service
- ✓ Async communication with events

---

**Phase 3 Complete! 🎉**

You're now an advanced system designer. You understand:
- How to scale databases to billions of records
- How distributed systems make trade-offs
- How to build resilient systems that survive failures
- How to decompose monoliths into microservices

**Next: Phase 4 - Real-World System Designs!**

This is where everything comes together. You'll design:
- URL Shortener
- Twitter/Instagram
- YouTube/Netflix
- Uber/Lyft
- WhatsApp/Slack

These are the systems you'll be asked to design in interviews!

---

*"Advanced concepts aren't about being clever. They're about making informed trade-offs. Strong consistency vs availability? Depends on your business. Microservices vs monolith? Depends on your team. Know the options, understand the trade-offs, choose wisely."*

**- Your Senior Architect Mentor**

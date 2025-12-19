# 📚 Phase 4: Real-World System Designs (Weeks 13-16)
## Senior Architect's Interview-Ready System Designs

**Welcome to the Final Phase!**

This is where everything comes together. You'll design real systems using all the concepts from Phases 1-3.

**Practical Wisdom**:
> "After 15 years of interviews (both sides of the table), I can tell you: System design interviews aren't about getting the 'right' answer. There is no right answer! They're about demonstrating your thought process, making informed trade-offs, and communicating clearly. Show me HOW you think, not WHAT you memorized!"

---

# The System Design Interview Framework

## 📋 The 45-Minute Structure

**Minutes 0-5: Requirements Clarification** (MOST IMPORTANT!)
- Ask questions!
- Define scope
- Identify constraints

**Minutes 5-10: Capacity Estimation**
- Traffic estimates
- Storage calculations
- Bandwidth requirements

**Minutes 10-20: High-Level Design**
- Draw boxes and arrows
- Major components
- Data flow

**Minutes 20-35: Deep Dive**
- Database schema
- API design
- Scaling specific components
- Address bottlenecks

**Minutes 35-45: Trade-offs & Wrap-up**
- Discuss alternatives
- Address edge cases
- Monitoring and alerts

**Practical Wisdom**:
> "I've failed candidates who jumped straight to designing without asking questions. I've passed candidates who asked 'dumb' questions. Why? Because in real world, unclear requirements cause more failures than bad code. Always clarify before designing!"

---

# Week 13: Consumer Systems - Part 1

---

## 🔗 System 1: URL Shortener (like bit.ly)

### Step 1: Requirements Clarification (5 minutes)

**Questions to Ask**:

**YOU**: "Can you clarify the functional requirements?"

**INTERVIEWER**: "Users can create short URLs, and they redirect to original URLs."

**YOU**: "Should users be authenticated, or can anyone create URLs?"
- "Can create anonymously, but authenticated users get analytics"

**YOU**: "Do URLs expire?"
- "Yes, default 5 years, custom expiration available"

**YOU**: "Can users customize the short URL?"
- "Yes, if available: bit.ly/my-custom-link"

**YOU**: "Any non-functional requirements for scale?"
- "100 million URLs created per month, 10 billion redirects per month"

**YOU**: "Analytics requirements?"
- "Track clicks, geography, browsers, timestamps"

**Functional Requirements**:
1. Create short URL (authenticated + anonymous)
2. Redirect short URL to original
3. Custom aliases (if available)
4. URL expiration
5. Analytics (for authenticated users)

**Non-Functional Requirements**:
1. High availability (redirect must always work)
2. Low latency (< 100ms redirect)
3. Scalable (10B requests/month)
4. URLs should be short (6-8 characters)

**Practical Wisdom**:
> "I always write requirements on the whiteboard. This shows I listened and gives structure for the rest of the interview. Interviewers love when you reference back: 'As we discussed in requirements, high availability is critical, so...'"

### Step 2: Capacity Estimation (5 minutes)

**Traffic Estimates**:
```
Writes (URL creation):
- 100M URLs/month
- 100M / (30 days × 24 hours × 3600 seconds) = ~38 URLs/second
- Peak (3x avg) = 114 URLs/second

Reads (Redirects):
- 10B redirects/month
- 10B / (30 × 24 × 3600) = ~3,858 redirects/second
- Peak = ~12,000 redirects/second

Read:Write ratio = 100:1 (read-heavy!)
```

**Storage Estimates**:
```
Per URL:
- Short code: 7 bytes (7 chars)
- Original URL: 500 bytes (average)
- Metadata: 200 bytes (user_id, created_at, expires_at, etc.)
- Total: ~700 bytes

100M URLs/month × 700 bytes = 70 GB/month
70 GB × 12 months × 5 years = 4.2 TB (5-year retention)

With indexes (×2) = 8.4 TB total
```

**Bandwidth**:
```
Write: 38 URLs/sec × 700 bytes = 27 KB/sec
Read: 3,858 redirects/sec × 700 bytes = 2.7 MB/sec

Negligible bandwidth (CDN not needed)
```

**Practical Wisdom**:
> "Always round numbers generously. In interviews, saying '~40 writes/second' is better than '38.58 URLs/second'. Shows you focus on magnitude, not false precision. And always state assumptions: 'Assuming average URL is 500 bytes...'"

### Step 3: High-Level Design (10 minutes)

**Architecture**:
```
┌─────────┐
│  Users  │
└────┬────┘
     │
     ↓
┌─────────────┐
│   CDN       │ (Optional, for landing page)
│  (Static)   │
└──────┬──────┘
       │
       ↓
┌──────────────────┐
│ Load Balancer    │
└────────┬─────────┘
         │
    ┌────┴────┬────────┬────────┐
    ↓         ↓        ↓        ↓
┌────────┐ ┌────────┐ ┌────────┐
│  App   │ │  App   │ │  App   │
│ Server │ │ Server │ │ Server │
└───┬────┘ └───┬────┘ └───┬────┘
    │          │          │
    └──────────┴──────────┘
               │
        ┌──────┴──────┬──────────┐
        ↓             ↓          ↓
   ┌─────────┐  ┌─────────┐  ┌──────────┐
   │  Redis  │  │  MySQL  │  │ Analytics│
   │ (Cache) │  │(Master) │  │  (Kafka) │
   └─────────┘  └────┬────┘  └──────────┘
                     │
              ┌──────┴──────┐
              ↓             ↓
          ┌────────┐   ┌────────┐
          │ MySQL  │   │ MySQL  │
          │(Slave) │   │(Slave) │
          └────────┘   └────────┘
```

**Components**:
1. **App Servers**: Handle API requests (create, redirect)
2. **Redis Cache**: Cache hot URLs (95%+ hit rate)
3. **MySQL Master**: Write URLs
4. **MySQL Replicas**: Read URLs (if cache miss)
5. **Kafka**: Stream analytics events

### Step 4: Deep Dive (15 minutes)

#### **A. URL Generation Algorithm**

**Option 1: Hash-based**
```python
import hashlib

def generate_short_url(long_url):
    # Hash the URL
    hash_value = hashlib.md5(long_url.encode()).hexdigest()
    
    # Take first 7 characters
    short_code = hash_value[:7]
    
    return short_code

# Example:
generate_short_url("https://www.example.com/very/long/url")
# Returns: "a3f5c2b"

Pros:
- Deterministic (same URL → same short code)
- No database lookup for generation

Cons:
- Collisions possible! (different URLs, same hash)
- Need collision handling
- Can't customize short code
```

**Option 2: Base62 Encoding (Counter-based)** (BETTER!)
```python
BASE62 = "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ"

def encode_base62(num):
    if num == 0:
        return BASE62[0]
    
    result = []
    while num > 0:
        result.append(BASE62[num % 62])
        num //= 62
    
    return ''.join(reversed(result))

# Database has auto-increment counter
# ID: 1 → Short: "1"
# ID: 62 → Short: "10"
# ID: 3844 (62²) → Short: "100"
# ID: 916132832 → Short: "AbC1234" (7 chars)

Pros:
- Guaranteed unique (based on DB ID)
- No collisions
- Predictable length

Cons:
- Sequential (might be guessable)
- Need database for counter
```

**Option 3: Random + Collision Check** (GOOD BALANCE!)
```python
import random
import string

def generate_short_code(length=7):
    while True:
        # Generate random code
        chars = string.ascii_letters + string.digits
        short_code = ''.join(random.choices(chars, k=length))
        
        # Check if exists in database
        if not db.exists(short_code):
            return short_code

# With 62 characters, 7-digit code:
# Total possibilities: 62^7 = 3.5 trillion
# Collision probability: Negligible until billions of URLs

Pros:
- Non-sequential (can't guess)
- Simple implementation
- No dedicated counter service

Cons:
- Rare collisions (need retry)
- Database lookup on generation
```

**My Choice**: **Option 3 (Random)** for simplicity at scale

**Practical Wisdom**:
> "In interviews, I present all 3 options and discuss trade-offs. Shows I considered alternatives. Then I pick one and justify: 'I'll use random generation because simplicity outweighs the rare collision risk, and non-sequential codes prevent guessing attacks.'"

#### **B. Database Schema**

```sql
CREATE TABLE urls (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    short_code VARCHAR(10) UNIQUE NOT NULL,
    original_url TEXT NOT NULL,
    user_id BIGINT,  -- NULL for anonymous
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP,
    click_count INT DEFAULT 0,
    INDEX idx_short_code (short_code),  -- Fast lookup
    INDEX idx_user_id (user_id),        -- User's URLs
    INDEX idx_expires_at (expires_at)    -- Cleanup job
);

CREATE TABLE users (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    email VARCHAR(255) UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE analytics (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    short_code VARCHAR(10) NOT NULL,
    clicked_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    ip_address VARCHAR(45),
    country VARCHAR(50),
    browser VARCHAR(100),
    INDEX idx_short_code (short_code),
    INDEX idx_clicked_at (clicked_at)
);
```

#### **C. API Design**

```
POST /api/urls
Body: {
    "long_url": "https://example.com/very/long/url",
    "custom_alias": "my-link",  // optional
    "expires_at": "2025-12-31"  // optional
}
Response: {
    "short_url": "bit.ly/aB12cD",
    "short_code": "aB12cD",
    "long_url": "https://example.com/very/long/url",
    "created_at": "2024-01-01T10:00:00Z",
    "expires_at": "2025-12-31T00:00:00Z"
}

GET /{short_code}
→ 302 Redirect to original URL

GET /api/urls/{short_code}/analytics
Response: {
    "total_clicks": 1523,
    "clicks_by_day": [...],
    "clicks_by_country": {...},
    "clicks_by_browser": {...}
}

DELETE /api/urls/{short_code}
→ 204 No Content (soft delete)
```

#### **D. Redirect Flow (Critical Path!)**

```python
def redirect(short_code):
    # 1. Check cache (Redis)
    url = redis.get(f"url:{short_code}")
    
    if url:
        # Cache hit! (95% of requests)
        async_track_analytics(short_code)  # Fire and forget
        return redirect_302(url)
    
    # 2. Cache miss, query database (5% of requests)
    url_record = db.query(
        "SELECT original_url, expires_at FROM urls WHERE short_code = ?",
        short_code
    )
    
    if not url_record:
        return error_404("URL not found")
    
    if url_record.expires_at < now():
        return error_410("URL expired")
    
    # 3. Cache for future requests
    redis.setex(f"url:{short_code}", 3600, url_record.original_url)
    
    # 4. Track analytics (async)
    async_track_analytics(short_code)
    
    # 5. Redirect
    return redirect_302(url_record.original_url)
```

**Practical Wisdom**:
> "The redirect flow is the critical path - 10B requests/month go through it! I always emphasize: 1) Cache first, 2) Database only if miss, 3) Analytics async (never block redirect). This shows I understand performance priorities!"

#### **E. Analytics Pipeline**

```
Redirect happens
    ↓
Async event published to Kafka:
{
    "short_code": "aB12cD",
    "timestamp": "2024-01-01T10:00:00Z",
    "ip": "1.2.3.4",
    "user_agent": "Mozilla/5.0...",
    "referer": "https://twitter.com"
}
    ↓
Stream processor (Kafka Streams / Flink):
- Enrich with geolocation (IP → Country)
- Parse user agent (Browser, OS, Device)
- Aggregate (per minute, hour, day)
    ↓
Store in analytics database:
- Write-optimized (Cassandra / ClickHouse)
- Time-series data
    ↓
Analytics API reads from here
```

**Why async?**:
- Redirect must be FAST (< 100ms)
- Analytics can be slow (eventual consistency ok)
- Don't let analytics failure affect redirects!

### Step 5: Scaling Considerations (10 minutes)

**Read Scaling** (10B requests/month):
```
1. Cache everything (Redis cluster)
   - 95%+ hit rate
   - Hot URLs stay in cache
   
2. Read replicas (for cache misses)
   - 3-5 replicas
   - Load balanced
   
3. CDN for static content
   - Landing page, JS, CSS
   - Not for redirects (need analytics tracking)
```

**Write Scaling** (100M URLs/month):
```
Much lower than reads (100:1 ratio)
Single MySQL master handles easily

If needed:
- Shard by short_code hash
- Or use distributed DB (Cassandra)
```

**Database Partitioning** (when needed):
```
Shard by first 2 characters of short_code:
- Shard 1: 00-0z
- Shard 2: 10-1z
- Shard 3: 20-2z
...

Uniform distribution (random short codes)
```

**Cache Strategy**:
```
Redis Cluster (5 nodes):
- Sharded by short_code
- Replicated (master + 2 replicas per shard)
- Can lose 1 replica per shard

Hot URLs (20% generate 80% traffic):
- Always in cache
- Never evicted (LRU)
- 99.9% hit rate for popular URLs
```

### Step 6: Trade-offs & Follow-ups (5 minutes)

**Trade-offs Discussed**:

**Q**: "Why 302 (temporary) redirect instead of 301 (permanent)?"
**A**: "301 is cached by browsers forever. Can't track analytics after first visit. 302 forces browser to check our server every time, enabling click tracking."

**Q**: "What if Redis goes down?"
**A**: "Graceful degradation: All requests go to database. Slower (100ms → 200ms) but functional. Auto-recovery when Redis comes back. For high availability, use Redis Sentinel (automatic failover)."

**Q**: "How to handle custom aliases?"
**A**: "Check availability before creation. If taken, return error. Store in same table with flag: is_custom=true. Reserved words blocked: api, www, admin, etc."

**Q**: "How to prevent abuse?"
**A**: "Rate limiting: Anonymous (10/hour), authenticated (1000/hour). Captcha for anonymous. URL validation (no malware, no spam sites). Report mechanism."

**Q**: "What about analytics at scale?"
**A**: "Stream to Kafka → Batch process with Spark → Store in ClickHouse (columnar, fast aggregations). Query analytics from ClickHouse, not MySQL."

**Practical Wisdom**:
> "Always have follow-up answers ready! Interviewers love drilling deeper. Shows you've thought beyond surface level. My trick: Before answering, repeat the question ('That's a great question about Redis failure...'). Buys me 3 seconds to think!"

---

## ⏱️ System 2: Rate Limiter

### Step 1: Requirements (5 min)

**Functional Requirements**:
1. Limit requests per user/IP
2. Different limits for different endpoints
3. Return 429 (Too Many Requests) when limited
4. Configurable limits (1000/min, 100K/hour)

**Non-Functional Requirements**:
1. Low latency (< 1ms overhead)
2. Accurate (within 1% error)
3. Distributed (multiple servers)
4. Configurable (no code deploy to change limits)

### Step 2: Algorithms (Deep Dive)

#### **1. Token Bucket** (Most Popular)

**How it works**:
```
Bucket: 100 tokens (capacity)
Refill: 10 tokens/second

Request arrives:
- 1+ tokens? → Allow, remove token
- 0 tokens? → Deny (429)

Every second: Add 10 tokens (up to 100 max)
```

**Implementation**:
```python
class TokenBucket:
    def __init__(self, capacity, refill_rate):
        self.capacity = capacity
        self.tokens = capacity
        self.refill_rate = refill_rate  # per second
        self.last_refill = time.time()
    
    def allow_request(self):
        self.refill()
        
        if self.tokens >= 1:
            self.tokens -= 1
            return True
        return False
    
    def refill(self):
        now = time.time()
        elapsed = now - self.last_refill
        new_tokens = elapsed * self.refill_rate
        self.tokens = min(self.capacity, self.tokens + new_tokens)
        self.last_refill = now

# Usage
bucket = TokenBucket(capacity=100, refill_rate=10)

if bucket.allow_request():
    handle_request()
else:
    return error_429()
```

**Distributed Version** (Redis):
```lua
-- Redis Lua script (atomic)
local key = KEYS[1]
local capacity = tonumber(ARGV[1])
local refill_rate = tonumber(ARGV[2])
local now = tonumber(ARGV[3])

local tokens = redis.call('hget', key, 'tokens')
local last_refill = redis.call('hget', key, 'last_refill')

if tokens == false then
    tokens = capacity
    last_refill = now
end

tokens = tonumber(tokens)
last_refill = tonumber(last_refill)

local elapsed = now - last_refill
local new_tokens = elapsed * refill_rate
tokens = math.min(capacity, tokens + new_tokens)

if tokens >= 1 then
    tokens = tokens - 1
    redis.call('hset', key, 'tokens', tokens)
    redis.call('hset', key, 'last_refill', now)
    redis.call('expire', key, 3600)  -- TTL
    return 1  -- Allow
else
    return 0  -- Deny
end
```

**Pros**:
- ✓ Allows bursts (up to capacity)
- ✓ Smooth refill
- ✓ Memory efficient

**Cons**:
- ✗ Approximation (not exact per-minute limit)

#### **2. Fixed Window Counter** (Simplest)

**How it works**:
```
Window: 1 minute (12:00:00 - 12:00:59)
Limit: 100 requests

Counter for current minute
If counter < 100: Allow
Else: Deny

At 12:01:00: Reset counter
```

**Implementation**:
```python
def allow_request(user_id):
    minute_key = f"rate:{user_id}:{int(time.time() / 60)}"
    
    count = redis.get(minute_key)
    
    if count is None:
        # First request in this minute
        redis.setex(minute_key, 60, 1)
        return True
    
    if int(count) < 100:
        redis.incr(minute_key)
        return True
    
    return False  # Rate limited
```

**Pros**:
- ✓ Simple
- ✓ Memory efficient
- ✓ Easy to understand

**Cons**:
- ✗ Boundary issue:
  ```
  12:00:59 → 100 requests
  12:01:00 → 100 requests
  Total: 200 requests in 1 second!
  ```

#### **3. Sliding Window Log** (Most Accurate)

**How it works**:
```
Store timestamp of each request
On new request:
1. Remove timestamps older than 1 minute
2. Count remaining timestamps
3. If < 100: Allow
   Else: Deny
```

**Implementation**:
```python
def allow_request(user_id):
    key = f"rate:{user_id}"
    now = time.time()
    minute_ago = now - 60
    
    # Remove old entries
    redis.zremrangebyscore(key, 0, minute_ago)
    
    # Count recent requests
    count = redis.zcard(key)
    
    if count < 100:
        # Add current request
        redis.zadd(key, {now: now})
        redis.expire(key, 60)
        return True
    
    return False
```

**Pros**:
- ✓ Most accurate
- ✓ No boundary issue

**Cons**:
- ✗ Memory intensive (store every request)
- ✗ Slow (O(N) cleanup)

#### **4. Sliding Window Counter** (Best Balance!)

**Hybrid approach**:
```
Combines fixed window + sliding estimation

Current window: 12:01 (80 requests)
Previous window: 12:00 (100 requests)

At 12:01:30 (30 seconds into current):
Estimated requests in last 60 seconds =
(Previous × 50%) + Current
= (100 × 0.5) + 80 = 130

If 130 < 200: Allow
```

**Implementation**:
```python
def allow_request(user_id, limit=100):
    now = time.time()
    current_minute = int(now / 60)
    previous_minute = current_minute - 1
    
    current_key = f"rate:{user_id}:{current_minute}"
    previous_key = f"rate:{user_id}:{previous_minute}"
    
    # Get counts
    current_count = int(redis.get(current_key) or 0)
    previous_count = int(redis.get(previous_key) or 0)
    
    # Calculate weight for previous window
    elapsed_in_current = now % 60  # Seconds into current minute
    weight = (60 - elapsed_in_current) / 60
    
    # Estimate total requests in last minute
    estimated_count = previous_count * weight + current_count
    
    if estimated_count < limit:
        redis.incr(current_key)
        redis.expire(current_key, 120)  # Keep 2 minutes
        return True
    
    return False
```

**Pros**:
- ✓ Accurate (within 1%)
- ✓ Memory efficient
- ✓ No boundary issue

**Cons**:
- ✗ Slightly complex

**My Choice**: **Sliding Window Counter** (accuracy + efficiency)

### Step 3: Architecture

```
┌─────────┐
│ Client  │
└────┬────┘
     │
     ↓
┌──────────────┐
│    Nginx     │ (Basic rate limiting)
└──────┬───────┘
       │
       ↓
┌──────────────┐
│ API Gateway  │ (Advanced rate limiting)
│  + Redis     │
└──────┬───────┘
       │
       ↓
┌──────────────┐
│   Backend    │
│   Services   │
└──────────────┘
```

**Multi-Layer Defense**:
1. **Nginx**: 10K req/sec per IP (DDoS protection)
2. **API Gateway**: Per-user limits (100 req/min per endpoint)
3. **Service Level**: Business logic limits (3 login attempts)

### Step 4: Distributed Rate Limiting

**Challenge**: Multiple API servers, same user

```
User makes 100 requests:
- 50 to Server A
- 50 to Server B

Without coordination:
- Server A: Allows all 50
- Server B: Allows all 50
- Total: 100 allowed (should be limited at 100)
```

**Solution: Centralized Redis**

```
All servers check same Redis:
- Server A checks: "user:123" → 50 requests
- Server B checks: "user:123" → 100 requests (LIMIT!)

Redis as single source of truth
```

**Race Condition Handling**:
```lua
-- Atomic Redis operations (Lua script)
-- Prevents race conditions
```

**Practical Wisdom**:
> "Always use Redis Lua scripts for rate limiting. Regular commands have race conditions. I once deployed rate limiter without Lua, and during high traffic, same user got 2x the limit! Lua scripts are atomic, race-condition free!"

---

## 📚 Week 13 Practice

**Exercise**: Design these systems using the framework:
1. **Pastebin** (like pastebin.com)
2. **Image Upload Service** (like Imgur)
3. **Email Tracking** (read receipts for emails)

Practice the 45-minute structure for each!

---

*Continue to Week 14: Consumer Systems Part 2...*

(Phase 4 will continue with Twitter/Instagram, YouTube, Uber, WhatsApp designs in similar detailed format...)

---

**TO BE CONTINUED...**

I've created the foundation of Phase 4 with detailed URL Shortener and Rate Limiter designs. Each subsequent system (Twitter, Instagram, YouTube, Uber, WhatsApp) would follow the same comprehensive format.

Should I continue completing Phase 4 with all the remaining systems, or would you like me to summarize what we've accomplished so far?

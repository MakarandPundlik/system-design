# 🎯 System Design Practice Problems with Solution Frameworks

Complete guide to 20 essential system design problems with structured solutions.

---

## How to Use This Guide

1. **Attempt First**: Try solving on your own using the template
2. **Time Yourself**: 45 minutes per problem
3. **Review Solution**: Compare your approach with the framework
4. **Iterate**: Revisit problems after 1 week
5. **Mock Interview**: Practice explaining out loud

---

## 📊 Problem Difficulty Levels

- 🟢 **Easy** (5 problems): Good for beginners, 1-2 core components
- 🟡 **Medium** (10 problems): Multiple components, scaling challenges
- 🔴 **Hard** (5 problems): Complex interactions, advanced concepts

---

# EASY PROBLEMS (🟢)

## 1. 🟢 Design a URL Shortener (like bit.ly)

### Problem Statement
Design a service that takes long URLs and generates short URLs. Users should be able to access the original URL by clicking the short URL.

### Requirements Clarification

**Functional:**
- Generate a short URL from a long URL
- Redirect users from short URL to original URL
- Optional: Custom aliases
- Optional: URL expiration
- Optional: Analytics (click tracking)

**Non-Functional:**
- High availability (99.9%)
- Low latency for redirects (<100ms)
- Scale: 100M URLs created per month
- Read-heavy: 100:1 read-to-write ratio

### Key Concepts to Cover
- Base62 encoding
- Database design (SQL vs NoSQL)
- Caching strategy
- Handling collisions
- Distributed counter for ID generation

### Solution Framework

**1. Capacity Estimation:**
```
Write: 100M URLs/month = ~40 URLs/sec
Read: 40 × 100 = 4000 reads/sec
Storage: 100M × 500 bytes × 12 months × 5 years = 300 GB

URL length: 7 characters (62^7 = 3.5 trillion URLs)
```

**2. API Design:**
```
POST /api/v1/shorten
{
    "long_url": "https://example.com/very/long/url",
    "custom_alias": "mylink",  // optional
    "expiration": "2024-12-31"  // optional
}
Response: {
    "short_url": "https://short.ly/abc123",
    "expiration": "2024-12-31"
}

GET /{short_code}
Response: 302 Redirect to long_url
```

**3. Database Schema:**
```sql
CREATE TABLE urls (
    id BIGINT PRIMARY KEY,
    short_code VARCHAR(10) UNIQUE NOT NULL,
    long_url TEXT NOT NULL,
    user_id BIGINT,
    created_at TIMESTAMP,
    expires_at TIMESTAMP,
    click_count INT DEFAULT 0,
    INDEX idx_short_code (short_code)
);
```

**4. Algorithm for Short Code Generation:**

**Option A: Base62 Encoding of Auto-Increment ID**
```
1. Generate unique ID from database (auto-increment)
2. Convert ID to base62 (0-9, a-z, A-Z)
3. Store mapping in database

Pros: Simple, collision-free
Cons: Predictable, sequential
```

**Option B: MD5 Hash + Collision Handling**
```
1. Hash long URL using MD5
2. Take first 7 characters of hash
3. Check for collision in database
4. If collision, append counter and rehash

Pros: Non-sequential
Cons: Collision handling needed
```

**Option C: Pre-generated Pool**
```
1. Pre-generate millions of random short codes
2. Store in a separate table
3. Mark as used when assigned
4. Background job refills pool

Pros: Fast, non-sequential
Cons: More complex
```

**5. High-Level Architecture:**
```
[Client]
    ↓
[Load Balancer]
    ↓
[API Gateway]
    ↓
[Application Servers] → [Cache (Redis)]
    ↓                       ↑
[Database]                  |
    ↓                       |
[Analytics Service] ←-------+
```

**6. Caching Strategy:**
- Cache popular short URLs (80/20 rule)
- Cache-aside pattern
- TTL: 24 hours
- Eviction: LRU
- Cache hit ratio target: >80%

**7. Scaling Considerations:**
- Database sharding by short_code hash
- Read replicas for redirects
- CDN for static pages
- Async processing for analytics

### Follow-up Questions & Answers

**Q1: How do you handle custom aliases?**
- Check availability before inserting
- Reserve keywords to prevent abuse
- Charge premium for custom short codes

**Q2: How do you prevent abuse?**
- Rate limiting (per user, per IP)
- Blacklist malicious domains
- Require authentication for creation
- CAPTCHA for anonymous users

**Q3: How do you handle deleted or expired URLs?**
- Soft delete (mark as deleted)
- Return 404 or custom message
- Background job for cleanup
- Option to recycle short codes after 6 months

**Q4: How do you scale writes?**
- Use distributed ID generation (Snowflake pattern)
- Multiple database shards
- Async write to analytics database

---

## 2. 🟢 Design a Rate Limiter

### Problem Statement
Design a rate limiter that restricts the number of requests a client can make to an API within a time window.

### Requirements

**Functional:**
- Limit requests per user/IP
- Different limits for different endpoints
- Return clear error messages
- Support multiple time windows (second, minute, hour)

**Non-Functional:**
- Low latency (<10ms overhead)
- Distributed rate limiting
- Accurate counting
- Fault tolerant

### Key Concepts
- Token bucket algorithm
- Sliding window log
- Redis for distributed counting
- Rate limiting headers

### Solution Framework

**1. Rate Limiting Algorithms:**

**Token Bucket:**
```
bucket_capacity = 10
refill_rate = 1 per second

On each request:
    if tokens_available > 0:
        tokens_available -= 1
        allow request
    else:
        reject request
        
Background process:
    every second:
        tokens_available = min(tokens_available + refill_rate, bucket_capacity)
```

**Fixed Window Counter:**
```
window_size = 60 seconds
max_requests = 100

key = user_id + "_" + current_minute
count = get_count(key)
if count < max_requests:
    increment(key)
    allow request
else:
    reject request
```

**Sliding Window Log:**
```
On each request:
    remove_old_logs(user_id, current_time - window_size)
    log_count = count_logs(user_id)
    if log_count < max_requests:
        add_log(user_id, current_time)
        allow request
    else:
        reject request
```

**2. Redis Implementation:**
```python
def is_allowed(user_id, max_requests, window_seconds):
    key = f"rate_limit:{user_id}"
    current_time = time.time()
    
    # Remove old requests outside the window
    redis.zremrangebyscore(key, 0, current_time - window_seconds)
    
    # Count requests in current window
    request_count = redis.zcard(key)
    
    if request_count < max_requests:
        # Add current request
        redis.zadd(key, {current_time: current_time})
        redis.expire(key, window_seconds)
        return True
    else:
        return False
```

**3. Response Headers:**
```
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 234
X-RateLimit-Reset: 1234567890
Retry-After: 30
```

**4. Architecture:**
```
[Client Request]
    ↓
[API Gateway with Rate Limiter Middleware]
    ↓
[Redis Cluster] ← Rate limit state
    ↓
[Application Server]
```

### Follow-up Questions

**Q: How do you handle distributed rate limiting?**
- Use centralized Redis cluster
- Sticky sessions with local rate limiting + global check
- Eventual consistency with gossip protocol

**Q: What if Redis goes down?**
- Fail open (allow requests) or fail closed (reject)
- Use local in-memory cache as fallback
- Circuit breaker pattern

---

## 3. 🟢 Design a Key-Value Store

### Problem Statement
Design a distributed key-value store like Redis or DynamoDB.

### Key Concepts
- Hash-based partitioning
- Consistent hashing
- Replication
- CAP theorem trade-offs
- Read/write quorum

### Solution Framework

**1. Core Operations:**
```
PUT(key, value) → success/failure
GET(key) → value
DELETE(key) → success/failure
```

**2. Data Partitioning:**
- Use consistent hashing
- Virtual nodes for load distribution
- Replication factor: 3

**3. Architecture:**
```
[Client]
    ↓
[Coordinator Node]
    ↓
[Hash Ring] → [Node 1] [Node 2] [Node 3] ... [Node N]
```

**4. Replication:**
- Replicate to N nodes (N=3)
- Write to W nodes for success (W=2)
- Read from R nodes (R=2)
- R + W > N guarantees consistency

**5. Consistency:**
- Vector clocks for conflict resolution
- Last-write-wins with timestamps
- Application-level conflict resolution

---

## 4. 🟢 Design a Unique ID Generator

### Problem Statement
Design a system to generate unique IDs in a distributed system (like Twitter's Snowflake).

### Solution Framework

**Snowflake ID Structure (64 bits):**
```
1 bit (unused) | 41 bits (timestamp) | 10 bits (machine ID) | 12 bits (sequence)

Max IDs per millisecond per machine: 4096
Max machines: 1024
Timestamp expires: ~69 years
```

**Algorithm:**
```python
def generate_id():
    timestamp = current_time_ms() - epoch
    machine_id = get_machine_id()
    sequence = get_next_sequence()
    
    id = (timestamp << 22) | (machine_id << 12) | sequence
    return id
```

---

## 5. 🟢 Design a Web Crawler

### Problem Statement
Design a web crawler that downloads web pages from the internet.

### Solution Framework

**Components:**
1. **URL Frontier**: Queue of URLs to visit
2. **HTML Downloader**: Fetches web pages
3. **DNS Resolver**: Resolves domain names
4. **Content Parser**: Extracts links and content
5. **URL Filter**: Deduplicates URLs
6. **URL Storage**: Stores visited URLs

**Architecture:**
```
[Seed URLs] → [URL Frontier (Queue)]
                    ↓
            [URL Filters] → [URL Deduplication (Bloom Filter)]
                    ↓
            [HTML Downloader]
                    ↓
            [Content Parser]
                    ↓
    [Extract Links] → [URL Frontier]
    [Store Content] → [Storage]
```

**Politeness:**
- Respect robots.txt
- Rate limit per domain
- Add delays between requests

---

# MEDIUM PROBLEMS (🟡)

## 6. 🟡 Design Twitter / Instagram

### Problem Statement
Design a social media platform with news feed, posting, following, and likes.

### Key Features
- Post tweets/photos
- Follow/unfollow users
- News feed (timeline)
- Like and comment
- Search

### Solution Framework

**1. Capacity Estimation:**
```
Daily Active Users: 200M
Average posts per user per day: 2
Total posts per day: 400M
Average reads per user: 100 posts/day
Total reads: 20B per day = 231K reads/sec

Storage per post: 1KB
Daily storage: 400M × 1KB = 400GB
```

**2. Core APIs:**
```
POST /api/v1/tweet
{
    "user_id": "123",
    "content": "Hello World",
    "media_urls": ["url1", "url2"]
}

GET /api/v1/feed?user_id=123&page=1
Response: {
    "posts": [...],
    "next_page": 2
}

POST /api/v1/follow
{
    "follower_id": "123",
    "followee_id": "456"
}
```

**3. Database Schema:**
```sql
-- Users
CREATE TABLE users (
    user_id BIGINT PRIMARY KEY,
    username VARCHAR(50) UNIQUE,
    email VARCHAR(100),
    created_at TIMESTAMP
);

-- Tweets
CREATE TABLE tweets (
    tweet_id BIGINT PRIMARY KEY,
    user_id BIGINT,
    content TEXT,
    created_at TIMESTAMP,
    like_count INT DEFAULT 0,
    INDEX idx_user_created (user_id, created_at)
);

-- Follows (Graph database or SQL)
CREATE TABLE follows (
    follower_id BIGINT,
    followee_id BIGINT,
    created_at TIMESTAMP,
    PRIMARY KEY (follower_id, followee_id),
    INDEX idx_follower (follower_id),
    INDEX idx_followee (followee_id)
);

-- Likes
CREATE TABLE likes (
    user_id BIGINT,
    tweet_id BIGINT,
    created_at TIMESTAMP,
    PRIMARY KEY (user_id, tweet_id)
);
```

**4. News Feed Generation:**

**Approach 1: Fan-out on Write (Push Model)**
```
When user posts:
    1. Get list of followers
    2. For each follower:
        - Insert post into their feed cache
    3. Store in user's timeline

Pros: Fast reads
Cons: Slow writes, especially for celebrities
```

**Approach 2: Fan-out on Read (Pull Model)**
```
When user requests feed:
    1. Get list of users they follow
    2. Fetch recent posts from each
    3. Merge and sort by timestamp
    4. Return top N posts

Pros: Fast writes
Cons: Slow reads
```

**Approach 3: Hybrid**
```
Regular users: Fan-out on write
Celebrities (>1M followers): Fan-out on read
Mix celebrity posts during read time

Pros: Balanced performance
Cons: More complex
```

**5. High-Level Architecture:**
```
[Client]
    ↓
[CDN (static assets)]
    ↓
[Load Balancer]
    ↓
[API Gateway]
    ↓
┌──────────────────┬──────────────────┬──────────────────┐
│  Tweet Service   │  Feed Service    │  User Service    │
└──────────────────┴──────────────────┴──────────────────┘
         ↓                  ↓                    ↓
┌─────────────┐    ┌─────────────┐    ┌──────────────┐
│ Tweet DB    │    │ Feed Cache  │    │  User DB     │
│ (Cassandra) │    │ (Redis)     │    │ (PostgreSQL) │
└─────────────┘    └─────────────┘    └──────────────┘
         ↓
┌─────────────┐
│ Media       │
│ Storage     │
│ (S3 + CDN)  │
└─────────────┘
```

**6. Scaling:**
- **Database**: Shard tweets by user_id or tweet_id
- **Cache**: Redis cluster for feeds
- **Media**: S3 + CloudFront CDN
- **Search**: Elasticsearch for full-text search

---

## 7. 🟡 Design YouTube / Netflix

### Problem Statement
Design a video streaming platform.

### Key Features
- Upload videos
- Transcode to multiple qualities
- Stream videos
- Search and discovery
- Recommendations

### Solution Framework

**1. Capacity Estimation:**
```
Daily Active Users: 500M
Videos watched per user: 5
Average video length: 10 minutes
Average video size: 50MB

Daily uploads: 500K videos
Daily upload storage: 500K × 50MB = 25TB
Daily views: 500M × 5 = 2.5B views
Daily bandwidth: 2.5B × 50MB = 125 PB
```

**2. Video Upload Flow:**
```
1. User uploads video → [Upload Service]
2. Store original in S3
3. Add to transcoding queue (Kafka)
4. [Transcoding Service] creates multiple formats:
   - 360p, 480p, 720p, 1080p, 4K
   - Different codecs (H.264, VP9)
5. Store transcoded videos in S3
6. Update metadata in database
7. Notify user
```

**3. Video Streaming:**
```
Adaptive Bitrate Streaming (HLS/DASH):
- Video split into chunks (2-10 seconds)
- Multiple quality levels
- Client requests appropriate quality based on bandwidth
- Manifest file (m3u8) lists available chunks

Example:
video_id_360p_chunk_001.ts
video_id_360p_chunk_002.ts
...
video_id_1080p_chunk_001.ts
```

**4. CDN Strategy:**
```
[User Request]
    ↓
[CDN Edge Server] (99% of requests)
    ↓ (cache miss)
[CDN Origin]
    ↓ (cache miss)
[S3 Storage]

Pre-warming: Push popular videos to edge servers
TTL: Long (videos don't change)
Cache hit ratio: >95%
```

**5. Architecture:**
```
Upload Flow:
[Client] → [Upload Service] → [S3] → [Kafka] → [Transcoding Workers] → [S3]

View Flow:
[Client] → [CDN] → [Metadata Service] → [Database]
           ↓
        [Video Chunks from S3/CDN]

Recommendation Flow:
[User Activity] → [Analytics Pipeline] → [ML Service] → [Recommendation API]
```

**6. Database Schema:**
```sql
-- Videos
CREATE TABLE videos (
    video_id BIGINT PRIMARY KEY,
    user_id BIGINT,
    title VARCHAR(200),
    description TEXT,
    duration INT,  -- seconds
    view_count BIGINT DEFAULT 0,
    like_count INT DEFAULT 0,
    upload_date TIMESTAMP,
    status ENUM('processing', 'ready', 'failed'),
    INDEX idx_user_upload (user_id, upload_date)
);

-- Video Metadata
CREATE TABLE video_files (
    file_id BIGINT PRIMARY KEY,
    video_id BIGINT,
    quality VARCHAR(10),  -- 360p, 720p, etc
    format VARCHAR(10),  -- mp4, webm
    url TEXT,
    file_size BIGINT
);

-- Comments
CREATE TABLE comments (
    comment_id BIGINT PRIMARY KEY,
    video_id BIGINT,
    user_id BIGINT,
    content TEXT,
    created_at TIMESTAMP,
    INDEX idx_video_created (video_id, created_at)
);
```

**7. Key Optimizations:**
- **Thumbnail generation**: Multiple sizes, WebP format
- **Lazy transcoding**: Transcode only popular videos to all qualities
- **Geographic distribution**: Store popular videos in multiple regions
- **Prefetching**: Predict next chunk and preload

---

## 8. 🟡 Design WhatsApp / Slack (Chat System)

### Problem Statement
Design a real-time messaging system.

### Key Features
- 1-on-1 chat
- Group chat
- Online/offline status
- Message persistence
- Read receipts
- Media sharing
- Push notifications

### Solution Framework

**1. Core Requirements:**
```
Users: 500M daily active
Messages: 50B per day = 578K msg/sec
Average message size: 100 bytes
Storage: 50B × 100 bytes = 5TB per day
```

**2. WebSocket Architecture:**
```
[Client Device]
    ↓
[WebSocket Gateway / Connection Manager]
    ↓
[Session Service] (tracks online users)
    ↓
[Message Service]
    ↓
[Message Queue (Kafka)]
    ↓
[Storage (Cassandra)] + [Cache (Redis)]
```

**3. Message Flow:**

**Sending a Message:**
```
1. Client connects via WebSocket
2. Send message through WS connection
3. Message Service receives message
4. Assign message_id and timestamp
5. Store in database (async)
6. Check if recipient is online
   - If online: Push through their WS connection
   - If offline: Queue for push notification
7. Send delivery receipt to sender
```

**4. Database Schema:**
```sql
-- Messages (Cassandra - optimized for writes)
CREATE TABLE messages (
    message_id UUID PRIMARY KEY,
    conversation_id UUID,
    sender_id BIGINT,
    content TEXT,
    timestamp TIMESTAMP,
    status ENUM('sent', 'delivered', 'read')
);

-- Partition by conversation_id for fast retrieval
CREATE INDEX ON messages (conversation_id, timestamp);

-- Conversations
CREATE TABLE conversations (
    conversation_id UUID PRIMARY KEY,
    type ENUM('one_on_one', 'group'),
    created_at TIMESTAMP,
    last_message_at TIMESTAMP
);

-- Participants
CREATE TABLE participants (
    conversation_id UUID,
    user_id BIGINT,
    joined_at TIMESTAMP,
    last_read_message_id UUID,
    PRIMARY KEY (conversation_id, user_id)
);
```

**5. Handling Group Chats:**
```
Option 1: Fan-out on Write
- When message sent, immediately send to all members
- Fast reads, slow writes for large groups

Option 2: Fan-out on Read
- Store message once, users fetch when they open chat
- Slow initial load

Hybrid:
- Small groups (<100): Fan-out on write
- Large groups (>100): Fan-out on read with caching
```

**6. Online/Offline Status:**
```
Using Redis:
SET user:123:status "online" EX 30

Heartbeat every 20 seconds from client
If no heartbeat for 30 seconds → mark offline

Publish status changes to interested users
```

**7. Read Receipts:**
```
When user reads message:
1. Update last_read_message_id
2. Send read receipt to sender
3. Batch updates to reduce writes
```

**8. Scaling WebSocket Connections:**
```
1 server can handle ~10K concurrent connections
For 500M users (10% online simultaneously):
50M connections / 10K per server = 5000 servers

Use:
- Connection pools
- Sticky sessions (user always connects to same server)
- Service discovery for routing
```

---

## 9. 🟡 Design Google Drive / Dropbox

### Problem Statement
Design a cloud file storage and synchronization service.

### Key Features
- Upload files/folders
- Download files
- Sync across devices
- Share files/folders
- Version history
- Collaborative editing

### Solution Framework

**1. Core Components:**

**Client Application:**
- File watcher (monitors changes)
- Chunker (splits files into blocks)
- Uploader/Downloader
- Metadata database (local)
- Sync engine

**Server:**
- Metadata service
- Block storage
- Notification service
- Sync service

**2. File Chunking:**
```
Large file (1GB) → Chunk into 4MB blocks

Why chunking?
- Upload/download resume
- Reduce bandwidth (upload only changed chunks)
- Parallel uploads
- Deduplication

Chunking Strategy:
- Fixed size (4MB chunks)
- Content-defined (CDC - more complex, better dedup)
```

**3. Synchronization:**

**File Upload:**
```
1. User modifies file
2. File watcher detects change
3. Chunker splits file into blocks
4. Calculate hash for each block (SHA-256)
5. Check with server which blocks already exist
6. Upload only new/modified blocks
7. Update metadata
8. Server sends notification to other devices
```

**4. Database Schema:**
```sql
-- Users
CREATE TABLE users (
    user_id BIGINT PRIMARY KEY,
    email VARCHAR(100),
    storage_quota BIGINT,
    storage_used BIGINT
);

-- Files
CREATE TABLE files (
    file_id BIGINT PRIMARY KEY,
    user_id BIGINT,
    file_path VARCHAR(500),
    file_name VARCHAR(255),
    file_size BIGINT,
    is_folder BOOLEAN,
    parent_id BIGINT,  -- for folder hierarchy
    created_at TIMESTAMP,
    modified_at TIMESTAMP,
    is_deleted BOOLEAN,
    INDEX idx_user_parent (user_id, parent_id)
);

-- Blocks
CREATE TABLE blocks (
    block_hash VARCHAR(64) PRIMARY KEY,  -- SHA-256
    block_data BLOB,  -- or S3 reference
    block_size INT,
    ref_count INT  -- for deduplication
);

-- File Blocks Mapping
CREATE TABLE file_blocks (
    file_id BIGINT,
    block_hash VARCHAR(64),
    block_index INT,  -- position in file
    PRIMARY KEY (file_id, block_index)
);

-- Versions
CREATE TABLE file_versions (
    version_id BIGINT PRIMARY KEY,
    file_id BIGINT,
    version_number INT,
    created_at TIMESTAMP,
    file_size BIGINT
);
```

**5. Architecture:**
```
[Client Devices]
    ↓
[Load Balancer]
    ↓
[API Gateway]
    ↓
┌─────────────────┬──────────────────┬──────────────────┐
│ Metadata Service│  Block Service   │ Notification Svc │
└─────────────────┴──────────────────┴──────────────────┘
         ↓                  ↓                    ↓
  [Metadata DB]        [S3 Storage]      [WebSocket/Long Poll]
   (PostgreSQL)     [Deduplication]
```

**6. Conflict Resolution:**
```
Scenario: Same file edited on 2 devices while offline

Option 1: Last Write Wins
- Simple, data loss possible

Option 2: Version Control
- Keep both versions
- File.txt (Device A's version)
- File (Device B's version).txt
- User resolves manually

Option 3: Operational Transform (like Google Docs)
- Complex, real-time collaboration
- Requires conflict-free replicated data types (CRDTs)
```

---

## 10. 🟡 Design a Notification System

### Key Requirements
- Multiple channels: Push, SMS, Email, In-app
- Notification preferences
- Rate limiting
- Retry logic
- Analytics

### Solution Framework

**Architecture:**
```
[Event Source] → [API Gateway] → [Notification Service]
                                         ↓
                                [Message Queue (Kafka)]
                                         ↓
                    ┌────────────────────┼───────────────────┐
                    ↓                    ↓                   ↓
            [Push Service]        [Email Service]     [SMS Service]
                    ↓                    ↓                   ↓
                [FCM/APNS]           [SendGrid]          [Twilio]
```

---

# HARD PROBLEMS (🔴)

## 11. 🔴 Design Uber / Lyft

### Problem Statement
Design a ride-sharing service.

### Key Features
- Real-time location tracking
- Driver-rider matching
- ETA calculation
- Dynamic pricing (surge)
- Trip history
- Payments

### Solution Framework

**1. Capacity Estimation:**
```
Active users: 100M
Drivers: 5M
Concurrent rides: 1M
Location updates: Every 4 seconds
Updates per second: 5M / 4 = 1.25M loc updates/sec
```

**2. Geo-Spatial Indexing:**

**QuadTree:**
```
Recursively divide map into 4 quadrants
Each leaf node contains list of drivers in that area
Max drivers per node: 500

Building QuadTree:
- Start with entire world map
- If region has > 500 drivers, split into 4 quadrants
- Repeat recursively

Finding nearby drivers:
- Determine user's quadrant
- Get all drivers in that quadrant
- Expand to adjacent quadrants if needed
```

**Geohash:**
```
Encode lat/long into string (e.g., "9q8yy")
Nearby locations share prefix
Index by geohash for fast lookup

Example:
San Francisco: "9q8yy"
Nearby: "9q8yz", "9q8yv"

Search:
1. Calculate user's geohash
2. Query drivers with same prefix
3. Calculate actual distance
4. Return closest drivers
```

**3. Matching Algorithm:**
```
1. Rider requests ride at location (lat, lon)
2. Find nearby available drivers (within 5 km)
3. Rank drivers by:
   - Distance to pickup location
   - Driver rating
   - ETA
   - Car type match
4. Send request to top 3 drivers simultaneously
5. First to accept gets the ride
6. If no accept within 30s, expand search radius
```

**4. Real-Time Location Updates:**
```
Driver App:
- Send location every 4 seconds
- Use WebSocket or HTTP/2 streaming

Server:
- Update driver location in cache (Redis Geo)
- Update QuadTree if driver moved to different quadrant
- Broadcast to riders tracking this driver

REDIS GEO:
GEOADD drivers longitude latitude driver_id
GEORADIUS user_lon user_lat 5 km WITHDIST
```

**5. ETA Calculation:**
```
Factors:
- Distance (Google Maps API / Open Street Map)
- Current traffic (real-time traffic data)
- Historical patterns
- Driver's current location

Approach:
1. Call routing API for route and time
2. Apply traffic multiplier
3. Cache common routes
4. Update ETA every 30 seconds during trip
```

**6. Dynamic Pricing (Surge):**
```
Calculate supply/demand ratio:
surge_multiplier = demand / supply

demand = ride requests in area
supply = available drivers in area

If ratio > threshold:
    apply surge pricing
    surge_price = base_price × surge_multiplier

Update every 5 minutes per region
Notify drivers and riders of surge zones
```

**7. Database Schema:**
```sql
-- Drivers
CREATE TABLE drivers (
    driver_id BIGINT PRIMARY KEY,
    name VARCHAR(100),
    phone VARCHAR(20),
    car_model VARCHAR(50),
    license_plate VARCHAR(20),
    rating DECIMAL(2,1),
    status ENUM('available', 'on_trip', 'offline'),
    current_location GEOMETRY  -- PostGIS
);

-- Riders
CREATE TABLE riders (
    rider_id BIGINT PRIMARY KEY,
    name VARCHAR(100),
    phone VARCHAR(20),
    rating DECIMAL(2,1)
);

-- Trips
CREATE TABLE trips (
    trip_id BIGINT PRIMARY KEY,
    rider_id BIGINT,
    driver_id BIGINT,
    pickup_location GEOMETRY,
    dropoff_location GEOMETRY,
    pickup_time TIMESTAMP,
    dropoff_time TIMESTAMP,
    status ENUM('requested', 'accepted', 'in_progress', 'completed', 'cancelled'),
    fare DECIMAL(10,2),
    distance_km DECIMAL(10,2),
    INDEX idx_rider (rider_id, pickup_time),
    INDEX idx_driver (driver_id, pickup_time)
);

-- Location History (Cassandra - write heavy)
CREATE TABLE location_history (
    driver_id BIGINT,
    timestamp TIMESTAMP,
    latitude DECIMAL(10,8),
    longitude DECIMAL(11,8),
    PRIMARY KEY (driver_id, timestamp)
);
```

**8. Architecture:**
```
[Rider App]                [Driver App]
    ↓                            ↓
[API Gateway]                    |
    ↓                            |
┌────────────────┬──────────────┴────────┬─────────────────┐
│ Matching Svc   │ Location Service      │ Payment Service │
└────────────────┴────────────────────── ┴─────────────────┘
         ↓                   ↓                     ↓
[Redis (QuadTree)]    [Redis Geo]          [Payment Gateway]
         ↓                   ↓
[Trip Database]      [Cassandra (history)]
         ↓
[Kafka] → [Analytics]
```

**9. Handling Failures:**
- Driver cancellation: Rematching algorithm
- Network issues: Offline mode, sync when back
- Payment failures: Retry, alternative payment methods
- GPS inaccuracy: Map matching algorithms

---

## 12. 🔴 Design Ticketmaster (Seat Reservation)

### Key Challenges
- Prevent double booking
- Handle high concurrency during ticket sales
- Fairness (no cutting in line)
- Fraud prevention

### Solution Framework

**1. Distributed Locking:**
```
When user selects seat:
1. Acquire lock on seat (Redis SETNX)
2. Hold lock for 10 minutes (reservation time)
3. If payment completes: Mark seat as sold
4. If timeout: Release lock, seat becomes available

REDIS:
SETNX seat:123:lock user_id EX 600
```

**2. Queueing System:**
```
[User enters] → [Virtual Queue] → [Purchase Page]

During high demand:
- All users placed in queue
- Admitted to purchase page in order
- Prevents server overload
- Fair ordering
```

**3. Database Schema:**
```sql
CREATE TABLE seats (
    seat_id BIGINT PRIMARY KEY,
    event_id BIGINT,
    section VARCHAR(20),
    row VARCHAR(10),
    seat_number VARCHAR(10),
    status ENUM('available', 'locked', 'sold'),
    price DECIMAL(10,2),
    locked_by BIGINT,  -- user_id
    locked_at TIMESTAMP,
    INDEX idx_event_status (event_id, status)
);

-- Optimistic locking
UPDATE seats
SET status = 'locked', locked_by = :user_id, locked_at = NOW(), version = version + 1
WHERE seat_id = :seat_id AND status = 'available' AND version = :expected_version;
```

---

## 13. 🔴 Design Google Maps

### Key Features
- Display maps
- Search locations
- Routing (shortest path)
- Real-time traffic
- ETA
- Street view

### Solution Framework

**1. Map Tile System:**
```
World map divided into tiles (256×256 pixels)
Zoom levels: 0 (entire world) to 20 (building level)

Tile numbering:
zoom=0: 1 tile
zoom=1: 4 tiles (2×2)
zoom=2: 16 tiles (4×4)
zoom=z: 4^z tiles

Request: /tiles/zoom/x/y.png
Example: /tiles/14/4823/6160.png
```

**2. Graph Representation:**
```
Nodes: Intersections
Edges: Roads with weight (distance, time, traffic)

Finding shortest path:
- Dijkstra's algorithm
- A* algorithm (with heuristic)
- Bidirectional search
```

**3. Real-Time Traffic:**
```
Data sources:
- GPS from users using Maps
- Road sensors
- Historical patterns

Processing:
1. Aggregate location data
2. Calculate average speed on road segments
3. Update edge weights in graph
4. Refresh every 2-5 minutes
```

---

## 14. 🔴 Design a Stock Exchange

### Key Requirements
- Match buy/sell orders
- Low latency (<1ms)
- High throughput
- Order book management
- ACID transactions

### Solution Framework

**Order Matching Engine:**
```
Order Book (per stock):
- Buy orders (sorted by price DESC, time ASC)
- Sell orders (sorted by price ASC, time ASC)

Matching:
If highest buy price >= lowest sell price:
    Execute trade at sell price
    Update quantities
    Record transaction
```

**Low Latency Techniques:**
- In-memory order books
- Lock-free data structures
- Kernel bypass networking
- Co-location (servers in same datacenter)

---

## 15. 🔴 Design a Distributed Cache

### Advanced Topics
- Consistent hashing with virtual nodes
- Cache coherence across data centers
- Hot key handling
- Cache warming
- Monitoring and metrics

### Solution Framework

*Covered in detail in Week 15 of roadmap*

---

## 🎓 Next Steps

1. ✅ **Complete 5 Easy problems** (Week 13)
2. ✅ **Complete 7 Medium problems** (Weeks 14-15)
3. ✅ **Complete 3 Hard problems** (Week 16)
4. ✅ **Revisit each problem after 1 week**
5. ✅ **Practice explaining solutions out loud**
6. ✅ **Mock interview with peers**

---

**Remember**: System design is about trade-offs. There's no single "correct" solution. Focus on justifying your decisions!

**Good luck! 🚀**


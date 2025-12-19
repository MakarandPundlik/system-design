# 📝 System Design Problem Template

Use this template to practice system design problems systematically.

---

## Problem: [System Name]

**Date**: [Today's date]  
**Time Spent**: [Actual time]  
**Difficulty**: [Easy / Medium / Hard]

---

## Step 1: Requirements Clarification (5 minutes)

### Functional Requirements
What features should the system support?

1. 
2. 
3. 
4. 
5. 

**Questions to Ask:**
- Who are the users?
- What are the main use cases?
- What features are must-have vs nice-to-have?
- Are there any specific features to focus on?

### Non-Functional Requirements
What are the quality attributes?

| Requirement | Value | Notes |
|-------------|-------|-------|
| **Scale** | | Daily active users, QPS |
| **Availability** | | Uptime SLA (e.g., 99.99%) |
| **Latency** | | Response time requirements |
| **Consistency** | | Strong vs Eventual |
| **Durability** | | Data loss tolerance |

**Additional Constraints:**
- Read-heavy or write-heavy?
- Real-time or batch processing?
- Geographic distribution?
- Budget constraints?

---

## Step 2: Back-of-the-Envelope Calculations (5 minutes)

### Traffic Estimates
```
Daily Active Users (DAU): 
Monthly Active Users (MAU): 
Average requests per user per day: 

Total Requests per Day = DAU × Requests per user
Total Requests per Second (QPS) = Total Requests / 86400
Peak QPS (3x average) = QPS × 3
```

### Storage Estimates
```
Data per user: 
Total users: 
Storage per day: 

Total Storage = 
Storage per year = 
Storage for 5 years = 
```

### Bandwidth Estimates
```
Average request size: 
Average response size: 

Incoming bandwidth = QPS × Request size
Outgoing bandwidth = QPS × Response size
```

### Memory/Cache Estimates
```
Cache hit ratio: 
Data to cache: 

Cache size = 
```

**Summary:**
| Metric | Value |
|--------|-------|
| QPS (average) | |
| QPS (peak) | |
| Storage (total) | |
| Bandwidth (in) | |
| Bandwidth (out) | |
| Cache size | |

---

## Step 3: High-Level Design (10 minutes)

### System Components
List major components:

1. **Client Layer**: 
2. **API Gateway**: 
3. **Application Servers**: 
4. **Databases**: 
5. **Caches**: 
6. **Message Queues**: 
7. **External Services**: 
8. **CDN**: 

### Architecture Diagram
```
[Draw or describe your high-level architecture]

Client → Load Balancer → API Gateway → ...

```

### Data Flow
Describe the main data flows:

**Write Path:**
1. 
2. 
3. 

**Read Path:**
1. 
2. 
3. 

---

## Step 4: Detailed Design (20 minutes)

### Database Design

#### Schema Design
```sql
-- Table 1
CREATE TABLE users (
    user_id BIGINT PRIMARY KEY,
    username VARCHAR(50),
    email VARCHAR(100),
    created_at TIMESTAMP
);

-- Table 2

-- Table 3

```

#### Indexes
```sql
-- Index 1
CREATE INDEX idx_username ON users(username);

-- Index 2

```

**Justification:**
- Why this schema?
- SQL vs NoSQL choice?
- Normalization level?

### API Design

#### Endpoints

**1. [Endpoint Name]**
```
POST /api/v1/resource
Request:
{
    "field1": "value1",
    "field2": "value2"
}

Response:
{
    "id": "123",
    "status": "success"
}
```

**2. [Endpoint Name]**
```
GET /api/v1/resource/{id}

Response:
{
    "id": "123",
    "data": {...}
}
```

**3. [Endpoint Name]**
```

```

### Core Algorithms

#### Algorithm 1: [Name]
```
Purpose: 

Pseudocode:
function algorithmName(input):
    // Step 1
    
    // Step 2
    
    return result

Time Complexity: O(?)
Space Complexity: O(?)
```

#### Algorithm 2: [Name]
```

```

### Caching Strategy

**What to cache:**
- 
- 
- 

**Cache Strategy:**
- [ ] Cache-aside
- [ ] Write-through
- [ ] Write-back
- [ ] Refresh-ahead

**Eviction Policy:**
- [ ] LRU
- [ ] LFU
- [ ] TTL-based

**Cache Keys:**
```
user:{user_id}:profile
feed:{user_id}:posts
```

**TTL Values:**
- 

---

## Step 5: Scaling Strategy (10 minutes)

### Scaling Databases

**Read Scaling:**
- [ ] Read replicas
- [ ] Caching layer
- [ ] Materialized views

**Write Scaling:**
- [ ] Database sharding
- [ ] Partitioning strategy: [Range / Hash / Geo]
- [ ] Shard key: 

**Sharding Strategy:**
```
Shard Key: 
Number of Shards: 
Replication Factor: 

Shard 1: Key range / hash range
Shard 2: 
Shard 3: 
```

### Scaling Application Layer

**Horizontal Scaling:**
- Stateless application servers
- Load balancer configuration
- Auto-scaling rules

**Load Balancing:**
- Algorithm: [Round Robin / Least Connections / Consistent Hashing]
- Health checks
- Session management

### Handling Hotspots

**Problem:**
- Identify potential hotspots
- Celebrity problem
- Popular content

**Solutions:**
- 
- 
- 

---

## Step 6: Addressing Bottlenecks (5 minutes)

### Identified Bottlenecks

**1. [Bottleneck Name]**
- **Problem**: 
- **Impact**: 
- **Solution**: 
- **Trade-offs**: 

**2. [Bottleneck Name]**
- **Problem**: 
- **Impact**: 
- **Solution**: 
- **Trade-offs**: 

**3. [Bottleneck Name]**
- **Problem**: 
- **Impact**: 
- **Solution**: 
- **Trade-offs**: 

---

## Step 7: Deep Dives & Follow-ups

### Follow-up Question 1: [Question]
**Answer:**


### Follow-up Question 2: [Question]
**Answer:**


### Follow-up Question 3: [Question]
**Answer:**


---

## Trade-offs & Design Decisions

### Decision 1: [Decision Name]

| Option A | Option B |
|----------|----------|
| **Pros**: | **Pros**: |
| - | - |
| **Cons**: | **Cons**: |
| - | - |

**Chosen**: [Option]  
**Reasoning**: 

### Decision 2: [Decision Name]

**Chosen**:  
**Reasoning**: 

### Decision 3: [Decision Name]

**Chosen**:  
**Reasoning**: 

---

## Monitoring & Observability

### Key Metrics to Monitor

**Application Metrics:**
- Request rate (QPS)
- Response time (p50, p95, p99)
- Error rate
- 

**Infrastructure Metrics:**
- CPU utilization
- Memory usage
- Disk I/O
- Network bandwidth
- 

**Business Metrics:**
- User engagement
- Conversion rate
- 

### Logging Strategy
- What to log:
- Log levels:
- Log aggregation:

### Alerting
- Critical alerts:
- Warning alerts:
- On-call procedures:

---

## Failure Scenarios & Resilience

### Failure Scenario 1: Database Failure
- **Detection**: 
- **Mitigation**: 
- **Recovery**: 

### Failure Scenario 2: Server Crash
- **Detection**: 
- **Mitigation**: 
- **Recovery**: 

### Failure Scenario 3: Network Partition
- **Detection**: 
- **Mitigation**: 
- **Recovery**: 

### Failure Scenario 4: Cascading Failure
- **Detection**: 
- **Mitigation**: 
- **Recovery**: 

---

## Security Considerations

- [ ] Authentication & Authorization
- [ ] Data encryption (at rest, in transit)
- [ ] Input validation
- [ ] Rate limiting / DDoS protection
- [ ] SQL injection prevention
- [ ] XSS protection
- [ ] CSRF protection
- [ ] API key management
- [ ] Audit logging

---

## Cost Estimation (Optional)

### Infrastructure Costs

| Component | Quantity | Unit Cost | Total Cost |
|-----------|----------|-----------|------------|
| Application Servers | | | |
| Database | | | |
| Cache (Redis) | | | |
| Load Balancer | | | |
| CDN | | | |
| Storage | | | |
| Bandwidth | | | |

**Total Monthly Cost**: $

**Cost Optimization Strategies:**
- 
- 
- 

---

## Alternative Designs

### Alternative 1: [Name]
**Description**: 

**Pros**:
- 

**Cons**:
- 

**Why not chosen**:

### Alternative 2: [Name]
**Description**: 

**Pros**:
- 

**Cons**:
- 

**Why not chosen**:

---

## Self-Reflection

### What Went Well
- 
- 
- 

### What Could Be Improved
- 
- 
- 

### Key Learnings
- 
- 
- 

### Questions for Review
- 
- 
- 

---

## References & Resources

- **Tech Blogs**: 
- **Research Papers**: 
- **Similar Systems**: 
- **Tools Used**: 

---

## Interview Performance Checklist

After completing this problem, rate yourself:

### Requirements Gathering
- [ ] Asked clarifying questions
- [ ] Defined functional requirements clearly
- [ ] Identified non-functional requirements
- [ ] Discussed constraints and assumptions

### Design & Architecture
- [ ] Started with high-level design
- [ ] Explained major components
- [ ] Drew clear diagrams
- [ ] Justified design decisions

### Deep Dives
- [ ] Discussed database schema
- [ ] Designed APIs
- [ ] Covered caching strategy
- [ ] Addressed scalability

### Trade-offs & Alternatives
- [ ] Discussed trade-offs for decisions
- [ ] Mentioned alternative approaches
- [ ] Acknowledged limitations

### Communication
- [ ] Explained thought process clearly
- [ ] Asked for feedback
- [ ] Adapted based on interviewer input
- [ ] Managed time effectively

### Technical Depth
- [ ] Showed understanding of fundamentals
- [ ] Discussed edge cases
- [ ] Covered failure scenarios
- [ ] Mentioned monitoring and operations

**Overall Score**: __ / 10

**Areas to Improve**:
1. 
2. 
3. 

---

## Next Steps

- [ ] Review this design with a peer
- [ ] Implement a prototype (optional)
- [ ] Research how real companies solve this
- [ ] Practice explaining this design out loud
- [ ] Revisit this problem in 1 week

---

**Remember**: The goal is not to memorize solutions, but to develop a systematic approach to solving any system design problem!


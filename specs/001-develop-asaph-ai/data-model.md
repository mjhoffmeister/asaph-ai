# Data Model: Asaph.AI

**Feature**: Asaph.AI - AI-Powered Worship Service Planning  
**Date**: 2025-10-10  
**Phase**: 1 - Design

## Overview

This document defines the complete data model for Asaph.AI, including domain entities, value objects, aggregates, and database schemas for Azure Cosmos NoSQL and Azure Managed Redis.

---

## Domain Entities

### 1. Service Plan (Aggregate Root)

```csharp
public class ServicePlan : Entity, IAggregateRoot
{
    public ServicePlanId Id { get; private set; }
    public DateTime ServiceDate { get; private set; }
    public List<SongSlot> Songs { get; private set; }
    public ServicePlanStatus Status { get; private set; }
    public UserId CreatedBy { get; private set; }
    public DateTime CreatedAt { get; private set; }
    public UserId? ApprovedBy { get; private set; }
    public DateTime? ApprovedAt { get; private set; }
    public DateTime? FinalizedAt { get; private set; }
    
    // Invariant: Cannot approve without 3+ songs
    // Invariant: Cannot finalize until approved
    // Invariant: ServiceDate must be in future when creating
}

public enum ServicePlanStatus
{
    Draft,
    PendingApproval,
    Approved,
    Finalized
}
```

**Cosmos Document Schema**:
```json
{
  "id": "serviceplan_01J8XQYZ...",
  "churchId": "church_001",
  "serviceDate": "2025-11-03T10:00:00Z",
  "songs": [
    {
      "position": 1,
      "songId": "song_hymn_001",
      "key": "G",
      "tempo": "moderate",
      "notes": "Extended intro"
    }
  ],
  "status": "Approved",
  "createdBy": "user_director_001",
  "createdAt": "2025-10-15T14:30:00Z",
  "approvedBy": "user_grandmaster_001",
  "approvedAt": "2025-10-16T09:00:00Z",
  "finalizedAt": null,
  "_partitionKey": "church_001",
  "_etag": "\"0000d123-0000-0000-0000-67891234abcd\""
}
```

**Partition Key**: `churchId` (tenant isolation)  
**TTL**: 90 days for Draft plans not modified

---

### 2. Song (Aggregate Root)

```csharp
public class Song : Entity, IAggregateRoot
{
    public SongId Id { get; private set; }
    public SongTitle Title { get; private set; }
    public SongType Type { get; private set; }
    public List<MusicalKey> AvailableKeys { get; private set; }
    public Tempo PreferredTempo { get; private set; }
    public List<string> Tags { get; private set; }
    public DateTime AddedAt { get; private set; }
    public DateTime? LastUsed { get; private set; }
    public SongStatus Status { get; private set; }
    
    // Invariant: Must have at least one available key
    // Invariant: Type must be Hymn, Chorus, or BridgeSong
}

public enum SongType
{
    Hymn,
    Chorus,
    BridgeSong
}

public enum SongStatus
{
    Active,
    Inactive
}
```

**Cosmos Document Schema**:
```json
{
  "id": "song_hymn_001",
  "churchId": "church_001",
  "title": "Amazing Grace",
  "type": "Hymn",
  "availableKeys": ["G", "A", "F"],
  "preferredTempo": "moderate",
  "tags": ["classic", "salvation", "baptism"],
  "addedAt": "2024-01-15T00:00:00Z",
  "lastUsed": "2025-10-03T10:00:00Z",
  "status": "Active",
  "_partitionKey": "church_001"
}
```

**Partition Key**: `churchId`  
**Indexes**: `title`, `type`, `tags`, `status`

---

### 3. User (Aggregate Root)

```csharp
public class User : Entity, IAggregateRoot
{
    public UserId Id { get; private set; }
    public EmailAddress Email { get; private set; }
    public UserRole Role { get; private set; }
    public string DisplayName { get; private set; }
    public DateTime CreatedAt { get; private set; }
    public DateTime? LastLoginAt { get; private set; }
    public UserStatus Status { get; private set; }
    
    // Invariant: EmailAddress must be valid format
    // Invariant: Only one Grandmaster per church
}

public enum UserRole
{
    SongDirector,
    Grandmaster
}

public enum UserStatus
{
    Active,
    Inactive
}
```

**Cosmos Document Schema**:
```json
{
  "id": "user_director_001",
  "churchId": "church_001",
  "email": "director@church.org",
  "role": "SongDirector",
  "displayName": "Jane Smith",
  "createdAt": "2024-01-01T00:00:00Z",
  "lastLoginAt": "2025-10-10T08:30:00Z",
  "status": "Active",
  "_partitionKey": "church_001"
}
```

**Partition Key**: `churchId`  
**Indexes**: `email`, `role`, `status`

---

### 4. Song Request (Aggregate Root)

```csharp
public class SongRequest : Entity, IAggregateRoot
{
    public SongRequestId Id { get; private set; }
    public SongTitle Title { get; private set; }
    public string? AdditionalNotes { get; private set; }
    public SongRequestStatus Status { get; private set; }
    public UserId RequestedBy { get; private set; }
    public DateTime RequestedAt { get; private set; }
    public UserId? ApprovedBy { get; private set; }
    public DateTime? ApprovedAt { get; private set; }
    public SongId? CreatedSongId { get; private set; }
    
    // Invariant: Cannot approve without Grandmaster role
    // Invariant: Status transitions: Pending -> Approved/Rejected
}

public enum SongRequestStatus
{
    Pending,
    Approved,
    Rejected
}
```

**Cosmos Document Schema**:
```json
{
  "id": "request_001",
  "churchId": "church_001",
  "title": "New Worship Song",
  "additionalNotes": "Modern style, key of D",
  "status": "Pending",
  "requestedBy": "user_director_001",
  "requestedAt": "2025-10-10T14:00:00Z",
  "approvedBy": null,
  "approvedAt": null,
  "createdSongId": null,
  "_partitionKey": "church_001"
}
```

**Partition Key**: `churchId`  
**Indexes**: `status`, `requestedAt`

---

### 5. System Configuration (Aggregate Root)

```csharp
public class SystemConfiguration : Entity, IAggregateRoot
{
    public ConfigId Id { get; private set; }
    public string Key { get; private set; }
    public string Value { get; private set; }
    public DateTime UpdatedAt { get; private set; }
    public UserId UpdatedBy { get; private set; }
    
    // Common keys: "email.churchOffice", "email.from", "ai.model", "chat.maxTurns"
}
```

**Cosmos Document Schema**:
```json
{
  "id": "config_email_office",
  "churchId": "church_001",
  "key": "email.churchOffice",
  "value": "office@church.org",
  "updatedAt": "2025-01-01T00:00:00Z",
  "updatedBy": "user_grandmaster_001",
  "_partitionKey": "church_001"
}
```

**Partition Key**: `churchId`  
**Indexes**: `key`

---

## Value Objects

### EmailAddress
```csharp
public record EmailAddress
{
    public string Value { get; }
    
    private EmailAddress(string value) => Value = value;
    
    public static Result<EmailAddress> TryCreate(string email)
    {
        if (string.IsNullOrWhiteSpace(email))
            return Result.Fail<EmailAddress>("Email cannot be empty");
        
        if (!email.Contains('@'))
            return Result.Fail<EmailAddress>("Email must contain @");
        
        return Result.Ok(new EmailAddress(email.Trim().ToLowerInvariant()));
    }
}
```

### SongTitle
```csharp
public record SongTitle
{
    public string Value { get; }
    
    private SongTitle(string value) => Value = value;
    
    public static Result<SongTitle> TryCreate(string title)
    {
        if (string.IsNullOrWhiteSpace(title))
            return Result.Fail<SongTitle>("Title cannot be empty");
        
        if (title.Length > 200)
            return Result.Fail<SongTitle>("Title cannot exceed 200 characters");
        
        return Result.Ok(new SongTitle(title.Trim()));
    }
}
```

### MusicalKey
```csharp
public record MusicalKey
{
    public string Value { get; }
    
    private MusicalKey(string value) => Value = value;
    
    private static readonly HashSet<string> ValidKeys = new()
    {
        "C", "C#", "D", "D#", "E", "F", "F#", "G", "G#", "A", "A#", "B",
        "Cm", "C#m", "Dm", "D#m", "Em", "Fm", "F#m", "Gm", "G#m", "Am", "A#m", "Bm"
    };
    
    public static Result<MusicalKey> TryCreate(string key)
    {
        if (!ValidKeys.Contains(key))
            return Result.Fail<MusicalKey>($"Invalid key: {key}");
        
        return Result.Ok(new MusicalKey(key));
    }
}
```

### Tempo
```csharp
public enum Tempo
{
    Slow,
    Moderate,
    Fast
}
```

### SongSlot (Entity in ServicePlan aggregate)
```csharp
public class SongSlot : Entity
{
    public int Position { get; private set; }
    public SongId SongId { get; private set; }
    public MusicalKey Key { get; private set; }
    public Tempo Tempo { get; private set; }
    public string? Notes { get; private set; }
    
    // Invariant: Position must be 1-10
    // Invariant: Notes limited to 500 characters
}
```

---

## Redis Memory Schema

### Conversation Session
```
Key: session:{sessionId}:messages
Type: List
Value: JSON-serialized ChatMessage[]
TTL: 30 days

Example:
session:sess_abc123:messages = [
  {"role": "system", "content": "You are a worship planning assistant..."},
  {"role": "user", "content": "Start planning for November 3rd"},
  {"role": "assistant", "content": "Great! I'll help you plan for November 3rd..."}
]
```

### Session Metadata
```
Key: session:{sessionId}:metadata
Type: String (JSON)
Value: {userId, churchId, createdAt, lastActivityAt, servicePlanId}
TTL: 30 days

Example:
session:sess_abc123:metadata = {
  "userId": "user_director_001",
  "churchId": "church_001",
  "createdAt": "2025-10-10T14:00:00Z",
  "lastActivityAt": "2025-10-10T14:15:00Z",
  "servicePlanId": "serviceplan_01J8..."
}
```

### User Active Sessions (Index)
```
Key: user:{userId}:sessions
Type: Set
Value: Set of sessionIds
TTL: 30 days

Example:
user:user_director_001:sessions = {sess_abc123, sess_def456}
```

### Agent Memory (Contextual Information)
```
Key: agent:{agentName}:context:{sessionId}
Type: String (JSON)
Value: Agent-specific context (recent songs, preferences, constraints)
TTL: 30 days

Example:
agent:planning-agent:context:sess_abc123 = {
  "recentSongs": ["song_hymn_001", "song_chorus_002"],
  "constraints": ["avoid repetition within 4 weeks"],
  "preferences": ["prefer key of G", "moderate tempo"]
}
```

---

## Aggregate Relationships

```
ServicePlan (Aggregate Root)
  ├─ Contains: SongSlot[] (Entities)
  ├─ References: Song (via SongId)
  ├─ References: User (via CreatedBy, ApprovedBy)
  └─ Invariants: Status transitions, approval rules

Song (Aggregate Root)
  ├─ Self-contained
  └─ Invariants: Keys, type validation

User (Aggregate Root)
  ├─ Self-contained
  └─ Invariants: Email format, role uniqueness

SongRequest (Aggregate Root)
  ├─ References: User (via RequestedBy, ApprovedBy)
  ├─ References: Song (via CreatedSongId, nullable)
  └─ Invariants: Status transitions, approval workflow

SystemConfiguration (Aggregate Root)
  ├─ Self-contained
  └─ Invariants: Key uniqueness per church
```

---

## Cosmos Query Patterns

### Get Service Plans for a Date Range
```sql
SELECT * FROM ServicePlans sp
WHERE sp.churchId = @churchId
  AND sp.serviceDate >= @startDate
  AND sp.serviceDate <= @endDate
  AND sp.status != 'Draft'
ORDER BY sp.serviceDate ASC
```
**RU Cost**: ~3-5 RUs (indexed partition key + indexed serviceDate)

### Get Recently Used Songs
```sql
SELECT * FROM Songs s
WHERE s.churchId = @churchId
  AND s.lastUsed >= @fourWeeksAgo
  AND s.status = 'Active'
ORDER BY s.lastUsed DESC
```
**RU Cost**: ~5-8 RUs (indexed partition key + indexed lastUsed)

### Get Pending Song Requests
```sql
SELECT * FROM SongRequests sr
WHERE sr.churchId = @churchId
  AND sr.status = 'Pending'
ORDER BY sr.requestedAt ASC
```
**RU Cost**: ~2-4 RUs (indexed partition key + indexed status)

### Check Grandmaster Existence
```sql
SELECT * FROM Users u
WHERE u.churchId = @churchId
  AND u.role = 'Grandmaster'
  AND u.status = 'Active'
```
**RU Cost**: ~2-3 RUs (indexed partition key + indexed role)

---

## Data Migration Strategy

**Phase 1 (MVP)**: Seed data via scripts
- Create sample church (church_001)
- Create 50 songs (hymns, choruses, bridge songs)
- Create 2 users (1 Song Director, 1 Grandmaster)
- Create 1 configuration set (email addresses, AI model)

**Phase 2**: Import from existing systems
- Provide CSV import for songs
- Provide CSV import for users
- Validate data integrity before insert

**Phase 3**: Multi-church onboarding
- Self-service church creation
- Automated Grandmaster setup
- Song index templates

---

## Performance Targets

| Operation | Target | Strategy |
|-----------|--------|----------|
| Get Service Plan by ID | <50ms p99 | Partition key + indexed ID |
| List Songs (active) | <100ms p99 | Partition key + indexed status |
| Save Service Plan | <75ms p99 | Upsert with optimistic concurrency |
| Get Conversation History | <10ms p99 | Redis ListRange operation |
| Save Chat Message | <5ms p99 | Redis ListRightPush |

---

## Summary

The data model uses:
- **Domain-Driven Design**: Aggregates with clear boundaries and invariants
- **Value Objects**: Validated types for email, song titles, keys, tempo
- **Cosmos Partitioning**: `churchId` for multi-tenant isolation
- **Redis Memory**: Conversation state with 30-day TTL
- **Optimistic Concurrency**: ETags for conflict detection
- **Indexes**: Query-aligned for <200ms p99 performance

All entities follow FluentResults validation patterns, ensuring no exceptions for business rule violations per Constitution principles.

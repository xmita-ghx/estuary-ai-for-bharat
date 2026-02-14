# Estuary Technical Design Document
**Version:** 1.0  
**Date:** February 14, 2026  
**Author:** Senior Solutions Architect

---

## Executive Summary

Estuary is a GenAI-powered sustainable employability ecosystem designed to empower India's "invisible workforce" through voice-first technology, social currency mechanisms, and circular resource sharing. This document outlines a modular, cloud-native architecture that bridges EARS-based requirements with executable technical implementation.

---

## 1. System Architecture

### 1.1 Architecture Overview

Estuary follows a **cloud-native microservices architecture** deployed on AWS, leveraging serverless components for scalability and cost-efficiency.

```
┌─────────────────────────────────────────────────────────────┐
│                     API Gateway Layer                        │
│              (AWS API Gateway / GraphQL)                     │
└──────────────────────┬──────────────────────────────────────┘
                       │
        ┌──────────────┼──────────────┐
        │              │              │
┌───────▼──────┐ ┌────▼─────┐ ┌─────▼──────┐
│  Voice-to-   │ │ SustainCred│ │  Resource  │
│  Profile AI  │ │   Ledger   │ │  Matching  │
│   Engine     │ │  Service   │ │  Service   │
└───────┬──────┘ └────┬─────┘ └─────┬──────┘
        │              │              │
        └──────────────┼──────────────┘
                       │
        ┌──────────────▼──────────────┐
        │     Data Layer              │
        │  - DynamoDB (Ledger)        │
        │  - RDS PostgreSQL (Profiles)│
        │  - S3 (Voice Files)         │
        └─────────────────────────────┘
```

### 1.2 Core Services

#### 1.2.1 Voice-to-Profile AI Engine
- **Purpose:** Transcribe Indic language voice input and extract structured skill profiles
- **Components:**
  - Voice Input Handler (Lambda)
  - Transcription Service (Bhashini API / AWS Transcribe)
  - NLP Skill Extractor (AWS Bedrock with Claude)
  - Profile Generator (Lambda)
- **Storage:** S3 for audio files, RDS for structured profiles

#### 1.2.2 SustainCred Ledger Service
- **Purpose:** Manage social currency transactions between NGOs, startups, and workers
- **Components:**
  - Transaction Manager (Lambda)
  - Credit Calculator (Lambda)
  - Audit Logger (DynamoDB Streams)
- **Storage:** DynamoDB for high-throughput ledger operations

#### 1.2.3 Resource Matching Service
- **Purpose:** Match workers with opportunities and facilitate resource exchange
- **Components:**
  - Matching Algorithm Engine (Lambda)
  - Recommendation System (SageMaker)
  - Notification Service (SNS/SES)
- **Storage:** RDS for relational queries, ElastiCache for caching

### 1.3 Cross-Cutting Concerns

- **Authentication:** AWS Cognito with phone-based OTP
- **Offline Sync:** AWS AppSync with local SQLite cache
- **Monitoring:** CloudWatch + X-Ray for distributed tracing
- **CDN:** CloudFront for static assets and icon-based UI

---

## 2. Tech Stack & Integration

### 2.1 Core Technologies

| Layer | Technology | Justification |
|-------|-----------|---------------|
| **Frontend** | React Native + Expo | Cross-platform mobile, offline-first capabilities |
| **API Layer** | AWS API Gateway + AppSync (GraphQL) | REST for simple ops, GraphQL for complex queries |
| **Compute** | AWS Lambda (Node.js 20.x) | Serverless, auto-scaling, pay-per-use |
| **GenAI** | AWS Bedrock (Claude 3.5) + Bhashini | Indic language support, skill extraction |
| **Voice Processing** | Bhashini ASR + AWS Transcribe | Government-backed Indic ASR, fallback to AWS |
| **Database** | RDS PostgreSQL 15 + DynamoDB | Relational for profiles, NoSQL for ledger |
| **Storage** | S3 Standard-IA | Cost-effective for voice files |
| **Cache** | ElastiCache Redis | Sub-millisecond matching queries |
| **Queue** | SQS + EventBridge | Async processing, event-driven architecture |

### 2.2 GenAI Integration Strategy

```javascript
// Voice-to-Profile Pipeline
Voice Input (Mobile) 
  → S3 Upload 
  → Lambda Trigger 
  → Bhashini ASR (Hindi/Tamil/Bengali/etc.)
  → AWS Bedrock (Skill Extraction Prompt)
  → Structured Profile (PostgreSQL)
```

**Bhashini Integration:**
- Use Bhashini Dhruva API for 22+ Indic languages
- Fallback to AWS Transcribe for unsupported dialects
- Custom vocabulary for trade-specific terms (carpentry, tailoring, etc.)

**AWS Bedrock Prompt Template:**
```
Extract skills, experience, and location from this transcription:
"{transcription}"

Return JSON:
{
  "skills": ["skill1", "skill2"],
  "experience_years": number,
  "location": "city, state",
  "availability": "full-time|part-time|contract"
}
```

---

## 3. Data Schema

### 3.1 WorkerProfile (PostgreSQL)

```sql
CREATE TABLE worker_profiles (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  phone_number VARCHAR(15) UNIQUE NOT NULL,
  name VARCHAR(100),
  
  -- Voice-transcribed data
  voice_file_s3_key VARCHAR(255),
  transcription_text TEXT,
  transcription_language VARCHAR(10),
  
  -- Extracted skills
  skills JSONB, -- ["carpentry", "welding"]
  experience_years INTEGER,
  location_city VARCHAR(100),
  location_state VARCHAR(100),
  location_coordinates POINT,
  
  -- Training & Progress
  training_completed JSONB, -- [{"course": "Safety", "date": "2026-01-15"}]
  certifications JSONB,
  
  -- Metadata
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  profile_completeness INTEGER, -- 0-100%
  is_verified BOOLEAN DEFAULT FALSE,
  
  -- Indexes
  INDEX idx_skills USING GIN(skills),
  INDEX idx_location USING GIST(location_coordinates)
);
```

### 3.2 SustainCredLedger (DynamoDB)

```json
{
  "TableName": "SustainCredLedger",
  "KeySchema": [
    { "AttributeName": "transaction_id", "KeyType": "HASH" },
    { "AttributeName": "timestamp", "KeyType": "RANGE" }
  ],
  "AttributeDefinitions": [
    { "AttributeName": "transaction_id", "AttributeType": "S" },
    { "AttributeName": "timestamp", "AttributeType": "N" },
    { "AttributeName": "from_entity_id", "AttributeType": "S" },
    { "AttributeName": "to_entity_id", "AttributeType": "S" }
  ],
  "GlobalSecondaryIndexes": [
    {
      "IndexName": "EntityTransactionsIndex",
      "KeySchema": [
        { "AttributeName": "from_entity_id", "KeyType": "HASH" },
        { "AttributeName": "timestamp", "KeyType": "RANGE" }
      ]
    }
  ],
  "StreamSpecification": {
    "StreamEnabled": true,
    "StreamViewType": "NEW_AND_OLD_IMAGES"
  }
}
```

**Item Structure:**
```json
{
  "transaction_id": "txn_20260214_abc123",
  "timestamp": 1739491200,
  "from_entity_id": "ngo_12345",
  "from_entity_type": "NGO",
  "to_entity_id": "startup_67890",
  "to_entity_type": "STARTUP",
  "credit_amount": 50,
  "transaction_type": "RESOURCE_EXCHANGE",
  "resource_details": {
    "type": "TRAINING_SPACE",
    "description": "Co-working space for 2 weeks",
    "value_estimate": 50
  },
  "worker_id": "worker_uuid",
  "status": "COMPLETED",
  "metadata": {
    "match_id": "match_xyz",
    "notes": "Successful placement"
  }
}
```

### 3.3 ResourceExchange (PostgreSQL)

```sql
CREATE TABLE resource_exchange (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  entity_id UUID NOT NULL, -- NGO or Startup
  entity_type VARCHAR(20) NOT NULL, -- 'NGO' | 'STARTUP'
  
  -- Resource details
  resource_type VARCHAR(50) NOT NULL, -- 'TOOLS' | 'DATA' | 'SPACE' | 'TRAINING'
  resource_name VARCHAR(200) NOT NULL,
  description TEXT,
  quantity INTEGER,
  unit VARCHAR(50),
  
  -- Availability
  available_from DATE,
  available_until DATE,
  location_city VARCHAR(100),
  location_address TEXT,
  
  -- Valuation
  estimated_credit_value INTEGER, -- In SustainCreds
  actual_credit_value INTEGER,
  
  -- Status
  status VARCHAR(20) DEFAULT 'AVAILABLE', -- 'AVAILABLE' | 'RESERVED' | 'EXCHANGED'
  matched_with_entity_id UUID,
  
  -- Metadata
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  
  INDEX idx_resource_type (resource_type),
  INDEX idx_status (status),
  INDEX idx_location (location_city)
);
```

---

## 4. API Strategy

### 4.1 REST API Endpoints (AWS API Gateway)

#### Voice Onboarding
```
POST /api/v1/voice/upload
Content-Type: multipart/form-data

Request:
{
  "phone_number": "+91XXXXXXXXXX",
  "audio_file": <binary>,
  "language_hint": "hi" // ISO 639-1 code
}

Response:
{
  "upload_id": "upload_abc123",
  "status": "processing",
  "estimated_completion": "2026-02-14T10:35:00Z"
}
```

```
GET /api/v1/voice/status/{upload_id}

Response:
{
  "status": "completed",
  "profile_id": "worker_uuid",
  "transcription": "मैं एक बढ़ई हूं...",
  "extracted_skills": ["carpentry", "furniture_making"],
  "profile_completeness": 75
}
```

#### Worker Profile
```
GET /api/v1/workers/{worker_id}
PUT /api/v1/workers/{worker_id}
POST /api/v1/workers/{worker_id}/verify
```

#### SustainCred Transactions
```
POST /api/v1/sustaincred/award
{
  "from_entity_id": "ngo_12345",
  "to_entity_id": "startup_67890",
  "amount": 50,
  "reason": "successful_placement",
  "worker_id": "worker_uuid"
}

GET /api/v1/sustaincred/balance/{entity_id}
GET /api/v1/sustaincred/transactions?entity_id={id}&limit=20
```

### 4.2 GraphQL API (AWS AppSync)

```graphql
type Query {
  # Worker queries
  getWorkerProfile(id: ID!): WorkerProfile
  searchWorkers(
    skills: [String!]
    location: LocationInput
    radius_km: Int
  ): [WorkerProfile!]!
  
  # Resource queries
  listAvailableResources(
    type: ResourceType
    location: String
  ): [Resource!]!
  
  # Matching
  getRecommendedMatches(
    entity_id: ID!
    entity_type: EntityType!
  ): [Match!]!
}

type Mutation {
  # Voice onboarding
  initiateVoiceOnboarding(
    phone_number: String!
    language: String!
  ): VoiceSession!
  
  # SustainCred operations
  awardSustainCred(input: AwardCreditInput!): Transaction!
  exchangeResource(input: ResourceExchangeInput!): Exchange!
  
  # Matching
  acceptMatch(match_id: ID!): Match!
  rejectMatch(match_id: ID!, reason: String): Match!
}

type Subscription {
  onProfileUpdated(worker_id: ID!): WorkerProfile
  onNewMatch(entity_id: ID!): Match
  onCreditTransaction(entity_id: ID!): Transaction
}

# Types
type WorkerProfile {
  id: ID!
  phone_number: String!
  name: String
  skills: [String!]!
  experience_years: Int
  location: Location!
  training_completed: [Training!]!
  profile_completeness: Int!
  is_verified: Boolean!
}

type Transaction {
  transaction_id: ID!
  from_entity: Entity!
  to_entity: Entity!
  amount: Int!
  timestamp: AWSDateTime!
  status: TransactionStatus!
}

enum ResourceType {
  TOOLS
  DATA
  SPACE
  TRAINING
}

enum EntityType {
  NGO
  STARTUP
  WORKER
}
```

---

## 5. Sequence Diagrams

### 5.1 Voice-to-Profile Flow

```mermaid
sequenceDiagram
    participant W as Worker (Mobile App)
    participant AG as API Gateway
    participant S3 as S3 Bucket
    participant L1 as Voice Processor Lambda
    participant B as Bhashini ASR
    participant LLM as AWS Bedrock
    participant DB as PostgreSQL
    participant N as SNS Notification

    W->>AG: POST /voice/upload (audio + phone)
    AG->>S3: Store audio file
    S3-->>AG: Return S3 key
    AG->>L1: Trigger processing (S3 event)
    AG-->>W: 202 Accepted (upload_id)
    
    L1->>B: Transcribe audio (Indic language)
    B-->>L1: Return transcription text
    
    L1->>LLM: Extract skills (prompt + transcription)
    LLM-->>L1: Return structured JSON
    
    L1->>DB: INSERT worker_profile
    DB-->>L1: Return profile_id
    
    L1->>N: Publish profile_created event
    N-->>W: Push notification (profile ready)
    
    W->>AG: GET /voice/status/{upload_id}
    AG->>DB: Query profile
    DB-->>AG: Return profile data
    AG-->>W: 200 OK (profile + skills)
```

### 5.2 SustainCred Award Flow (NGO → Startup)

```mermaid
sequenceDiagram
    participant NGO as NGO (Web Portal)
    participant API as API Gateway
    participant ML as Matching Lambda
    participant LL as Ledger Lambda
    participant DDB as DynamoDB
    participant SU as Startup (Mobile App)
    participant W as Worker

    NGO->>API: POST /sustaincred/award
    Note over NGO,API: {from: NGO, to: Startup,<br/>amount: 50, worker_id}
    
    API->>ML: Validate match exists
    ML-->>API: Match confirmed
    
    API->>LL: Process transaction
    LL->>DDB: Write transaction record
    LL->>DDB: Update NGO balance (-50)
    LL->>DDB: Update Startup balance (+50)
    
    DDB-->>LL: Transaction committed
    LL-->>API: Success
    
    API->>SU: Push notification (credits received)
    API->>W: Push notification (placement confirmed)
    API-->>NGO: 201 Created (transaction_id)
    
    Note over DDB: DynamoDB Stream triggers<br/>audit log Lambda
```

### 5.3 Resource Exchange Flow

```mermaid
sequenceDiagram
    participant S as Startup
    participant API as API Gateway
    participant RS as Resource Service
    participant MS as Matching Service
    participant DB as PostgreSQL
    participant NGO as NGO
    participant LS as Ledger Service
    participant DDB as DynamoDB

    S->>API: POST /resources (list surplus tools)
    API->>RS: Create resource listing
    RS->>DB: INSERT resource_exchange
    DB-->>RS: Resource ID
    RS-->>API: 201 Created
    API-->>S: Resource listed

    NGO->>API: GET /resources?type=TOOLS
    API->>RS: Query available resources
    RS->>DB: SELECT WHERE status='AVAILABLE'
    DB-->>RS: Matching resources
    RS-->>API: Resource list
    API-->>NGO: 200 OK (resources)

    NGO->>API: POST /resources/{id}/request
    API->>MS: Initiate exchange
    MS->>LS: Calculate credit value
    LS-->>MS: 30 SustainCreds
    
    MS->>DDB: Create pending transaction
    MS->>S: Notification (exchange request)
    MS-->>NGO: 202 Accepted (pending approval)

    S->>API: POST /resources/{id}/approve
    API->>LS: Execute transaction
    LS->>DDB: Transfer credits (S→NGO)
    LS->>DB: UPDATE resource status='EXCHANGED'
    LS-->>API: Success
    API-->>S: 200 OK
    API->>NGO: Notification (exchange confirmed)
```

---

## 6. Inclusion & Localization Strategy

### 6.1 Offline-First Architecture

```
┌─────────────────────────────────────┐
│     Mobile App (React Native)       │
│  ┌───────────────────────────────┐  │
│  │   UI Layer (Icon-Based)       │  │
│  └───────────────┬───────────────┘  │
│                  │                   │
│  ┌───────────────▼───────────────┐  │
│  │  Local State (Redux Persist)  │  │
│  └───────────────┬───────────────┘  │
│                  │                   │
│  ┌───────────────▼───────────────┐  │
│  │   SQLite Local Database       │  │
│  │   - Cached profiles           │  │
│  │   - Pending transactions      │  │
│  │   - Offline voice recordings  │  │
│  └───────────────┬───────────────┘  │
│                  │                   │
│  ┌───────────────▼───────────────┐  │
│  │  Sync Manager (AppSync SDK)   │  │
│  │  - Conflict resolution        │  │
│  │  - Queue management           │  │
│  └───────────────┬───────────────┘  │
└──────────────────┼───────────────────┘
                   │
         ┌─────────▼─────────┐
         │  AWS AppSync      │
         │  (GraphQL + Sync) │
         └───────────────────┘
```

**Offline Capabilities:**
1. **Voice Recording:** Store locally, upload when connected
2. **Profile Viewing:** Cache last 50 viewed profiles
3. **Match Notifications:** Queue locally, sync on reconnect
4. **Conflict Resolution:** Last-write-wins with timestamp comparison

**Implementation:**
```javascript
// AppSync offline config
const client = new AWSAppSyncClient({
  url: APPSYNC_ENDPOINT,
  region: AWS_REGION,
  auth: { type: AUTH_TYPE.API_KEY, apiKey: API_KEY },
  offlineConfig: {
    storage: SQLiteAdapter,
    keyPrefix: 'estuary-offline',
  },
  conflictResolver: ({ serverData, clientData }) => {
    // Prefer server data for ledger transactions
    if (clientData.__typename === 'Transaction') {
      return serverData;
    }
    // Prefer newer data for profiles
    return serverData.updated_at > clientData.updated_at 
      ? serverData 
      : clientData;
  }
});
```

### 6.2 Low-Literacy Icon-Based UI

**Design Principles:**
- **Voice-First:** Primary input method is voice, text is secondary
- **Universal Icons:** Use culturally-neutral symbols
- **Color Coding:** Green (success), Red (error), Blue (info)
- **Minimal Text:** Max 3-5 words per screen
- **Audio Feedback:** Text-to-speech for all actions

**Icon Library:**
```
┌─────────────────────────────────────────┐
│  Core Actions                           │
├─────────────────────────────────────────┤
│  🎤  Record Voice                       │
│  👤  My Profile                         │
│  💼  Find Work                          │
│  🎓  Training                           │
│  🔔  Notifications                      │
│  ⚙️  Settings                           │
├─────────────────────────────────────────┤
│  Resource Types                         │
├─────────────────────────────────────────┤
│  🔨  Tools                              │
│  📚  Training Space                     │
│  💾  Data/Information                   │
│  🏢  Work Space                         │
├─────────────────────────────────────────┤
│  Status Indicators                      │
├─────────────────────────────────────────┤
│  ✅  Verified                           │
│  ⏳  Pending                            │
│  ❌  Rejected                           │
│  🌟  Featured                           │
└─────────────────────────────────────────┘
```

**Screen Example (Worker Home):**
```
┌─────────────────────────────┐
│  🎤  [Speak to Update]      │  ← Large, prominent
│                             │
│  ┌─────┐  ┌─────┐  ┌─────┐ │
│  │ 👤  │  │ 💼  │  │ 🎓  │ │
│  │Profile│ │Work │  │Train│ │
│  └─────┘  └─────┘  └─────┘ │
│                             │
│  🔔 3 New Matches           │  ← Text + icon
│                             │
│  [Play Audio Guide] 🔊      │  ← Audio help
└─────────────────────────────┘
```

### 6.3 Multi-Language Support

**Supported Languages (Phase 1):**
- Hindi (हिन्दी)
- Tamil (தமிழ்)
- Bengali (বাংলা)
- Telugu (తెలుగు)
- Marathi (मराठी)
- English (fallback)

**Implementation:**
```javascript
// i18n configuration
const translations = {
  hi: {
    'voice.record': 'बोलें',
    'profile.view': 'प्रोफ़ाइल देखें',
    'work.find': 'काम खोजें'
  },
  ta: {
    'voice.record': 'பேசுங்கள்',
    'profile.view': 'சுயவிவரம்',
    'work.find': 'வேலை தேடு'
  }
  // ... other languages
};

// Auto-detect from voice input
const detectedLanguage = await bhashiniAPI.detectLanguage(audioFile);
i18n.changeLanguage(detectedLanguage);
```

---

## 7. Security & Compliance

### 7.1 Data Protection

- **PII Encryption:** AES-256 for phone numbers, names at rest
- **Voice Files:** S3 encryption with KMS, auto-delete after 90 days
- **API Security:** JWT tokens (Cognito), rate limiting (WAF)
- **Audit Trail:** All ledger transactions immutable in DynamoDB

### 7.2 Compliance

- **DPDPA (India):** User consent for voice data, right to deletion
- **Accessibility:** WCAG 2.1 AA for web portal (NGO/Startup)
- **Data Residency:** All data stored in AWS Mumbai (ap-south-1)

---

## 8. Deployment & DevOps

### 8.1 Infrastructure as Code

```yaml
# AWS SAM template structure
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31

Resources:
  # API Gateway
  EstuaryAPI:
    Type: AWS::Serverless::Api
    Properties:
      StageName: prod
      Auth:
        DefaultAuthorizer: CognitoAuthorizer
  
  # Lambda Functions
  VoiceProcessorFunction:
    Type: AWS::Serverless::Function
    Properties:
      Runtime: nodejs20.x
      Handler: voice-processor.handler
      Events:
        S3Upload:
          Type: S3
          Properties:
            Bucket: !Ref VoiceUploadBucket
            Events: s3:ObjectCreated:*
  
  # DynamoDB
  SustainCredLedger:
    Type: AWS::DynamoDB::Table
    Properties:
      BillingMode: PAY_PER_REQUEST
      StreamSpecification:
        StreamViewType: NEW_AND_OLD_IMAGES
```

### 8.2 CI/CD Pipeline

```
GitHub → GitHub Actions → AWS CodeBuild → SAM Deploy → CloudFormation
  │
  ├─ Unit Tests (Jest)
  ├─ Integration Tests (Postman/Newman)
  ├─ Security Scan (Snyk)
  └─ Deploy to Staging → Manual Approval → Production
```

---

## 9. Scalability & Performance

### 9.1 Performance Targets

| Metric | Target | Strategy |
|--------|--------|----------|
| Voice transcription | < 10s for 2min audio | Parallel Bhashini + AWS Transcribe |
| Profile search | < 500ms | ElastiCache + PostGIS indexes |
| API response (p95) | < 1s | Lambda provisioned concurrency |
| Offline sync | < 30s for 100 records | Batch GraphQL mutations |

### 9.2 Scaling Strategy

- **Lambda:** Auto-scales to 1000 concurrent executions
- **DynamoDB:** On-demand pricing, auto-scales to traffic
- **RDS:** Start with db.t4g.medium, scale to Multi-AZ
- **CDN:** CloudFront for static assets (icons, audio guides)

---

## 10. Monitoring & Observability

```
CloudWatch Metrics → CloudWatch Alarms → SNS → PagerDuty
     │
     ├─ Lambda errors > 1%
     ├─ API latency > 2s
     ├─ DynamoDB throttles
     └─ Voice processing failures

X-Ray Traces → Service Map → Bottleneck identification
```

**Key Dashboards:**
1. Voice Processing Pipeline (success rate, latency)
2. SustainCred Transactions (volume, fraud detection)
3. User Engagement (DAU, voice uploads, matches)

---

## 11. Modular Implementation Roadmap

### Phase 1: MVP (8 weeks)
- **Week 1-2:** Voice upload + Bhashini integration
- **Week 3-4:** Profile storage + basic matching
- **Week 5-6:** SustainCred ledger (DynamoDB)
- **Week 7-8:** Mobile app (voice recording + profile view)

### Phase 2: Core Features (6 weeks)
- **Week 9-10:** Resource exchange marketplace
- **Week 11-12:** Offline sync (AppSync)
- **Week 13-14:** Icon-based UI + multi-language

### Phase 3: Scale & Optimize (4 weeks)
- **Week 15-16:** Recommendation engine (SageMaker)
- **Week 17-18:** Analytics dashboard + monitoring

---

## 12. Risk Mitigation

| Risk | Impact | Mitigation |
|------|--------|------------|
| Bhashini API downtime | High | Fallback to AWS Transcribe |
| Poor voice quality | Medium | Prompt user to re-record, noise reduction |
| Low adoption (literacy) | High | Partner with NGOs for onboarding support |
| Credit fraud | Medium | Transaction limits, manual review for large amounts |
| Offline sync conflicts | Low | Last-write-wins with audit trail |

---

## 13. Success Metrics

1. **Adoption:** 10,000 worker profiles in 6 months
2. **Engagement:** 60% monthly active users
3. **Matching:** 500 successful placements in Year 1
4. **Resource Exchange:** 200 barter transactions in Year 1
5. **Inclusion:** 80% of users complete profile via voice only

---

## Appendix A: Glossary

- **SustainCred:** Social currency unit for resource exchange
- **EARS:** Easy Approach to Requirements Syntax
- **Bhashini:** Government of India's Indic language AI platform
- **Worker:** Blue-collar/informal sector job seeker
- **NGO:** Non-profit providing training/resources
- **Startup:** Small business seeking local talent

---

## Appendix B: References

- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)
- [Bhashini API Documentation](https://bhashini.gov.in/en/developers)
- [AWS Bedrock Best Practices](https://docs.aws.amazon.com/bedrock/)
- [React Native Offline-First](https://github.com/redux-offline/redux-offline)

---

**Document Status:** Ready for Implementation  
**Next Steps:** Break down into Kiro-executable tasks with acceptance criteria

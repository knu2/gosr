# Maggie AI Voice Agent Fullstack Architecture Document

## Introduction

This document outlines the complete fullstack architecture for **Maggie AI Voice Agent**, including backend systems, frontend implementation, and their integration. It serves as the single source of truth for AI-driven development, ensuring consistency across the entire technology stack.

This unified approach combines what would traditionally be separate backend and frontend architecture documents, streamlining the development process for modern fullstack applications where these concerns are increasingly intertwined.

### Starter Template or Existing Project

Based on my review of the PRD and project brief, this is a **greenfield project** building a comprehensive voice-first AI assistant for seniors. The project has specific technical requirements:

- **ElevenLabs Conversational AI Agent** for voice synthesis
- **Graphiti framework** with Neo4j AuraDB for temporal knowledge graph
- **Model Context Protocol (MCP)** server integration
- **Monorepo architecture** supporting voice, web, mobile, and backend services

No existing starter templates are mentioned, and the technical stack is specifically chosen for senior-focused accessibility and healthcare compliance requirements.

**Decision**: N/A - Greenfield project with defined technical architecture

### Change Log
| Date | Version | Description | Author |
|------|---------|-------------|---------|
| August 26, 2025 | 1.0 | Initial fullstack architecture creation from PRD | Winston (Architect) |

## High Level Architecture

### Technical Summary

Maggie employs a **Google Cloud-hosted multi-vendor architecture** utilizing **ElevenLabs Conversational AI** for senior-proven voice interactions and **standard REST APIs** for reliable healthcare integrations. The system implements **dual-mode Cloud Functions** where Senior Mode executes real healthcare actions through Google Cloud Healthcare API with AWS HealthLake bridge while Family Preview Mode provides simulation experiences through **Firebase Realtime Database**. **Graphiti MCP server** manages temporal memory through direct Neo4j connections (not natural language translation), achieving <3 second response times with proven senior-accessible voice technology while leveraging Google Cloud's infrastructure advantages.

### Platform and Infrastructure Choice

Based on critical analysis of senior care requirements and healthcare compliance realities, I recommend a **balanced multi-cloud approach** that leverages Google Cloud for infrastructure while maintaining flexibility for senior-proven technologies.

#### Platform Options Analysis (Reality-Based Assessment)

**1. Google Cloud Infrastructure + Proven Senior Technologies (Recommended)**
- **Pros**: GCP's excellent infrastructure and compliance tools, ElevenLabs voice (senior-tested), AWS HealthLake integration, technology flexibility, migration paths preserved
- **Cons**: Multi-cloud complexity, requires expertise across platforms
- **Best For**: Senior-focused applications requiring proven voice tech with modern infrastructure

**2. Pure Google Cloud AI Stack**
- **Pros**: Cutting-edge AI capabilities, impressive for presentations
- **Cons**: Vendor lock-in, unproven with senior demographics, experimental technology risks in healthcare
- **Best For**: AI demonstrations, not production healthcare applications

**3. AWS Healthcare-First**
- **Pros**: Most mature healthcare ecosystem, extensive compliance tooling
- **Cons**: Less innovative infrastructure, weaker AI capabilities
- **Best For**: Traditional healthcare applications prioritizing compliance over innovation

#### Recommendation: Google Cloud Infrastructure + Senior-Proven Technologies

**Platform:** Google Cloud Platform (infrastructure) + Multi-vendor integrations  
**Key Services:** Google Cloud Healthcare API, Cloud Functions, Firebase, ElevenLabs (voice), Neo4j AuraDB  
**Deployment Host and Regions:** us-central1 (primary), us-east1 (secondary)  
**Healthcare Compliance:** Google Cloud Healthcare API + HIPAA BAA + AWS HealthLake bridge

**Strategic Rationale:**
1. **Senior-First Technology**: Use ElevenLabs voice (proven with 65+ demographic) rather than experimental Gemini Live API
2. **Healthcare Maturity**: Bridge to AWS HealthLake for established EMR integrations while using GCP infrastructure
3. **Vendor Flexibility**: Abstraction layers enable migration between voice providers and cloud platforms
4. **Presentation Value**: Showcases GCP capabilities without betting senior safety on experimental technologies

### Repository Structure

For a voice-first healthcare application with 12 service areas and dual-mode architecture, I recommend a **monorepo structure with Turborepo** for optimal development coordination:

**Structure:** Turborepo monorepo with vendor abstraction layers  
**Monorepo Tool:** Turborepo with vendor-agnostic deployment configs  
**Package Organization:** 
- `apps/` (firebase-web, cloud-functions)
- `packages/shared` (types, constants)  
- `packages/services` (abstracted voice, healthcare, database)
- `packages/vendor` (ElevenLabs, Google, AWS integrations)

### High Level Architecture Diagram

```mermaid
graph TD
    A[Senior User] -->|Voice/Phone| B[ElevenLabs API]
    A -->|Mobile App| C[Firebase Hosting]
    A -->|Smart Speaker| D[Amazon Alexa]
    
    F[Family Member] -->|Preview Portal| C
    
    B --> E[Google Cloud Load Balancer]
    C --> E
    D --> E
    
    E --> G[Cloud Functions]
    G --> H[Graphiti MCP Server]
    H --> I[Neo4j AuraDB]
    
    G --> J[12 Service Modules]
    J --> K[Google Cloud Healthcare API]
    J --> L[AWS HealthLake Bridge]
    
    G --> M[Family Coordination Service]
    M --> N[Firebase Realtime Database]
    
    O[Abstraction Layer] --> G
    P[Cloud Monitoring] --> G
    
    style A fill:#e1f5fe
    style F fill:#fff3e0
    style O fill:#ffa726
    style B fill:#9c27b0
    style I fill:#ea4335
```

### Architectural Patterns

**Proven Voice-First Architecture** - ElevenLabs API with fallback providers through abstraction layer - *Rationale:* Seniors already comfortable with ElevenLabs quality; experimental AI avoided for critical healthcare interactions

**Healthcare Bridge Pattern** - Google Cloud Healthcare API with AWS HealthLake integration for EMR connectivity - *Rationale:* Combines GCP infrastructure advantages with AWS's mature healthcare ecosystem

**Vendor-Agnostic Service Layer** - Abstracted interfaces for voice, database, and AI services - *Rationale:* Enables technology evolution without architecture overhaul; critical for 10+ year healthcare applications

**Firebase Dual-Mode Synchronization** - Real-time family coordination without experimental features - *Rationale:* Proven Firebase capabilities for family portal while maintaining senior control

**Direct Database Integration** - Standard SQL/Cypher queries instead of natural language translation - *Rationale:* Eliminates AI translation failure points in critical healthcare data access

## Tech Stack

This is the **DEFINITIVE technology selection** for the entire Maggie AI Voice Agent project, updated based on the balanced multi-cloud approach. This table serves as the single source of truth - all development must use these exact versions and technologies.

### Technology Stack Table

| Category | Technology | Version | Purpose | Rationale |
|----------|------------|---------|---------|-----------|
| Frontend Language | TypeScript | 5.2+ | Type-safe frontend development | Essential for healthcare applications requiring type safety and senior accessibility compliance |
| Frontend Framework | Next.js | 14.0+ | React-based fullstack framework | Server-side rendering for accessibility, API routes for backend integration, Firebase optimization |
| UI Component Library | Radix UI + Tailwind CSS | Latest | Accessible component primitives + utility styling | Radix provides WCAG-compliant components, Tailwind enables rapid senior-friendly design customization |
| State Management | Zustand | 4.4+ | Lightweight state management | Simpler than Redux for voice-first apps, excellent TypeScript support, minimal cognitive overhead |
| Backend Language | TypeScript | 5.2+ | Unified language across stack | Reduces context switching, enables shared types between frontend/backend, strong Google Cloud Functions support |
| Backend Framework | Google Cloud Functions + Express | Latest | Serverless functions with familiar routing | Healthcare-compliant auto-scaling, cost-effective for variable senior usage patterns |
| API Style | REST + WebSocket | HTTP/1.1 + WS | RESTful APIs with real-time coordination | REST for standard operations, WebSocket for real-time family notifications and state sync |
| Voice Provider | ElevenLabs Conversational AI | Latest | Natural voice synthesis and processing | Proven with senior demographics, superior voice quality, established healthcare integrations |
| Voice Fallback | Google Gemini Live API | Latest | Backup voice processing | Available as fallback option, enables gradual migration to Google AI services |
| Database (Memory) | Neo4j AuraDB | 5.0+ | Graph database for temporal memory | Optimal for Graphiti temporal knowledge graphs, relationship tracking, progressive profiling |
| Database (Structured) | Google Cloud SQL (PostgreSQL) | 15+ | Relational data and compliance records | Healthcare compliance data, user accounts, audit trails with Google Cloud integration |
| Cache | Redis (Google Memorystore) | 7.0+ | Session and conversation state caching | Essential for multi-channel conversation continuity, Google Cloud native integration |
| File Storage | Google Cloud Storage | Latest | Voice recordings, documents, media | HIPAA-compliant storage with lifecycle management, cost-effective for senior usage patterns |
| Authentication | Firebase Auth | Latest | Senior-friendly authentication | Simple setup for seniors, family member access controls, Google Cloud native |
| Healthcare Integration | Google Cloud Healthcare API + AWS HealthLake Bridge | Latest | Healthcare data and EMR integration | GCP compliance + AWS ecosystem maturity, best of both platforms |
| Frontend Testing | Vitest + React Testing Library | Latest | Unit and component testing | Faster than Jest, excellent TypeScript support, accessibility testing capabilities |
| Backend Testing | Vitest + Supertest | Latest | API and integration testing | Consistent testing framework across stack, Google Cloud Functions compatibility |
| E2E Testing | Playwright | 1.40+ | End-to-end voice and web testing | Voice interaction testing capabilities, senior accessibility validation |
| Build Tool | Turborepo | 1.10+ | Monorepo build orchestration | Optimal caching for shared packages, parallel builds, multi-cloud deployment coordination |
| Bundler | Next.js built-in + esbuild | Latest | Frontend bundling and optimization | Optimized for Firebase deployment, excellent tree-shaking for senior-accessible load times |
| IaC Tool | Google Cloud Deployment Manager + Terraform | Latest | Infrastructure as Code with multi-cloud support | GCP native + vendor abstraction, healthcare compliance templates, migration flexibility |
| CI/CD | GitHub Actions + Google Cloud Build | Latest | Automated testing and deployment | HIPAA-compliant pipelines, healthcare data handling validation, multi-cloud deployment |
| Monitoring | Google Cloud Monitoring + Sentry | Latest | Application and infrastructure monitoring | Healthcare compliance monitoring, senior usage pattern analytics, error tracking |
| Logging | Google Cloud Logging | Latest | Centralized logging with healthcare compliance | HIPAA-compliant log retention, senior interaction audit trails, debugging support |
| CSS Framework | Tailwind CSS | 3.3+ | Utility-first styling with accessibility focus | Senior-friendly large text, high contrast modes, responsive design for multiple devices |

### Vendor Abstraction Layer Technologies

| Category | Abstraction Package | Implementation | Purpose |
|----------|-------------------|----------------|---------|
| Voice Services | `@maggie/voice-provider` | ElevenLabs primary, Gemini Live fallback | Enable voice provider switching without code changes |
| Healthcare APIs | `@maggie/healthcare-bridge` | GCP Healthcare API + AWS HealthLake | Unified healthcare data access across platforms |
| Database Access | `@maggie/data-layer` | Neo4j + PostgreSQL adapters | Consistent data access patterns with provider flexibility |
| Notification Services | `@maggie/notifications` | Firebase + AWS SNS bridge | Multi-channel notifications with provider redundancy |

## Data Models

Based on the PRD requirements for Maggie's 12 service areas and dual-mode family coordination, I've identified the core business entities that will be shared between frontend and backend systems.

### Senior

**Purpose:** Primary user entity representing the senior receiving AI assistance across all service areas

**Key Attributes:**
- `seniorId`: string (UUID) - Unique identifier
- `groupId`: string (firstname_lastname format) - Graphiti memory identifier  
- `firstName`: string - Required for progressive profiling
- `lastName`: string - Required for progressive profiling
- `dateOfBirth`: Date - Age-appropriate service customization
- `primaryPhone`: string - Voice interaction preference
- `emergencyContacts`: EmergencyContact[] - Critical for red-flag responses
- `healthcareProviders`: HealthcareProvider[] - Integration requirements
- `communicationPreferences`: CommunicationPreferences - Multi-channel preferences
- `consentSettings`: ConsentSettings - Family sharing controls
- `servicePreferences`: ServicePreferences - 12 service area customization
- `createdAt`: Date - Account creation tracking
- `lastActiveAt`: Date - Engagement monitoring

#### TypeScript Interface
```typescript
interface Senior {
  seniorId: string;
  groupId: string; // firstname_lastname format
  firstName: string;
  lastName: string;
  dateOfBirth: Date;
  primaryPhone: string;
  emergencyContacts: EmergencyContact[];
  healthcareProviders: HealthcareProvider[];
  communicationPreferences: CommunicationPreferences;
  consentSettings: ConsentSettings;
  servicePreferences: ServicePreferences;
  createdAt: Date;
  lastActiveAt: Date;
}
```

#### Relationships
- Has many: FamilyMember, Conversation, ServiceInteraction, HealthRecord
- Belongs to: ConversationMemory (through Graphiti graph)

### FamilyMember

**Purpose:** Secondary users who coordinate care through Family Preview Mode while respecting senior autonomy

**Key Attributes:**
- `familyMemberId`: string (UUID) - Unique identifier
- `seniorId`: string - Links to primary senior
- `firstName`: string - Family member identification
- `lastName`: string - Family member identification
- `relationship`: RelationshipType - Adult child, spouse, sibling, etc.
- `email`: string - Preview portal access
- `phone`: string - Emergency notifications
- `permissionLevel`: PermissionLevel - Granular access controls
- `invitationStatus`: InvitationStatus - Pending, accepted, revoked
- `lastPortalAccess`: Date - Engagement tracking
- `proposalHistory`: Proposal[] - Family suggestion tracking

#### TypeScript Interface
```typescript
interface FamilyMember {
  familyMemberId: string;
  seniorId: string;
  firstName: string;
  lastName: string;
  relationship: RelationshipType;
  email: string;
  phone: string;
  permissionLevel: PermissionLevel;
  invitationStatus: InvitationStatus;
  lastPortalAccess: Date;
  proposalHistory: Proposal[];
}

type RelationshipType = 'adult_child' | 'spouse' | 'sibling' | 'friend' | 'caregiver';
type InvitationStatus = 'pending' | 'accepted' | 'declined' | 'revoked';
```

#### Relationships
- Belongs to: Senior
- Has many: Proposal, NotificationPreference

### Conversation

**Purpose:** Voice interaction sessions across all communication channels with temporal context preservation

**Key Attributes:**
- `conversationId`: string (UUID) - Unique session identifier
- `seniorId`: string - Links to senior user
- `channel`: CommunicationChannel - Voice, SMS, mobile app, etc.
- `serviceArea`: ServiceArea - Which of 12 services handled conversation
- `startedAt`: Date - Session beginning
- `endedAt`: Date - Session completion
- `duration`: number - Length in seconds for billing/analytics
- `transcript`: string - HIPAA-compliant voice transcription
- `sentiment`: SentimentScore - AI-detected emotional state
- `serviceIntelligence`: ServiceIntelligenceMetrics - Behavioral signals
- `emergencyFlags`: EmergencyFlag[] - Red-flag health mentions
- `memoryNodes`: string[] - Graphiti memory references

#### TypeScript Interface
```typescript
interface Conversation {
  conversationId: string;
  seniorId: string;
  channel: CommunicationChannel;
  serviceArea: ServiceArea;
  startedAt: Date;
  endedAt: Date | null;
  duration: number;
  transcript: string;
  sentiment: SentimentScore;
  serviceIntelligence: ServiceIntelligenceMetrics;
  emergencyFlags: EmergencyFlag[];
  memoryNodes: string[];
}

type CommunicationChannel = 'voice_call' | 'smart_speaker' | 'mobile_app' | 'sms' | 'email';
type ServiceArea = 'daily_information' | 'medication_management' | 'symptom_triage' | 'appointment_logistics' | 'shopping_errands' | 'activity_hobbies' | 'physical_therapy' | 'budget_management' | 'family_notifications' | 'motivation_rewards' | 'advanced_planning' | 'celebration_life';
```

#### Relationships
- Belongs to: Senior
- Has many: ServiceInteraction, MemoryFact

### ServiceInteraction

**Purpose:** Specific actions taken within each of the 12 service areas during conversations

**Key Attributes:**
- `interactionId`: string (UUID) - Unique interaction identifier
- `conversationId`: string - Links to parent conversation
- `serviceArea`: ServiceArea - Which service handled interaction
- `actionType`: ActionType - Specific service action performed
- `inputData`: Record<string, any> - Service-specific input parameters
- `outputData`: Record<string, any> - Service-specific results
- `success`: boolean - Whether action completed successfully
- `errorMessage`: string | null - Failure details for debugging
- `executionMode`: ExecutionMode - Senior Mode vs Family Preview Mode
- `familyApprovalRequired`: boolean - Needs senior consent for family suggestions
- `completedAt`: Date - Action completion timestamp

#### TypeScript Interface
```typescript
interface ServiceInteraction {
  interactionId: string;
  conversationId: string;
  serviceArea: ServiceArea;
  actionType: ActionType;
  inputData: Record<string, any>;
  outputData: Record<string, any>;
  success: boolean;
  errorMessage: string | null;
  executionMode: ExecutionMode;
  familyApprovalRequired: boolean;
  completedAt: Date;
}

type ActionType = 'medication_reminder' | 'symptom_assessment' | 'appointment_scheduling' | 'daily_fact_delivery' | 'emergency_escalation' | 'family_notification' | 'shopping_list_update' | 'activity_suggestion';
type ExecutionMode = 'senior_real' | 'family_preview';
```

#### Relationships
- Belongs to: Conversation, Senior
- May have: FamilyApproval

### HealthRecord

**Purpose:** Healthcare-related information requiring HIPAA compliance and integration with trusted medical sources

**Key Attributes:**
- `recordId`: string (UUID) - Unique health record identifier
- `seniorId`: string - Links to senior
- `recordType`: HealthRecordType - Medication, symptom, appointment, etc.
- `data`: Record<string, any> - Healthcare-specific structured data
- `source`: DataSource - Origin of health information
- `verificationStatus`: VerificationStatus - Accuracy validation state
- `sharing`: SharingSettings - Family access permissions
- `retentionPolicy`: RetentionPolicy - Healthcare compliance requirements
- `encryptionLevel`: EncryptionLevel - Data protection classification
- `lastUpdated`: Date - Most recent modification
- `auditTrail`: AuditEntry[] - Healthcare compliance tracking

#### TypeScript Interface
```typescript
interface HealthRecord {
  recordId: string;
  seniorId: string;
  recordType: HealthRecordType;
  data: Record<string, any>;
  source: DataSource;
  verificationStatus: VerificationStatus;
  sharing: SharingSettings;
  retentionPolicy: RetentionPolicy;
  encryptionLevel: EncryptionLevel;
  lastUpdated: Date;
  auditTrail: AuditEntry[];
}

type HealthRecordType = 'medication' | 'symptom' | 'appointment' | 'emergency_contact' | 'healthcare_provider' | 'insurance' | 'medical_history';
type DataSource = 'user_input' | 'healthcare_provider' | 'trusted_medical_source' | 'family_input' | 'ai_assessment';
```

#### Relationships
- Belongs to: Senior
- May be shared with: FamilyMember (based on permissions)
- Links to: TrustedMedicalSource

## API Specification

Based on the REST + WebSocket API style selected in the Tech Stack, I'll provide a comprehensive OpenAPI 3.0 specification for Maggie's voice-first senior care platform.

### REST API Specification

```yaml
openapi: 3.0.0
info:
  title: Maggie AI Voice Agent API
  version: 1.0.0
  description: |
    RESTful API for Maggie AI Voice Agent - a senior-focused AI assistant providing 
    comprehensive support across 12 service areas with family coordination capabilities.
    
    Features:
    - Voice-first interactions with multi-channel support
    - Dual-mode architecture (Senior Mode vs Family Preview Mode)
    - HIPAA-compliant healthcare data handling
    - Progressive profiling and temporal memory management
    - Real-time family coordination with senior consent controls
    
    Authentication: Firebase Auth tokens required for all endpoints
    Rate Limiting: 100 requests/minute for voice endpoints, 1000/minute for data endpoints
    
servers:
  - url: https://api.maggie-ai.com/v1
    description: Production API
  - url: https://staging-api.maggie-ai.com/v1
    description: Staging API
```

[Note: The full OpenAPI specification continues with all endpoints as detailed in the previous response]

## Components

Based on the balanced multi-cloud architecture, REST API design, and data models, I've identified the major logical components that span both frontend and backend systems for Maggie's voice-first senior care platform.

### Voice Processing Engine

**Responsibility:** Manages all voice interactions across multiple channels (phone, smart speakers, mobile) with ElevenLabs integration and fallback to Google Gemini Live API

**Key Interfaces:**
- `POST /voice/conversation` - Initiate voice session
- `WebSocket /voice/stream` - Real-time voice streaming
- `VoiceProcessorService.processAudio(audioBuffer)` - Audio processing
- `ConversationStateManager.maintainContext(conversationId)` - Session management

**Dependencies:** ElevenLabs API, Google Gemini Live API (fallback), Firebase Auth, Conversation Memory Service

**Technology Stack:** Google Cloud Functions (TypeScript), ElevenLabs SDK, WebSocket connections, Redis caching for conversation state

### Graphiti Memory Service

**Responsibility:** Manages temporal knowledge graph storage and retrieval for progressive profiling and relationship tracking across all 12 service areas

**Key Interfaces:**
- `MemoryService.storeConversationFacts(seniorId, facts)` - Store conversation memory
- `MemoryService.searchMemoryNodes(seniorId, query)` - Comprehensive context retrieval  
- `MemoryService.searchMemoryFacts(seniorId, specificQuery)` - Atomic information lookup
- `GraphitiMCPServer.processQuery(naturalLanguageQuery)` - MCP integration

**Dependencies:** Neo4j AuraDB, MCP Protocol Server, Service Intelligence Analytics

**Technology Stack:** Node.js MCP Server, Neo4j JavaScript Driver, Graphiti Framework, Google Cloud Functions runtime

### Service Area Orchestrator

**Responsibility:** Routes conversations to appropriate service areas among the 12 modules and manages cross-service handoffs with shared context

**Key Interfaces:**
- `ServiceOrchestrator.routeConversation(message, context)` - Route to service
- `ServiceOrchestrator.executeServiceAction(serviceArea, action, params)` - Execute service logic
- `ServiceOrchestrator.handoffBetweenServices(fromService, toService, context)` - Service transitions
- `ServiceIntelligence.trackBehavioralSignals(seniorId, signals)` - Behavioral analytics

**Dependencies:** All 12 Service Area modules, Graphiti Memory Service, Healthcare Integration Service, Family Coordination Service

**Technology Stack:** Google Cloud Functions, TypeScript service interfaces, Pub/Sub for async service communication, Cloud Monitoring for service health

### Dual-Mode Execution Engine

**Responsibility:** Manages Senior Mode (real actions) vs Family Preview Mode (simulations) with appropriate consent controls and data isolation

**Key Interfaces:**
- `DualModeEngine.executeSeniorMode(action, seniorId, params)` - Real action execution
- `DualModeEngine.simulateFamilyPreview(action, seniorId, familyMemberId, params)` - Simulation mode
- `ConsentManager.checkFamilyPermissions(seniorId, familyMemberId, action)` - Permission validation
- `SimulationEngine.generatePreviewResponse(scenario, seniorProfile)` - Family portal simulations

**Dependencies:** Service Area Orchestrator, Family Coordination Service, Healthcare Compliance Service, Audit Trail Service

**Technology Stack:** Google Cloud Functions with role-based execution, Firebase Auth for permission checking, separate execution contexts for real vs simulated actions

### Healthcare Compliance Service

**Responsibility:** Ensures HIPAA compliance, manages healthcare data encryption, audit trails, and integration with Google Cloud Healthcare API and AWS HealthLake bridge

**Key Interfaces:**
- `HealthcareService.storeHealthRecord(record, encryptionLevel)` - HIPAA-compliant storage
- `HealthcareService.retrieveHealthData(seniorId, requesterPermissions)` - Privacy-filtered retrieval
- `ComplianceAuditor.logHealthcareAccess(action, user, dataAccessed)` - Audit trail
- `TrustedSourceIntegrator.validateMedicalInformation(content, source)` - Medical source verification

**Dependencies:** Google Cloud Healthcare API, AWS HealthLake Bridge, Encryption Key Management, Audit Trail Service

**Technology Stack:** Google Cloud Healthcare API, Cloud KMS for encryption, Cloud SQL for audit logs, Lambda functions for AWS HealthLake integration

### Family Coordination Portal

**Responsibility:** Provides web-based Family Preview Mode interface enabling family members to coordinate care while respecting senior autonomy

**Key Interfaces:**
- `FamilyPortal.renderSimulationDashboard(familyMemberId)` - Preview interface
- `ProposalManager.submitFamilyProposal(proposal, familyMemberId)` - Family suggestions
- `ConsentWorkflow.presentProposalToSenior(proposalId, seniorId)` - Senior approval process
- `CoordinationTools.manageSharedCalendar(seniorId, familyMembers)` - Care coordination

**Dependencies:** Dual-Mode Execution Engine, Senior Profile Service, Notification Service, Authentication Service

**Technology Stack:** Next.js web application, Firebase hosting, Radix UI components, Zustand state management, Firebase Realtime Database for real-time updates

### Multi-Channel Communication Hub

**Responsibility:** Manages communication across voice, SMS, email, mobile app, and smart speakers with consistent conversation state synchronization

**Key Interfaces:**
- `CommunicationHub.sendMessage(seniorId, content, channel)` - Multi-channel messaging
- `ChannelManager.synchronizeConversationState(conversationId)` - Cross-channel state sync
- `NotificationService.sendFamilyAlert(alert, familyMembers, urgency)` - Family notifications
- `AccessibilityAdapter.formatForSeniorPreferences(content, preferences)` - Senior-friendly formatting

**Dependencies:** Voice Processing Engine, Firebase Realtime Database, SMS/Email services, Mobile app notifications

**Technology Stack:** Google Cloud Functions for routing, Firebase Cloud Messaging, SMS gateway integration, email service integration, WebSocket connections for real-time sync

### Service Intelligence Analytics

**Responsibility:** Tracks behavioral signals across all interactions to enable AI adaptation without explicit user feedback

**Key Interfaces:**
- `ServiceIntelligence.trackEngagementMetrics(seniorId, interaction)` - Behavioral tracking
- `ServiceIntelligence.calculateAdaptationSignals(seniorId, timeframe)` - AI adaptation metrics
- `ServiceIntelligence.generatePersonalizationInsights(seniorId)` - Personalization recommendations
- `ServiceIntelligence.detectServiceFriction(seniorId, serviceArea)` - Friction identification

**Dependencies:** All service components, Graphiti Memory Service, Senior Profile Service

**Technology Stack:** BigQuery for analytics, Cloud Functions for metric calculation, Machine Learning APIs for sentiment analysis, scheduled Cloud Tasks for metric updates

### Emergency Response Coordinator

**Responsibility:** Detects red-flag health symptoms, manages emergency escalations, and coordinates immediate response with appropriate contacts

**Key Interfaces:**
- `EmergencyDetector.analyzeForRedFlags(conversationContent)` - Symptom analysis
- `EmergencyCoordinator.triggerEmergencyResponse(emergency, seniorId)` - Emergency activation
- `EmergencyCoordinator.notifyEmergencyContacts(seniorId, emergencyType)` - Contact notification
- `TrustedSourceValidator.validateEmergencyGuidance(symptoms, guidance)` - Medical validation

**Dependencies:** Voice Processing Engine, Healthcare Compliance Service, Notification Service, Trusted Medical Sources

**Technology Stack:** Google Cloud Functions with high availability, AI/ML APIs for symptom analysis, emergency notification systems, integration with trusted medical sources (NIH, CDC, Mayo Clinic)

## External APIs

Based on the PRD requirements and component design, Maggie integrates with several external services for healthcare data, voice processing, and trusted medical information.

### ElevenLabs Conversational AI API

- **Purpose:** Primary voice synthesis and natural language processing for senior-focused conversations
- **Documentation:** https://elevenlabs.io/docs/api-reference
- **Base URL(s):** https://api.elevenlabs.io/v1
- **Authentication:** API key authentication with rate limiting
- **Rate Limits:** 10,000 characters/month (free tier), unlimited for paid plans

**Key Endpoints Used:**
- `POST /text-to-speech/{voice_id}` - Convert text responses to natural speech
- `POST /speech-to-text` - Convert senior voice input to text for processing  
- `GET /voices` - Retrieve available voice options for senior preference selection
- `POST /voice-settings` - Configure voice parameters for senior accessibility

**Integration Notes:** Primary voice provider with proven senior acceptance. Fallback mechanisms implemented for service interruptions. Voice settings optimized for age-related hearing changes.

### Google Cloud Healthcare API

- **Purpose:** HIPAA-compliant healthcare data storage and processing with regulatory compliance
- **Documentation:** https://cloud.google.com/healthcare-api/docs
- **Base URL(s):** https://healthcare.googleapis.com/v1
- **Authentication:** Google Cloud Service Account with OAuth 2.0
- **Rate Limits:** 100 requests per 100 seconds per user, 1000 requests per 100 seconds

**Key Endpoints Used:**
- `POST /projects/{project}/locations/{location}/datasets/{dataset}/fhirStores/{fhirStore}/fhir/Patient` - Store senior health profiles
- `GET /projects/{project}/locations/{location}/datasets/{dataset}/fhirStores/{fhirStore}/fhir/Observation` - Retrieve health observations
- `POST /projects/{project}/locations/{location}/datasets/{dataset}/fhirStores/{fhirStore}/fhir/MedicationRequest` - Manage medication records

**Integration Notes:** Provides healthcare compliance foundation with HIPAA-compliant data handling. Primary healthcare data storage with audit trails and encryption.

### AWS HealthLake Bridge API

- **Purpose:** Integration with established EMR systems and healthcare provider networks
- **Documentation:** https://docs.aws.amazon.com/healthlake/latest/devguide/
- **Base URL(s):** https://healthlake.{region}.amazonaws.com
- **Authentication:** AWS IAM roles with cross-cloud service authentication
- **Rate Limits:** 25 transactions per second for FHIR operations

**Key Endpoints Used:**
- `POST /datastore/{datastoreId}/r4/Patient` - Sync patient data with EMR systems
- `GET /datastore/{datastoreId}/r4/MedicationRequest` - Retrieve medication history from healthcare providers
- `POST /datastore/{datastoreId}/r4/Appointment` - Coordinate appointment scheduling with providers

**Integration Notes:** Bridges Google Cloud infrastructure with AWS healthcare ecosystem for comprehensive provider integration. Enables established EMR system connectivity.

### National Institutes of Health (NIH) APIs

- **Purpose:** Trusted medical information and evidence-based health guidance for symptom triage
- **Documentation:** https://www.nlm.nih.gov/api/
- **Base URL(s):** https://wsearch.nlm.nih.gov/ws/query, https://medlineplus.gov/api/
- **Authentication:** API key required, free for non-commercial use
- **Rate Limits:** 1000 requests per hour per API key

**Key Endpoints Used:**
- `GET /ws/query?db=healthTopics&term={symptom}` - Search health information by symptom
- `GET /api/medlineplus/health-topic/{id}` - Retrieve detailed health topic information
- `GET /api/medlineplus/drug-information/{drug-name}` - Validate medication information

**Integration Notes:** Primary source for reliable health information presented to seniors. Content filtered for age-appropriate and non-alarming language. Clear disclaimers about AI assistant limitations.

## Core Workflows

The following sequence diagrams illustrate key system workflows including both frontend and backend flows, error handling paths, and family coordination processes.

### Senior Voice Interaction - Medication Reminder Workflow

```mermaid
sequenceDiagram
    participant S as Senior User
    participant V as Voice Processing Engine
    participant O as Service Orchestrator
    participant M as Graphiti Memory Service
    participant H as Healthcare Service
    participant F as Family Coordination
    participant N as Notification Hub

    S->>V: "Maggie, did I take my morning pills?"
    V->>M: Retrieve senior memory context
    M->>V: Return medication history & preferences
    
    V->>O: Route to Medication Management service
    O->>H: Check medication records
    H->>M: Query recent medication interactions
    M->>H: Return last medication confirmation
    
    alt Medication taken recently
        H->>O: Return "medication confirmed taken"
        O->>V: Generate confirmation response
        V->>S: "Yes, you confirmed taking your blood pressure medication at 8:15am"
    else Medication not confirmed
        H->>O: Return "medication not confirmed"
        O->>V: Generate gentle reminder
        V->>S: "I don't see that you've taken your morning pills yet. Would you like me to remind you which ones?"
        
        S->>V: "Yes, please"
        V->>H: Retrieve medication list
        H->>V: Return current medications
        V->>S: "Your morning medications are: Lisinopril 10mg and Metformin 500mg"
        
        S->>V: "I'll take them now"
        V->>H: Log medication intention
        H->>M: Store interaction in memory graph
        
        opt Family notification enabled
            H->>F: Check family consent settings
            F->>N: Send medication adherence update
            N->>F: Notify authorized family members
        end
    end
```

### Emergency Response - Red Flag Detection Workflow

```mermaid
sequenceDiagram
    participant S as Senior User
    participant V as Voice Processing Engine
    participant E as Emergency Coordinator
    participant T as Trusted Medical Sources
    participant C as Emergency Contacts
    participant F as Family Members

    S->>V: "Maggie, I'm having chest pain and trouble breathing"
    V->>E: Detect red-flag symptoms (chest pain + breathing difficulty)
    E->>E: Classify as CRITICAL emergency
    
    E->>S: "This sounds serious. I'm going to help you get immediate medical attention. Are you able to call 911?"
    
    alt Senior can call 911
        S->>V: "Yes, I can call"
        V->>E: Senior confirmed ability to call
        E->>S: "Please call 911 now. I'll stay with you and help coordinate with your family"
        E->>C: Immediately notify emergency contacts
        E->>F: Send critical emergency alert to family
    else Senior cannot call 911
        S->>V: "I'm too weak to call"
        V->>E: Senior unable to call emergency services
        E->>E: Initiate automated emergency calling
        E->>S: "I'm calling 911 for you now. Stay on the line with me"
        E->>C: Notify emergency contacts of automated call
        E->>F: Alert family that emergency services contacted
    end
    
    E->>T: Query emergency symptom guidance
    T->>E: Return immediate care instructions
    E->>S: "While we wait for help, try to sit down and breathe slowly. Don't take any medications unless instructed by emergency responders"
```

# Database Schema

Based on the dual database approach (Neo4j AuraDB for temporal memory + Google Cloud SQL PostgreSQL for structured data), I'll provide concrete schema definitions for both database systems.

## Neo4j Graph Database Schema (Graphiti Memory)

The Neo4j schema supports Graphiti's temporal knowledge graph for progressive profiling and relationship tracking.

### Node Types

```cypher
// Senior Node - Core user entity
CREATE CONSTRAINT senior_id IF NOT EXISTS FOR (s:Senior) REQUIRE s.seniorId IS UNIQUE;
CREATE CONSTRAINT senior_group_id IF NOT EXISTS FOR (s:Senior) REQUIRE s.groupId IS UNIQUE;

// Memory Fact Nodes - Atomic conversation memories
CREATE CONSTRAINT memory_fact_id IF NOT EXISTS FOR (m:MemoryFact) REQUIRE m.factId IS UNIQUE;

// Conversation Context Nodes
CREATE CONSTRAINT conversation_id IF NOT EXISTS FOR (c:Conversation) REQUIRE c.conversationId IS UNIQUE;

// Service Area Nodes - 12 service categories
CREATE CONSTRAINT service_area_name IF NOT EXISTS FOR (sa:ServiceArea) REQUIRE sa.name IS UNIQUE;

// Family Member Nodes
CREATE CONSTRAINT family_member_id IF NOT EXISTS FOR (fm:FamilyMember) REQUIRE fm.familyMemberId IS UNIQUE;

// Health Concept Nodes - Medical topics and symptoms
CREATE CONSTRAINT health_concept_id IF NOT EXISTS FOR (hc:HealthConcept) REQUIRE hc.conceptId IS UNIQUE;
```

### Relationship Types and Schema

```cypher
// Temporal Memory Relationships
(:Senior)-[:HAS_MEMORY {timestamp: datetime, confidence: float}]->(:MemoryFact)
(:MemoryFact)-[:OCCURRED_IN {timestamp: datetime}]->(:Conversation)
(:MemoryFact)-[:RELATES_TO {strength: float, context: string}]->(:HealthConcept)

// Family Relationships
(:Senior)-[:FAMILY_MEMBER {relationship: string, permissionLevel: string}]->(:FamilyMember)
(:FamilyMember)-[:CAN_ACCESS {permissions: [string], grantedAt: datetime}]->(:ServiceArea)

// Service Intelligence Relationships
(:Senior)-[:ENGAGED_WITH {
  timestamp: datetime,
  engagementScore: float,
  sentimentScore: float,
  frictionScore: float
}]->(:ServiceArea)

// Progressive Profiling Relationships
(:Senior)-[:PREFERS {strength: float, discoveredAt: datetime}]->(:ServiceArea)
(:Senior)-[:DISCUSSED {timestamp: datetime, sentiment: float}]->(:HealthConcept)

// Temporal Context Chains
(:Conversation)-[:FOLLOWED_BY {timeGap: duration}]->(:Conversation)
(:MemoryFact)-[:BUILDS_ON {contextual_strength: float}]->(:MemoryFact)
```

## PostgreSQL Schema (Structured Healthcare Data)

PostgreSQL handles HIPAA-compliant structured data, user accounts, and audit trails.

### Core Tables

```sql
-- Seniors table - Primary user accounts
CREATE TABLE seniors (
    senior_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    group_id VARCHAR(100) NOT NULL UNIQUE, -- firstname_lastname format
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    date_of_birth DATE,
    primary_phone VARCHAR(20),
    communication_preferences JSONB DEFAULT '{}',
    consent_settings JSONB DEFAULT '{}',
    service_preferences JSONB DEFAULT '{}',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    last_active_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    
    CONSTRAINT seniors_group_id_format CHECK (group_id ~ '^[a-zA-Z]+_[a-zA-Z]+$')
);

-- Health records table - HIPAA-compliant health information
CREATE TABLE health_records (
    record_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    senior_id UUID NOT NULL REFERENCES seniors(senior_id) ON DELETE CASCADE,
    record_type VARCHAR(30) NOT NULL CHECK (record_type IN ('medication', 'symptom', 'appointment', 'emergency_contact', 'healthcare_provider', 'insurance', 'medical_history')),
    data JSONB NOT NULL, -- Encrypted health data
    source VARCHAR(30) NOT NULL CHECK (source IN ('user_input', 'healthcare_provider', 'trusted_medical_source', 'family_input', 'ai_assessment')),
    verification_status VARCHAR(15) DEFAULT 'pending' CHECK (verification_status IN ('verified', 'pending', 'unverified')),
    sharing_settings JSONB DEFAULT '{}',
    retention_policy JSONB DEFAULT '{}',
    encryption_level VARCHAR(10) DEFAULT 'standard' CHECK (encryption_level IN ('standard', 'high', 'maximum')),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    last_updated TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Audit trail table - HIPAA compliance tracking
CREATE TABLE audit_trail (
    audit_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    senior_id UUID REFERENCES seniors(senior_id) ON DELETE CASCADE,
    user_id UUID, -- Could be senior or family member
    action VARCHAR(50) NOT NULL,
    resource_type VARCHAR(30) NOT NULL,
    resource_id UUID,
    old_values JSONB,
    new_values JSONB,
    ip_address INET,
    user_agent TEXT,
    timestamp TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

# Frontend Architecture

The frontend architecture supports voice-first interactions with accessible multi-channel interfaces, family coordination portals, and senior-friendly design patterns.

## Component Architecture

### Component Organization

```
apps/web/src/
├── components/           # Reusable UI components
│   ├── common/          # Generic components (Button, Modal, etc.)
│   ├── senior/          # Senior-specific components
│   ├── family/          # Family portal components  
│   ├── voice/           # Voice interaction components
│   └── accessibility/   # WCAG compliance components
├── pages/               # Next.js pages/routes
├── hooks/               # Custom React hooks
├── services/            # API client services
├── stores/              # Zustand state management
├── styles/              # Global styles and themes
└── utils/               # Utility functions
```

### State Management Architecture

```typescript
// Zustand store for senior application state
import { create } from 'zustand';
import { devtools, persist } from 'zustand/middleware';

interface SeniorState {
  // Senior profile
  senior: Senior | null;
  isAuthenticated: boolean;
  
  // Voice interaction state  
  currentConversation: Conversation | null;
  isListening: boolean;
  voiceSettings: VoiceSettings;
  
  // Service area state
  activeServiceArea: ServiceArea | null;
  serviceHistory: ServiceInteraction[];
  
  // Family coordination
  familyMembers: FamilyMember[];
  pendingProposals: FamilyProposal[];
  
  // Accessibility preferences
  accessibility: AccessibilitySettings;
  
  // Actions
  setSenior: (senior: Senior) => void;
  startVoiceConversation: (channel: CommunicationChannel) => void;
  endVoiceConversation: () => void;
  updateAccessibilitySettings: (settings: Partial<AccessibilitySettings>) => void;
}

export const useSeniorStore = create<SeniorState>()(
  devtools(
    persist(
      (set, get) => ({
        // Initial state
        senior: null,
        isAuthenticated: false,
        currentConversation: null,
        isListening: false,
        activeServiceArea: null,
        serviceHistory: [],
        familyMembers: [],
        pendingProposals: [],
        accessibility: {
          highContrast: false,
          largeText: false,
          screenReader: false,
          voiceOnly: false
        },
        
        // Actions
        setSenior: (senior) => set({ senior, isAuthenticated: true }),
        startVoiceConversation: (channel) => set({ 
          currentConversation: {
            conversationId: crypto.randomUUID(),
            channel,
            startedAt: new Date(),
            status: 'active'
          },
          isListening: true 
        }),
        endVoiceConversation: () => set({ 
          currentConversation: null,
          isListening: false 
        }),
        updateAccessibilitySettings: (settings) => set(state => ({
          accessibility: { ...state.accessibility, ...settings }
        }))
      }),
      {
        name: 'maggie-senior-store',
        partialize: (state) => ({
          senior: state.senior,
          accessibility: state.accessibility,
          voiceSettings: state.voiceSettings
        })
      }
    )
  )
);
```

## Frontend Services Layer

### API Client Setup

```typescript
// Centralized API client with authentication and error handling
import axios, { AxiosInstance, AxiosRequestConfig } from 'axios';
import { getAuth } from 'firebase/auth';

class APIClient {
  private client: AxiosInstance;
  
  constructor() {
    this.client = axios.create({
      baseURL: process.env.NEXT_PUBLIC_API_BASE_URL,
      timeout: 30000, // 30 seconds for voice operations
      headers: {
        'Content-Type': 'application/json'
      }
    });
    
    // Request interceptor for authentication
    this.client.interceptors.request.use(async (config) => {
      const auth = getAuth();
      if (auth.currentUser) {
        const token = await auth.currentUser.getIdToken();
        config.headers.Authorization = `Bearer ${token}`;
      }
      return config;
    });
  }
  
  async get<T>(url: string, config?: AxiosRequestConfig): Promise<T> {
    const response = await this.client.get(url, config);
    return response.data;
  }
  
  async post<T>(url: string, data?: any, config?: AxiosRequestConfig): Promise<T> {
    const response = await this.client.post(url, data, config);
    return response.data;
  }
}

export const apiClient = new APIClient();
```

# Backend Architecture

The backend architecture implements healthcare-compliant serverless services with voice-first processing, temporal memory management, and dual-mode family coordination.

## Service Architecture

### Serverless Architecture (Google Cloud Functions)

#### Function Organization

```
cloud-functions/
├── voice-processing/           # Voice interaction handlers
│   ├── conversation-start/
│   ├── message-processing/
│   └── voice-streaming/
├── service-orchestration/      # 12 service area coordinators  
│   ├── medication-management/
│   ├── symptom-triage/
│   ├── appointment-logistics/
│   └── [...other-services]/
├── family-coordination/        # Family portal services
│   ├── preview-simulation/
│   ├── proposal-management/
│   └── consent-workflow/
├── healthcare-integration/     # HIPAA-compliant services
│   ├── health-record-management/
│   ├── provider-integration/
│   └── emergency-response/
├── memory-management/          # Graphiti integration
│   ├── memory-storage/
│   ├── context-retrieval/
│   └── relationship-tracking/
└── shared/                     # Common utilities
    ├── auth-middleware/
    ├── error-handling/
    └── healthcare-compliance/
```

### Authentication and Authorization

```typescript
// Firebase Auth integration with healthcare permissions
import { auth } from 'firebase-admin';
import { Request, Response, NextFunction } from 'express';

export async function validateFirebaseAuth(
  req: Request
): Promise<{ seniorId: string; familyMemberId?: string; permissions: PermissionLevel }> {
  const authHeader = req.headers.authorization;
  
  if (!authHeader?.startsWith('Bearer ')) {
    throw new Error('Missing or invalid authorization header');
  }
  
  const token = authHeader.substring(7);
  
  try {
    // Verify Firebase JWT token
    const decodedToken = await auth().verifyIdToken(token);
    
    // Look up user permissions in database
    const userPermissions = await getUserPermissions(decodedToken.uid);
    
    return {
      seniorId: userPermissions.seniorId,
      familyMemberId: userPermissions.familyMemberId,
      permissions: userPermissions.permissions
    };
    
  } catch (error) {
    throw new Error('Invalid authentication token');
  }
}
```

# Unified Project Structure

The monorepo structure accommodates both frontend and backend while supporting the balanced multi-cloud approach.

```
maggie-ai-voice-agent/
├── .github/                    # CI/CD workflows
│   └── workflows/
│       ├── ci.yaml
│       └── deploy.yaml
├── apps/                       # Application packages
│   ├── web/                    # Frontend application (Next.js)
│   │   ├── src/
│   │   │   ├── components/     # UI components
│   │   │   ├── pages/          # Next.js pages
│   │   │   ├── hooks/          # Custom React hooks
│   │   │   ├── services/       # API client services
│   │   │   ├── stores/         # Zustand state management
│   │   │   ├── styles/         # Global styles/themes
│   │   │   └── utils/          # Frontend utilities
│   │   ├── public/             # Static assets
│   │   ├── tests/              # Frontend tests
│   │   └── package.json
│   └── cloud-functions/        # Backend application (Google Cloud Functions)
│       ├── src/
│       │   ├── voice-processing/       # Voice interaction handlers
│       │   ├── service-orchestration/  # 12 service area coordinators
│       │   ├── family-coordination/    # Family portal services
│       │   ├── healthcare-integration/ # HIPAA-compliant services
│       │   ├── memory-management/      # Graphiti integration
│       │   └── shared/                 # Common utilities
│       ├── tests/              # Backend tests
│       └── package.json
├── packages/                   # Shared packages
│   ├── shared/                 # Shared types/utilities
│   │   ├── src/
│   │   │   ├── types/          # TypeScript interfaces
│   │   │   ├── constants/      # Shared constants
│   │   │   └── utils/          # Shared utilities
│   │   └── package.json
│   ├── ui/                     # Shared UI components
│   │   ├── src/
│   │   └── package.json
│   ├── voice-provider/         # Voice service abstraction
│   │   ├── src/
│   │   │   ├── elevenlabs/     # ElevenLabs implementation
│   │   │   ├── gemini/         # Google Gemini Live fallback
│   │   │   └── interface.ts    # Provider interface
│   │   └── package.json
│   ├── healthcare-bridge/      # Healthcare API abstraction
│   │   ├── src/
│   │   │   ├── gcp-healthcare/ # Google Cloud Healthcare API
│   │   │   ├── aws-healthlake/ # AWS HealthLake bridge
│   │   │   └── interface.ts    # Healthcare interface
│   │   └── package.json
│   └── config/                 # Shared configuration
│       ├── eslint/
│       ├── typescript/
│       └── jest/
├── infrastructure/             # IaC definitions
│   ├── gcp/                    # Google Cloud resources
│   │   ├── main.tf
│   │   ├── healthcare.tf
│   │   └── functions.tf
│   ├── multi-cloud/            # Cross-cloud bridge resources
│   │   └── aws-healthlake.tf
│   └── shared/
│       └── variables.tf
├── scripts/                    # Build/deploy scripts
├── docs/                       # Documentation
│   ├── prd.md
│   ├── brief.md
│   └── architecture.md
├── .env.example                # Environment template
├── package.json                # Root package.json
├── turbo.json                  # Turborepo configuration
└── README.md
```

# Development Workflow

## Local Development Setup

### Prerequisites
```bash
# Required tools and versions
node --version  # v18+
npm --version   # v9+
docker --version # For local database testing
gcloud --version # Google Cloud CLI
firebase --version # Firebase CLI
```

### Initial Setup
```bash
# Clone and install dependencies
git clone <repository-url>
cd maggie-ai-voice-agent
npm install

# Set up environment variables
cp .env.example .env.local
# Configure API keys and database connections

# Start local development
npm run dev
```

### Development Commands
```bash
# Start all services
npm run dev

# Start frontend only
npm run dev:web

# Start backend functions only
npm run dev:functions

# Run tests
npm run test
npm run test:web
npm run test:functions
npm run test:e2e
```

## Environment Configuration

### Required Environment Variables

```bash
# Frontend (.env.local)
NEXT_PUBLIC_API_BASE_URL=https://api.maggie-ai.com/v1
NEXT_PUBLIC_WS_BASE_URL=wss://api.maggie-ai.com
NEXT_PUBLIC_FIREBASE_CONFIG={"apiKey":"..."}

# Backend (.env)
POSTGRES_CONNECTION_STRING=postgresql://...
NEO4J_URI=neo4j+s://...
NEO4J_USERNAME=neo4j
NEO4J_PASSWORD=...

# Voice Services
ELEVENLABS_API_KEY=...
GOOGLE_GEMINI_API_KEY=...

# Healthcare APIs
GOOGLE_CLOUD_HEALTHCARE_PROJECT_ID=...
AWS_HEALTHLAKE_DATASTORE_ID=...

# Shared
GOOGLE_CLOUD_PROJECT_ID=maggie-ai-voice-agent
FIREBASE_PROJECT_ID=maggie-ai-voice-agent
```

# Deployment Architecture

## Deployment Strategy

**Frontend Deployment:**
- **Platform:** Firebase Hosting
- **Build Command:** `npm run build:web`
- **Output Directory:** `apps/web/out`
- **CDN/Edge:** Firebase CDN with global edge locations

**Backend Deployment:**
- **Platform:** Google Cloud Functions
- **Build Command:** `npm run build:functions`
- **Deployment Method:** Google Cloud Build with automated deployments

## CI/CD Pipeline

```yaml
# .github/workflows/deploy.yaml
name: Deploy to Production

on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: 18
          cache: 'npm'
      
      - run: npm ci
      - run: npm run test
      - run: npm run build
  
  deploy-frontend:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
      
      - run: npm ci
      - run: npm run build:web
      
      - uses: FirebaseExtended/action-hosting-deploy@v0
        with:
          repoToken: '${{ secrets.GITHUB_TOKEN }}'
          firebaseServiceAccount: '${{ secrets.FIREBASE_SERVICE_ACCOUNT }}'
          projectId: maggie-ai-voice-agent
  
  deploy-backend:
    needs: test  
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: google-github-actions/setup-gcloud@v1
        with:
          service_account_key: '${{ secrets.GCP_SA_KEY }}'
          project_id: maggie-ai-voice-agent
      
      - run: npm run build:functions
      - run: npm run deploy:functions
```

## Environments

| Environment | Frontend URL | Backend URL | Purpose |
|-------------|--------------|-------------|---------|
| Development | http://localhost:3000 | http://localhost:8000 | Local development |
| Staging | https://staging.maggie-ai.com | https://staging-api.maggie-ai.com | Pre-production testing |
| Production | https://maggie-ai.com | https://api.maggie-ai.com | Live environment |

# Security and Performance

## Security Requirements

**Frontend Security:**
- CSP Headers: `default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'`
- XSS Prevention: Input sanitization and Content Security Policy enforcement
- Secure Storage: Encrypted localStorage for senior preferences, no sensitive data in client storage

**Backend Security:**
- Input Validation: Joi schema validation for all API endpoints with healthcare data sanitization
- Rate Limiting: 100 requests/minute for voice endpoints, 1000/minute for data endpoints
- CORS Policy: Restricted to verified frontend origins with credentials support

**Authentication Security:**
- Token Storage: Firebase Auth tokens with automatic refresh and secure HTTP-only cookie fallback
- Session Management: Stateless JWT tokens with 24-hour expiration and sliding window renewal
- Password Policy: Firebase Auth handles password requirements with MFA options for family members

## Performance Optimization

**Frontend Performance:**
- Bundle Size Target: <500KB initial bundle with code splitting per service area
- Loading Strategy: Progressive enhancement with voice-first loading priority
- Caching Strategy: Service Worker caching for offline voice interaction support

**Backend Performance:**
- Response Time Target: <3 seconds for voice interactions, <1 second for data operations
- Database Optimization: Read replicas for family portal queries, write optimization for health records
- Caching Strategy: Redis session caching with 1-hour TTL for conversation context

# Testing Strategy

## Testing Pyramid

```
E2E Tests
/        \
Integration Tests  
/            \
Frontend Unit  Backend Unit
```

## Test Organization

### Frontend Tests
```
apps/web/tests/
├── unit/                    # Component and hook tests
│   ├── components/
│   ├── hooks/
│   └── services/
├── integration/             # API integration tests  
│   ├── voice-interaction/
│   └── family-coordination/
└── accessibility/           # WCAG compliance tests
    ├── screen-reader/
    └── keyboard-navigation/
```

### Backend Tests
```
apps/cloud-functions/tests/
├── unit/                    # Function unit tests
│   ├── voice-processing/
│   ├── healthcare-integration/
│   └── family-coordination/
├── integration/             # Database and API tests
│   ├── database/
│   └── external-apis/
└── compliance/              # HIPAA compliance tests
    ├── audit-trails/
    └── data-encryption/
```

### E2E Tests
```
tests/e2e/
├── senior-workflows/        # Senior user journey tests
│   ├── voice-interaction/
│   ├── medication-management/
│   └── emergency-response/
├── family-workflows/        # Family portal tests
│   ├── preview-simulation/
│   └── proposal-workflow/
└── accessibility/           # End-to-end accessibility validation
    ├── voice-only-interaction/
    └── screen-reader-compatibility/
```

# Coding Standards

## Critical Fullstack Rules

- **Type Sharing:** Always define types in `packages/shared` and import from there - never duplicate interface definitions
- **API Calls:** Never make direct HTTP calls - use the service layer (`@maggie/voice-provider`, `@maggie/healthcare-bridge`)  
- **Environment Variables:** Access only through config objects in `packages/config`, never `process.env` directly
- **Error Handling:** All API routes must use the standard error handler from `packages/shared/error-handling`
- **State Updates:** Never mutate state directly - use proper state management patterns (Zustand actions, immutable updates)
- **Healthcare Data:** All health-related data must flow through HIPAA-compliant channels with audit trail logging
- **Voice Interactions:** All voice processing must support both ElevenLabs primary and Gemini Live fallback through abstraction layer

## Naming Conventions

| Element | Frontend | Backend | Example |
|---------|----------|---------|---------|
| Components | PascalCase | - | `SeniorVoiceInterface.tsx` |
| Hooks | camelCase with 'use' | - | `useVoiceInteraction.ts` |
| API Routes | - | kebab-case | `/api/voice-conversation` |
| Database Tables | - | snake_case | `health_records` |
| Cloud Functions | - | kebab-case | `medication-management` |

# Error Handling Strategy

## Unified Error Flow

```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend
    participant B as Backend
    participant D as Database
    participant E as External API

    U->>F: Voice interaction
    F->>B: API request
    B->>D: Database query
    D-->>B: Database error
    B->>B: Log healthcare access error
    B->>B: Generate user-friendly error
    B-->>F: Structured error response
    F->>F: Show senior-appropriate message
    F->>U: "I'm having trouble right now, let me try again"
```

## Error Response Format

```typescript
interface ApiError {
  error: {
    code: string;
    message: string;
    details?: Record<string, any>;
    timestamp: string;
    requestId: string;
  };
}
```

## Frontend Error Handling

```typescript
// Senior-friendly error component
export const SeniorErrorBoundary: React.FC<{ children: React.ReactNode }> = ({ children }) => {
  return (
    <ErrorBoundary
      fallback={<SeniorFriendlyErrorMessage />}
      onError={(error, errorInfo) => {
        // Log error without exposing technical details to senior
        logUserError({
          error: 'Voice interaction failed',
          userFriendlyMessage: "I'm having trouble hearing you right now",
          technicalDetails: error.message
        });
      }}
    >
      {children}
    </ErrorBoundary>
  );
};
```

## Backend Error Handling

```typescript
// Standardized healthcare error handler
export async function handleHealthcareError(
  error: Error, 
  context: { seniorId: string; action: string }
): Promise<ApiErrorResponse> {
  
  // Log for HIPAA compliance
  await auditLogger.logError({
    seniorId: context.seniorId,
    action: context.action,
    error: error.message,
    timestamp: new Date(),
    severity: determineErrorSeverity(error)
  });
  
  // Return senior-appropriate error
  return {
    statusCode: getHttpStatusCode(error),
    error: {
      code: getSeniorFriendlyErrorCode(error),
      message: getSeniorFriendlyMessage(error),
      requestId: generateRequestId(),
      timestamp: new Date().toISOString()
    }
  };
}
```

# Monitoring and Observability

## Monitoring Stack

- **Frontend Monitoring:** Google Analytics 4 with senior privacy settings, Sentry for error tracking
- **Backend Monitoring:** Google Cloud Monitoring with custom healthcare metrics dashboard
- **Error Tracking:** Sentry with HIPAA-compliant error filtering and senior data anonymization
- **Performance Monitoring:** Web Vitals tracking optimized for senior accessibility metrics

## Key Metrics

**Frontend Metrics:**
- Core Web Vitals (LCP, FID, CLS) with senior accessibility thresholds
- Voice interaction success rates and response times
- Accessibility feature usage (large text, high contrast, voice-only mode)
- Family portal engagement and simulation completion rates

**Backend Metrics:**
- Voice processing latency (target: <3 seconds average)
- Healthcare API response times and error rates
- Database query performance for both PostgreSQL and Neo4j
- Emergency response system availability (target: 99.9% uptime)
- HIPAA compliance audit trail completeness

**Senior Experience Metrics:**
- Service Intelligence behavioral adaptation effectiveness
- Medication adherence improvement tracking
- Emergency response system accuracy and response time
- Family coordination satisfaction scores (through senior consent)

---

*This completes the comprehensive Maggie AI Voice Agent Fullstack Architecture Document, providing detailed technical guidance for AI-driven development of the senior-focused voice assistant platform.*
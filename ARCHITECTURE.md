# Multi-Agent Company Matching System Architecture

## Overview

This document outlines the high-level architecture for a multi-agent system designed to match company entries in a database to related company entities using **Microsoft Agent Framework**, **Microsoft Foundry (formerly Azure AI Foundry)**, and a combination of **fuzzy matching** and **generative AI** techniques.

## System Architecture

### Core Components

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        Orchestration Layer                               │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │           Company Matching Orchestrator Agent                     │  │
│  │  (Sequential/Handoff Pattern - Microsoft Agent Framework)         │  │
│  └───────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
        ┌───────────────────────────┼───────────────────────────┐
        │                           │                           │
        ▼                           ▼                           ▼
┌───────────────────┐     ┌───────────────────┐     ┌──────────────────────┐
│  Data Ingestion   │     │  Entity Matching  │     │  Validation &        │
│  Agent            │     │  Agent Group      │     │  Results Agent       │
│                   │     │                   │     │                      │
│ - DB Extraction   │     │  ┌─────────────┐ │     │ - Confidence Scoring │
│ - Normalization   │     │  │ Fuzzy Match │ │     │ - Human Review Queue │
│ - Preprocessing   │     │  │ Agent       │ │     │ - Results Storage    │
│                   │     │  └─────────────┘ │     │                      │
└───────────────────┘     │                   │     └──────────────────────┘
                          │  ┌─────────────┐ │
                          │  │ Semantic    │ │
                          │  │ Match Agent │ │
                          │  │ (Gen AI)    │ │
                          │  └─────────────┘ │
                          │                   │
                          │  ┌─────────────┐ │
                          │  │ Entity      │ │
                          │  │ Resolution  │ │
                          │  │ Agent       │ │
                          │  └─────────────┘ │
                          └───────────────────┘
```

## Agent Specifications

### 1. Orchestrator Agent
**Role:** Coordination and workflow management

**Responsibilities:**
- Receives company matching requests
- Routes data through the agent pipeline (Sequential/Handoff pattern)
- Manages multi-agent coordination
- Handles error recovery and retry logic
- Provides status updates and monitoring

**Framework:** Microsoft Agent Framework (Python)
**Model:** OpenAI gpt-4.1 or gpt-5.1 (Microsoft Foundry deployment)
- **Why this model:** Excellent instruction following, long-context understanding, and reliability for orchestration tasks

**Key Capabilities:**
- Sequential workflow execution
- Agent handoff coordination
- State management across agents
- Error handling and recovery

---

### 2. Data Ingestion Agent
**Role:** Database extraction and preprocessing

**Responsibilities:**
- Query company database for matching candidates
- Extract company metadata (name, address, industry, identifiers)
- Normalize company names (remove noise, standardize formats)
- Clean and structure data for downstream agents
- Handle batch processing

**Framework:** Microsoft Agent Framework (Python)
**Model:** OpenAI gpt-4.1-mini (Microsoft Foundry deployment)
- **Why this model:** Cost-effective for structured data processing with good instruction following

**Key Capabilities:**
- Database connectivity (SQL, NoSQL)
- Text normalization and cleaning
- Batch data processing
- Data validation

**Tools/Plugins:**
- Database connectors (SQL, PostgreSQL, CosmosDB)
- Text preprocessing functions
- MCP (Model Context Protocol) for data access

---

### 3. Entity Matching Agent Group

This is a **concurrent multi-agent group** that runs multiple matching strategies in parallel.

#### 3a. Fuzzy Matching Agent
**Role:** Traditional string similarity matching

**Responsibilities:**
- Calculate fuzzy string similarity scores (Levenshtein, Jaro-Winkler, Token Set Ratio)
- Detect abbreviations and acronyms
- Handle typos and spelling variations
- Generate candidate matches based on similarity thresholds

**Framework:** Microsoft Agent Framework (Python)
**Model:** OpenAI gpt-4.1-mini or Phi-4-mini-instruct (Microsoft Foundry deployment)
- **Why this model:** Efficient for pattern recognition and string comparison tasks

**Algorithms:**
- Levenshtein distance
- Jaro-Winkler similarity
- Token-based matching (Token Sort, Token Set)
- Phonetic matching (Soundex, Metaphone)

**Libraries/Tools:**
- RapidFuzz
- FuzzyWuzzy
- Custom matching functions

#### 3b. Semantic Matching Agent (Generative AI)
**Role:** AI-powered entity understanding and matching

**Responsibilities:**
- Generate semantic embeddings for company entities
- Perform vector similarity search
- Understand business context (industry, location, relationships)
- Identify entities through reasoning (subsidiaries, parent companies, merged entities)
- Handle complex variations (acquisitions, rebrandings, legal name changes)

**Framework:** Microsoft Agent Framework (Python)
**Model:** OpenAI gpt-5.1 or gpt-4.1 (Microsoft Foundry deployment)
- **Why this model:** Superior reasoning capabilities for complex entity resolution, excellent at understanding business relationships and context

**Key Capabilities:**
- Embedding generation (text-embedding-3-large or similar)
- Vector database integration (Azure AI Search, Pinecone)
- Reasoning over business relationships
- Context-aware matching

**Tools/Plugins:**
- Azure AI Search for vector similarity
- OpenAPI plugin for external entity databases (D&B, Companies House)
- Custom embedding functions

#### 3c. Entity Resolution Agent
**Role:** Aggregate and reconcile matching results

**Responsibilities:**
- Combine results from fuzzy and semantic agents
- Apply ensemble scoring algorithms
- Resolve conflicts between matching strategies
- Generate ranked candidate lists
- Apply business rules and constraints

**Framework:** Microsoft Agent Framework (Python)
**Model:** OpenAI gpt-5.1 or Claude Sonnet 4.5 (Microsoft Foundry deployment)
- **Why this model:** Excellent reasoning for complex decision-making and conflict resolution

**Key Capabilities:**
- Multi-strategy aggregation
- Confidence scoring
- Business rule application
- Decision explanation generation

---

### 4. Validation & Results Agent
**Role:** Quality assurance and output management

**Responsibilities:**
- Calculate final confidence scores
- Flag low-confidence matches for human review
- Generate match explanations and justifications
- Store results in database
- Create audit trails
- Queue items for manual validation

**Framework:** Microsoft Agent Framework (Python)
**Model:** OpenAI gpt-4.1 (Microsoft Foundry deployment)
- **Why this model:** Balanced performance for validation and explanation tasks

**Key Capabilities:**
- Confidence threshold management
- Human-in-the-loop integration
- Results persistence
- Audit logging

**Tools/Plugins:**
- Database write operations
- Notification systems
- Reporting functions

---

## Data Flow

### Sequential Processing Pipeline

```
1. Input Request
   ↓
2. Orchestrator Agent receives company matching request
   ↓
3. Data Ingestion Agent
   - Extracts company records from database
   - Normalizes and cleans data
   - Prepares structured payloads
   ↓
4. Entity Matching Agent Group (Concurrent Execution)
   ├─→ Fuzzy Matching Agent
   │   - Calculates string similarity scores
   │   - Generates fuzzy match candidates
   │
   ├─→ Semantic Matching Agent
   │   - Generates embeddings
   │   - Performs vector similarity search
   │   - Applies reasoning for complex matches
   │
   └─→ Results collected by Entity Resolution Agent
       - Aggregates all matching results
       - Resolves conflicts
       - Generates ranked candidate list
   ↓
5. Validation & Results Agent
   - Calculates confidence scores
   - Flags items for human review (< 80% confidence)
   - Stores results
   - Generates audit trail
   ↓
6. Output Response
   - Matched entities with confidence scores
   - Explanations for matches
   - Review queue items
```

---

## Matching Strategies

### 1. Fuzzy Matching Techniques

#### Name-Based Matching
- **Levenshtein Distance:** Character-level edit distance
- **Jaro-Winkler Similarity:** Optimized for short strings (company names)
- **Token Set Ratio:** Handles word order variations
- **Token Sort Ratio:** Handles alphabetical order differences

#### Phonetic Matching
- **Soundex:** Similar-sounding name matching
- **Metaphone:** Advanced phonetic algorithm

#### Abbreviation Handling
- Custom rules for common business abbreviations (Corp, Ltd, Inc, LLC)
- Acronym expansion and matching

**Example:**
```
Input: "ABC Corp"
Candidates:
- "ABC Corporation" → 95% fuzzy match (abbreviation)
- "A.B.C. Corp." → 92% fuzzy match (punctuation variation)
- "American Business Corp" → 45% fuzzy match (different entity)
```

### 2. Generative AI Matching Techniques

#### Semantic Embedding
- Convert company names and metadata to dense vector representations
- Use `text-embedding-3-large` or similar model
- Store embeddings in vector database (Azure AI Search)
- Perform cosine similarity search

#### Context-Aware Reasoning
- Analyze business relationships (parent/subsidiary)
- Understand temporal changes (mergers, acquisitions, rebrandings)
- Cross-reference with external knowledge (industry databases)

**Example:**
```
Input: "Facebook Inc"
Semantic Agent Reasoning:
- "Facebook Inc" was rebranded to "Meta Platforms Inc" in 2021
- Generate match with confidence score
- Provide explanation: "Entity rebranding event"
```

#### Multi-Attribute Matching
- **Name + Address:** Geographic co-location
- **Name + Industry:** Sector-specific matching
- **Name + Tax ID:** Definitive matching
- **Name + Website:** Domain matching

---

## Technology Stack

### Core Framework
- **Microsoft Agent Framework (Python)**
  - Installation: `pip install agent-framework-azure-ai --pre`
  - Multi-agent orchestration patterns
  - Workflow management
  - Plugin ecosystem (MCP, OpenAPI, Functions)

### AI Models (Microsoft Foundry)
- **Primary Reasoning Model:** OpenAI gpt-5.1 or gpt-4.1
- **Efficient Processing:** OpenAI gpt-4.1-mini
- **Embeddings:** text-embedding-3-large
- **Alternative:** Claude Sonnet 4.5 for complex reasoning

### Data Infrastructure
- **Database:** Azure SQL Database / PostgreSQL / CosmosDB
- **Vector Store:** Azure AI Search (for embeddings)
- **Cache:** Redis (for performance optimization)

### Matching Libraries
- **FuzzyWuzzy / RapidFuzz:** String similarity
- **Dedupe:** Probabilistic entity resolution
- **RecordLinkage:** Python library for record linkage

### Supporting Services
- **Azure Functions:** Serverless execution
- **Azure Service Bus:** Message queuing for batch processing
- **Application Insights:** Monitoring and telemetry

---

## Deployment Architecture

### Microsoft Foundry Resources

```
┌─────────────────────────────────────────────────────────────┐
│              Microsoft Foundry Project                      │
│  ┌────────────────────────────────────────────────────┐    │
│  │  Model Deployments                                  │    │
│  │  - gpt-5.1 (Orchestrator, Semantic Matching)       │    │
│  │  - gpt-4.1-mini (Data Ingestion, Fuzzy Matching)   │    │
│  │  - text-embedding-3-large (Embeddings)             │    │
│  └────────────────────────────────────────────────────┘    │
│                                                             │
│  ┌────────────────────────────────────────────────────┐    │
│  │  Azure AI Search                                    │    │
│  │  - Company embeddings index                        │    │
│  │  - Vector similarity search                        │    │
│  └────────────────────────────────────────────────────┘    │
│                                                             │
│  ┌────────────────────────────────────────────────────┐    │
│  │  Evaluation                                         │    │
│  │  - Matching accuracy metrics                       │    │
│  │  - Precision/Recall tracking                       │    │
│  └────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

### Agent Runtime
- **In-Process:** For synchronous, low-latency requests
- **Distributed:** For batch processing and long-running jobs
- **Azure Container Apps:** For scalable agent deployment

---

## Matching Confidence Scoring

### Confidence Calculation Formula

```python
final_confidence = (
    fuzzy_weight * fuzzy_score +
    semantic_weight * semantic_score +
    attribute_weight * attribute_match_score
)

# Default weights
fuzzy_weight = 0.3
semantic_weight = 0.5
attribute_weight = 0.2
```

### Confidence Thresholds
- **High Confidence (>= 90%):** Auto-accept
- **Medium Confidence (70-89%):** Auto-accept with review flag
- **Low Confidence (50-69%):** Human review required
- **No Match (< 50%):** Rejected

---

## Human-in-the-Loop Integration

### Review Queue
- Low-confidence matches queued for manual validation
- Reviewers provided with:
  - Original company record
  - Matched candidate(s)
  - Matching scores breakdown
  - AI explanation for match
  
### Feedback Loop
- Human decisions fed back to improve models
- Fine-tuning datasets created from validated matches
- Continuous improvement of matching accuracy

---

## Scalability & Performance

### Batch Processing
- Process large datasets in batches using Azure Service Bus
- Parallel agent execution for concurrent matching
- Results aggregated asynchronously

### Caching Strategy
- Cache frequently matched entities
- Store embedding vectors for reuse
- Reduce redundant API calls

### Monitoring
- Track matching accuracy (precision, recall, F1)
- Monitor agent performance (latency, throughput)
- Alert on low-confidence spikes
- Application Insights for distributed tracing

---

## Security & Compliance

### Data Protection
- Encrypt company data at rest and in transit
- Role-based access control (RBAC) for agents
- Audit logging for all matching operations

### Privacy
- Anonymization of sensitive company data
- Compliance with GDPR, CCPA regulations
- Data retention policies

### Model Security
- Microsoft Foundry managed endpoints (no data storage)
- Prompt injection protection
- Rate limiting and abuse prevention

---

## Sample Implementation Flow

### Example: Matching "IBM Corporation"

```
1. Input: "IBM Corporation" (from database)

2. Data Ingestion Agent:
   - Extract: Name, Address, Industry, Tax ID
   - Normalize: "ibm corporation" → "IBM Corporation"

3. Fuzzy Matching Agent:
   - Candidate: "International Business Machines Corp"
     - Token Set Ratio: 85%
   - Candidate: "IBM Corp"
     - Jaro-Winkler: 93%

4. Semantic Matching Agent:
   - Generate embedding for "IBM Corporation"
   - Vector search returns: "International Business Machines Corporation"
   - Reasoning: "IBM is abbreviated form of International Business Machines"
   - Semantic Score: 98%

5. Entity Resolution Agent:
   - Aggregate scores:
     - Fuzzy: 93%
     - Semantic: 98%
     - Attributes (Tax ID match): 100%
   - Final Confidence: 96%

6. Validation Agent:
   - Confidence: 96% (High)
   - Decision: Auto-accept
   - Explanation: "Strong match based on semantic understanding and exact Tax ID"
   - Store result in database

7. Output:
   {
     "match_id": "match_12345",
     "source_company": "IBM Corporation",
     "matched_entity": "International Business Machines Corporation",
     "confidence": 0.96,
     "explanation": "Strong semantic match with exact Tax ID verification",
     "status": "accepted"
   }
```

---

## Next Steps

### Phase 1: Foundation (Weeks 1-2)
- Set up Microsoft Foundry project
- Deploy AI models (gpt-5.1, gpt-4.1-mini)
- Create database schema for companies and matches
- Implement Data Ingestion Agent

### Phase 2: Matching Agents (Weeks 3-4)
- Implement Fuzzy Matching Agent
- Implement Semantic Matching Agent
- Set up Azure AI Search for vector storage
- Implement Entity Resolution Agent

### Phase 3: Orchestration (Week 5)
- Implement Orchestrator Agent
- Configure multi-agent workflows
- Set up sequential and concurrent patterns
- Implement error handling

### Phase 4: Validation & Testing (Weeks 6-7)
- Implement Validation & Results Agent
- Build human review interface
- Create evaluation dataset
- Conduct accuracy testing (precision, recall)

### Phase 5: Production (Week 8+)
- Deploy to Azure Container Apps
- Set up monitoring and alerts
- Implement batch processing
- User acceptance testing

---

## References

### Documentation
- [Microsoft Agent Framework](https://github.com/microsoft/agent-framework)
- [Microsoft Foundry Documentation](https://learn.microsoft.com/azure/ai-studio/)
- [Azure AI Search](https://learn.microsoft.com/azure/search/)

### Best Practices
- Entity resolution techniques
- Multi-agent orchestration patterns
- Fuzzy string matching algorithms
- Semantic similarity measurement

---

## Appendix: Agent Configuration Examples

### Orchestrator Agent Configuration
```python
from agent_framework import Agent, SequentialPattern

orchestrator = Agent(
    name="CompanyMatchOrchestrator",
    model="gpt-5.1",  # Microsoft Foundry deployment
    description="Coordinates multi-agent company matching workflow",
    instructions="""
    You are the orchestrator for a company matching system.
    Coordinate the workflow between data ingestion, matching, and validation agents.
    Ensure proper handoff and error handling.
    """
)

workflow = SequentialPattern(
    agents=[
        data_ingestion_agent,
        matching_agent_group,
        validation_agent
    ]
)
```

### Semantic Matching Agent Configuration
```python
from agent_framework import Agent

semantic_agent = Agent(
    name="SemanticMatchingAgent",
    model="gpt-5.1",  # Microsoft Foundry deployment
    description="AI-powered semantic company matching",
    instructions="""
    You are an expert at matching company entities using semantic understanding.
    Analyze company names, understand business relationships, and identify matches.
    Consider:
    - Abbreviations and full names
    - Parent/subsidiary relationships
    - Mergers and acquisitions
    - Rebrandings and name changes
    - Industry context
    
    Provide confidence scores and explanations for your matches.
    """,
    tools=[
        embedding_tool,
        vector_search_tool,
        external_company_db_tool
    ]
)
```

---

**Document Version:** 1.0  
**Last Updated:** January 12, 2026  
**Contact:** Architecture Team

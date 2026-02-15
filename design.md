# Design Document: VidyaCode AI

## Overview

VidyaCode AI is a full-stack web application that provides AI-powered code explanations and interactive codebase chat functionality. The system uses a React frontend for user interaction, a Node.js backend for business logic and API orchestration, PostgreSQL for data persistence, and Google's Gemini API for AI-powered code analysis.

The architecture follows a three-tier pattern with clear separation between presentation (React), application logic (Node.js), and data storage (PostgreSQL). The system is designed to be scalable, maintainable, and extensible.

## Architecture

### System Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        UI[React Frontend]
        CodeEditor[Code Editor Component]
        ChatUI[Chat Interface Component]
        LangSelector[Language Selector]
    end
    
    subgraph "Application Layer"
        API[Node.js Express API]
        AuthService[Authentication Service]
        ExplainerService[Code Explainer Service]
        ChatService[Chat Service]
        DSAService[DSA Analyzer Service]
        CacheLayer[Redis Cache]
    end
    
    subgraph "External Services"
        Gemini[Gemini API]
    end
    
    subgraph "Data Layer"
        DB[(PostgreSQL Database)]
    end
    
    UI --> API
    CodeEditor --> API
    ChatUI --> API
    LangSelector --> API
    
    API --> AuthService
    API --> ExplainerService
    API --> ChatService
    API --> DSAService
    
    ExplainerService --> CacheLayer
    ChatService --> CacheLayer
    DSAService --> CacheLayer
    
    ExplainerService --> Gemini
    ChatService --> Gemini
    DSAService --> Gemini
    
    AuthService --> DB
    ChatService --> DB
    ExplainerService --> DB
```

### Technology Stack

- **Frontend**: React 18+ with TypeScript, React Router for navigation, Axios for HTTP requests
- **Backend**: Node.js with Express.js framework, TypeScript for type safety
- **Database**: PostgreSQL 14+ for relational data storage
- **Caching**: Redis for response caching and session management
- **AI Service**: Google Gemini API for code analysis and explanations
- **Authentication**: JWT (JSON Web Tokens) for stateless authentication

## Components and Interfaces

### Frontend Components

#### 1. Code Editor Component
```typescript
interface CodeEditorProps {
  language: 'cpp' | 'react';
  onSubmit: (code: string) => Promise<void>;
  initialCode?: string;
}

interface CodeEditorState {
  code: string;
  isSubmitting: boolean;
  error: string | null;
}
```

#### 2. Chat Interface Component
```typescript
interface ChatInterfaceProps {
  codebaseId: string;
  language: 'en' | 'hi' | 'od';
}

interface Message {
  id: string;
  role: 'user' | 'assistant';
  content: string;
  timestamp: Date;
  references?: CodeReference[];
}

interface CodeReference {
  file: string;
  lineStart: number;
  lineEnd: number;
}
```

#### 3. Language Selector Component
```typescript
interface LanguageSelectorProps {
  currentLanguage: 'en' | 'hi' | 'od';
  onLanguageChange: (lang: 'en' | 'hi' | 'od') => void;
}
```

### Backend Services

#### 1. Authentication Service
```typescript
interface AuthService {
  register(email: string, password: string): Promise<User>;
  login(email: string, password: string): Promise<AuthToken>;
  validateToken(token: string): Promise<User>;
  logout(token: string): Promise<void>;
}

interface User {
  id: string;
  email: string;
  createdAt: Date;
  lastLogin: Date;
}

interface AuthToken {
  token: string;
  expiresAt: Date;
  userId: string;
}
```

#### 2. Code Explainer Service
```typescript
interface CodeExplainerService {
  explainCode(
    code: string,
    language: 'cpp' | 'react',
    targetLanguage: 'en' | 'hi' | 'od',
    userId: string
  ): Promise<Explanation>;
}

interface Explanation {
  id: string;
  code: string;
  explanation: string;
  language: 'en' | 'hi' | 'od';
  timestamp: Date;
  cached: boolean;
}
```

#### 3. Chat Service
```typescript
interface ChatService {
  indexCodebase(files: CodeFile[], userId: string): Promise<Codebase>;
  sendMessage(
    codebaseId: string,
    message: string,
    conversationId: string,
    language: 'en' | 'hi' | 'od'
  ): Promise<ChatResponse>;
  getConversationHistory(conversationId: string): Promise<Message[]>;
}

interface CodeFile {
  path: string;
  content: string;
  language: string;
}

interface Codebase {
  id: string;
  userId: string;
  files: CodeFile[];
  indexed: boolean;
  createdAt: Date;
}

interface ChatResponse {
  message: string;
  references: CodeReference[];
  conversationId: string;
}
```

#### 4. DSA Analyzer Service
```typescript
interface DSAAnalyzerService {
  analyzeAlgorithm(
    code: string,
    language: 'cpp' | 'react',
    targetLanguage: 'en' | 'hi' | 'od'
  ): Promise<DSAAnalysis>;
}

interface DSAAnalysis {
  dataStructures: string[];
  timeComplexity: ComplexityAnalysis;
  spaceComplexity: ComplexityAnalysis;
  explanation: string;
  optimizations: string[];
}

interface ComplexityAnalysis {
  bestCase: string;
  averageCase: string;
  worstCase: string;
  reasoning: string;
}
```

## Data Models

### PostgreSQL Database Schema

```mermaid
erDiagram
    users ||--o{ conversations : has
    users ||--o{ codebases : owns
    users ||--o{ explanations : requests
    conversations ||--o{ messages : contains
    codebases ||--o{ code_files : contains
    
    users {
        uuid id PK
        string email UK
        string password_hash
        timestamp created_at
        timestamp last_login
    }
    
    conversations {
        uuid id PK
        uuid user_id FK
        uuid codebase_id FK
        timestamp created_at
        timestamp updated_at
    }
    
    messages {
        uuid id PK
        uuid conversation_id FK
        string role
        text content
        jsonb references
        timestamp created_at
    }
    
    codebases {
        uuid id PK
        uuid user_id FK
        string name
        boolean indexed
        timestamp created_at
    }
    
    code_files {
        uuid id PK
        uuid codebase_id FK
        string file_path
        text content
        string language
        timestamp created_at
    }
    
    explanations {
        uuid id PK
        uuid user_id FK
        text code
        text explanation
        string code_language
        string explanation_language
        timestamp created_at
    }
```

### Database Schema SQL

```sql
-- Users table
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_login TIMESTAMP
);

CREATE INDEX idx_users_email ON users(email);

-- Conversations table
CREATE TABLE conversations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    codebase_id UUID REFERENCES codebases(id) ON DELETE SET NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_conversations_user_id ON conversations(user_id);
CREATE INDEX idx_conversations_codebase_id ON conversations(codebase_id);

-- Messages table
CREATE TABLE messages (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    conversation_id UUID NOT NULL REFERENCES conversations(id) ON DELETE CASCADE,
    role VARCHAR(20) NOT NULL CHECK (role IN ('user', 'assistant')),
    content TEXT NOT NULL,
    references JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_messages_conversation_id ON messages(conversation_id);
CREATE INDEX idx_messages_created_at ON messages(created_at);

-- Codebases table
CREATE TABLE codebases (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    name VARCHAR(255) NOT NULL,
    indexed BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_codebases_user_id ON codebases(user_id);

-- Code files table
CREATE TABLE code_files (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    codebase_id UUID NOT NULL REFERENCES codebases(id) ON DELETE CASCADE,
    file_path VARCHAR(500) NOT NULL,
    content TEXT NOT NULL,
    language VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_code_files_codebase_id ON code_files(codebase_id);

-- Explanations table
CREATE TABLE explanations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    code TEXT NOT NULL,
    explanation TEXT NOT NULL,
    code_language VARCHAR(20) NOT NULL CHECK (code_language IN ('cpp', 'react')),
    explanation_language VARCHAR(5) NOT NULL CHECK (explanation_language IN ('en', 'hi', 'od')),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_explanations_user_id ON explanations(user_id);
CREATE INDEX idx_explanations_created_at ON explanations(created_at);
```

## API Flow

### Authentication Flow

```mermaid
sequenceDiagram
    participant User
    participant React
    participant API
    participant AuthService
    participant DB
    
    User->>React: Enter credentials
    React->>API: POST /api/auth/login
    API->>AuthService: login(email, password)
    AuthService->>DB: SELECT user WHERE email
    DB-->>AuthService: User record
    AuthService->>AuthService: Verify password hash
    AuthService->>AuthService: Generate JWT token
    AuthService-->>API: AuthToken
    API-->>React: {token, expiresAt}
    React->>React: Store token in localStorage
    React-->>User: Redirect to dashboard
```

### Code Explanation Flow

```mermaid
sequenceDiagram
    participant User
    participant React
    participant API
    participant ExplainerService
    participant Cache
    participant Gemini
    participant DB
    
    User->>React: Submit code
    React->>API: POST /api/explain
    API->>ExplainerService: explainCode(code, lang, targetLang)
    ExplainerService->>Cache: Check cache
    
    alt Cache hit
        Cache-->>ExplainerService: Cached explanation
    else Cache miss
        ExplainerService->>Gemini: Generate explanation
        Gemini-->>ExplainerService: AI-generated explanation
        ExplainerService->>Cache: Store in cache
    end
    
    ExplainerService->>DB: Save explanation
    ExplainerService-->>API: Explanation
    API-->>React: {explanation, references}
    React-->>User: Display explanation
```

### Chat with Codebase Flow

```mermaid
sequenceDiagram
    participant User
    participant React
    participant API
    participant ChatService
    participant Gemini
    participant DB
    
    User->>React: Upload codebase
    React->>API: POST /api/codebase/upload
    API->>ChatService: indexCodebase(files)
    ChatService->>DB: Store codebase and files
    ChatService-->>API: {codebaseId}
    API-->>React: Codebase indexed
    
    User->>React: Ask question
    React->>API: POST /api/chat/message
    API->>ChatService: sendMessage(codebaseId, message)
    ChatService->>DB: Get codebase context
    ChatService->>Gemini: Query with context
    Gemini-->>ChatService: AI response
    ChatService->>DB: Save message
    ChatService-->>API: ChatResponse
    API-->>React: {message, references}
    React-->>User: Display response
```

### DSA Analysis Flow

```mermaid
sequenceDiagram
    participant User
    participant React
    participant API
    participant DSAService
    participant Cache
    participant Gemini
    
    User->>React: Submit algorithm code
    React->>API: POST /api/dsa/analyze
    API->>DSAService: analyzeAlgorithm(code, lang)
    DSAService->>Cache: Check cache
    
    alt Cache hit
        Cache-->>DSAService: Cached analysis
    else Cache miss
        DSAService->>Gemini: Analyze complexity
        Gemini-->>DSAService: Complexity analysis
        DSAService->>Cache: Store in cache
    end
    
    DSAService-->>API: DSAAnalysis
    API-->>React: {complexity, explanation}
    React-->>User: Display analysis
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*


### Property 1: Code Explanation Generation
*For any* valid code snippet in a supported language (C++ or React), when submitted to the Code Explainer, the system should return a non-empty explanation.
**Validates: Requirements 1.1, 1.2**

### Property 2: Syntax Error Detection
*For any* code snippet containing syntax errors, the Code Explainer should generate an explanation that identifies and describes the error.
**Validates: Requirements 1.5**

### Property 3: Language Persistence
*For any* language selection and subsequent code submissions, all explanations should be generated in the selected language until a different language is chosen.
**Validates: Requirements 2.4**

### Property 4: Code Context Preservation
*For any* code snippet and language switch operation, the code content should remain unchanged after the language switch.
**Validates: Requirements 2.5**

### Property 5: Codebase Indexing
*For any* uploaded codebase, after the indexing operation completes, the codebase should be marked as indexed in the database and all files should be stored.
**Validates: Requirements 3.1**

### Property 6: Conversation History Persistence
*For any* sequence of chat messages in a conversation, all messages should be retrievable in the correct chronological order.
**Validates: Requirements 3.3**

### Property 7: Code Reference Inclusion
*For any* question about specific code in a codebase, the response should include references to relevant files and line numbers.
**Validates: Requirements 3.4**

### Property 8: Data Structure Identification
*For any* algorithm code submission, the DSA Analyzer should identify and return at least one data structure used in the algorithm.
**Validates: Requirements 4.1**

### Property 9: Complexity Calculation
*For any* algorithm code submission, the DSA Analyzer should return both time complexity and space complexity values in Big-O notation.
**Validates: Requirements 4.2, 4.3**

### Property 10: Complexity Explanation
*For any* algorithm analysis, the response should include an explanation of why the calculated complexity values were determined.
**Validates: Requirements 4.4**

### Property 11: Optimization Suggestions
*For any* algorithm code submission, the DSA Analyzer should provide at least one optimization suggestion or indicate that the algorithm is already optimal.
**Validates: Requirements 4.6**

### Property 12: Multiple Complexity Cases
*For any* algorithm with multiple complexity scenarios, the analysis should include best-case, average-case, and worst-case complexity values.
**Validates: Requirements 4.7**

### Property 13: API Response Time
*For any* code snippet under 500 lines, the system should generate and return an explanation within 5 seconds.
**Validates: Requirements 5.4**

### Property 14: Processing Feedback
*For any* code submission, while processing is in progress, the UI should display a loading indicator or progress feedback.
**Validates: Requirements 6.3**

### Property 15: Complexity Notation Display
*For any* complexity analysis display, the output should include Big-O notation (e.g., O(n), O(log n), O(n²)).
**Validates: Requirements 6.6**

### Property 16: Secure Password Storage
*For any* user registration, the password should be hashed before storage, and the plain-text password should never be stored in the database.
**Validates: Requirements 7.1, 8.3**

### Property 17: Conversation Persistence
*For any* chat conversation, all messages should be persisted to the database and retrievable after the session ends.
**Validates: Requirements 7.2**

### Property 18: Explanation Persistence
*For any* code explanation generated, the code and explanation should be persisted to the database and retrievable by the user.
**Validates: Requirements 7.3**

### Property 19: History Retrieval Round-Trip
*For any* user with conversation history, logging out and logging back in should restore access to all previous conversations.
**Validates: Requirements 7.4**

### Property 20: History Deletion
*For any* conversation history deletion request, after deletion completes, the deleted conversations should not be retrievable.
**Validates: Requirements 7.5**

### Property 21: Authentication Required
*For any* request to a personalized feature endpoint without a valid authentication token, the system should reject the request with an authentication error.
**Validates: Requirements 8.1**

### Property 22: Input Validation
*For any* registration attempt with an invalid email format or weak password, the system should reject the registration and return a validation error.
**Validates: Requirements 8.2**

### Property 23: Brute Force Protection
*For any* sequence of failed login attempts exceeding the threshold, subsequent login attempts should be rate-limited or temporarily blocked.
**Validates: Requirements 8.4**

### Property 24: Session Token Management
*For any* successful authentication, the system should generate a valid JWT token that can be used to authenticate subsequent requests.
**Validates: Requirements 8.5**

### Property 25: Response Time Performance
*For any* code snippet under 500 lines, the explanation generation should complete within 5 seconds under normal load conditions.
**Validates: Requirements 9.2**

### Property 26: Cache Effectiveness
*For any* identical code explanation request made twice, the second request should return results faster than the first due to caching.
**Validates: Requirements 9.3**

### Property 27: Comprehensive Error Logging
*For any* error that occurs in the system, a log entry should be created containing timestamp, error severity, user context, and error details.
**Validates: Requirements 10.1, 10.2**

### Property 28: Error Message Safety
*For any* error displayed to users, the error message should not contain stack traces, database queries, or other system internals.
**Validates: Requirements 10.4**

## Error Handling

### Error Categories

The system implements a comprehensive error handling strategy with the following categories:

1. **Validation Errors (400)**: Invalid input from users
   - Invalid email format
   - Weak passwords
   - Malformed code syntax
   - Missing required fields

2. **Authentication Errors (401)**: Authentication failures
   - Invalid credentials
   - Expired tokens
   - Missing authentication tokens

3. **Authorization Errors (403)**: Permission denied
   - Accessing other users' data
   - Insufficient permissions

4. **Not Found Errors (404)**: Resource not found
   - Non-existent codebase
   - Deleted conversation
   - Invalid user ID

5. **Rate Limit Errors (429)**: Too many requests
   - Gemini API rate limits
   - Login attempt limits
   - Request throttling

6. **Server Errors (500)**: Internal system errors
   - Database connection failures
   - Gemini API failures
   - Unexpected exceptions

### Error Handling Strategy

```typescript
interface ErrorResponse {
  error: {
    code: string;
    message: string;
    details?: any;
    timestamp: Date;
  };
}

class AppError extends Error {
  constructor(
    public statusCode: number,
    public code: string,
    message: string,
    public details?: any
  ) {
    super(message);
  }
}
```

### Error Handling Flow

```mermaid
flowchart TD
    A[Error Occurs] --> B{Error Type?}
    B -->|Validation| C[Return 400 with details]
    B -->|Authentication| D[Return 401]
    B -->|Authorization| E[Return 403]
    B -->|Not Found| F[Return 404]
    B -->|Rate Limit| G[Return 429 with retry-after]
    B -->|Server Error| H[Log error details]
    
    H --> I{Critical?}
    I -->|Yes| J[Notify administrators]
    I -->|No| K[Log only]
    
    J --> L[Return 500 with safe message]
    K --> L
    
    C --> M[Send to client]
    D --> M
    E --> M
    F --> M
    G --> M
    L --> M
```

### Gemini API Error Handling

The system implements specific handling for Gemini API errors:

1. **Timeout Errors**: Retry up to 3 times with exponential backoff
2. **Rate Limit Errors**: Queue requests and inform users of delay
3. **Invalid Request Errors**: Return validation error to user
4. **Service Unavailable**: Return friendly error message and log incident

```typescript
async function callGeminiWithRetry(
  prompt: string,
  maxRetries: number = 3
): Promise<string> {
  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      return await geminiAPI.generate(prompt);
    } catch (error) {
      if (attempt === maxRetries) throw error;
      if (error.code === 'RATE_LIMIT') {
        await sleep(Math.pow(2, attempt) * 1000);
      } else if (error.code === 'TIMEOUT') {
        await sleep(1000 * attempt);
      } else {
        throw error;
      }
    }
  }
}
```

## Testing Strategy

### Dual Testing Approach

The VidyaCode AI system requires both unit testing and property-based testing for comprehensive coverage:

- **Unit Tests**: Verify specific examples, edge cases, error conditions, and integration points
- **Property Tests**: Verify universal properties across all inputs through randomization

### Property-Based Testing

**Library Selection**: We will use **fast-check** for JavaScript/TypeScript property-based testing.

**Configuration**:
- Minimum 100 iterations per property test
- Each test must reference its design document property
- Tag format: `// Feature: vidyacode-ai, Property {number}: {property_text}`

**Example Property Test**:
```typescript
import fc from 'fast-check';

// Feature: vidyacode-ai, Property 1: Code Explanation Generation
describe('Code Explanation Generation', () => {
  it('should generate non-empty explanations for any valid code', async () => {
    await fc.assert(
      fc.asyncProperty(
        fc.oneof(
          generateValidCppCode(),
          generateValidReactCode()
        ),
        async (code) => {
          const explanation = await explainCode(code, 'en');
          expect(explanation).toBeTruthy();
          expect(explanation.length).toBeGreaterThan(0);
        }
      ),
      { numRuns: 100 }
    );
  });
});
```

### Unit Testing Strategy

**Focus Areas**:
1. **API Endpoints**: Test request/response handling for each endpoint
2. **Authentication**: Test login, registration, token validation
3. **Database Operations**: Test CRUD operations for all models
4. **Error Handling**: Test specific error scenarios
5. **Integration Points**: Test Gemini API integration with mocked responses

**Example Unit Test**:
```typescript
describe('Authentication Service', () => {
  it('should reject registration with invalid email', async () => {
    const result = await authService.register('invalid-email', 'Password123!');
    expect(result.success).toBe(false);
    expect(result.error.code).toBe('INVALID_EMAIL');
  });
  
  it('should hash passwords before storage', async () => {
    const user = await authService.register('test@example.com', 'Password123!');
    const storedUser = await db.users.findById(user.id);
    expect(storedUser.password_hash).not.toBe('Password123!');
    expect(storedUser.password_hash).toMatch(/^\$2[aby]\$/); // bcrypt format
  });
});
```

### Test Coverage Goals

- **Unit Test Coverage**: Minimum 80% code coverage
- **Property Test Coverage**: All 28 correctness properties must have corresponding tests
- **Integration Test Coverage**: All API endpoints must have integration tests
- **E2E Test Coverage**: Critical user flows (registration, code explanation, chat)

### Testing Tools

- **Unit Testing**: Jest with TypeScript support
- **Property Testing**: fast-check
- **API Testing**: Supertest for HTTP endpoint testing
- **Database Testing**: In-memory PostgreSQL or test database
- **Mocking**: Jest mocks for Gemini API calls

### Continuous Integration

All tests should run on every commit:
1. Lint and type checking
2. Unit tests with coverage report
3. Property tests (100 iterations minimum)
4. Integration tests
5. Build verification

## Implementation Notes

### Gemini API Integration

The system uses Google's Gemini API for AI-powered code analysis. Key considerations:

1. **API Key Management**: Store API keys in environment variables, never in code
2. **Rate Limiting**: Implement request queuing to handle API rate limits
3. **Cost Management**: Cache responses to minimize API calls
4. **Prompt Engineering**: Design prompts to generate consistent, high-quality explanations

### Bilingual Support Implementation

For Hindi and Odia support:

1. **Prompt Design**: Include target language in prompts to Gemini API
2. **Technical Terms**: Instruct API to keep technical terms in English
3. **UI Localization**: Use i18n library for UI text translation
4. **Font Support**: Ensure proper font rendering for Devanagari and Odia scripts

### Caching Strategy

Implement multi-level caching:

1. **Redis Cache**: Cache Gemini API responses (TTL: 24 hours)
2. **Database Cache**: Store all explanations for long-term retrieval
3. **Cache Key**: Hash of (code + language + explanation_language)

### Security Considerations

1. **Password Hashing**: Use bcrypt with salt rounds = 10
2. **JWT Tokens**: Use RS256 algorithm, 24-hour expiration
3. **SQL Injection**: Use parameterized queries exclusively
4. **XSS Prevention**: Sanitize all user input before display
5. **CORS**: Configure CORS to allow only trusted origins
6. **Rate Limiting**: Implement rate limiting on all public endpoints

### Scalability Considerations

1. **Database Connection Pooling**: Max 20 connections per instance
2. **Horizontal Scaling**: Stateless API design allows multiple instances
3. **Load Balancing**: Use nginx or cloud load balancer
4. **Caching**: Redis cluster for distributed caching
5. **Database Optimization**: Index frequently queried columns

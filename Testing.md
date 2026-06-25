# Testing

This guide covers testing strategies, tools, and practices for TMI development including unit tests, integration tests, API tests, and end-to-end tests.

## Table of Contents

- [Testing Philosophy](#testing-philosophy)
- [Unit Testing](#unit-testing)
- [Integration Testing](#integration-testing)
- [API Testing](#api-testing)
- [End-to-End Testing](#end-to-end-testing)
- [WebSocket Testing](#websocket-testing)
- [CATS Security Fuzzing](#cats-security-fuzzing)
- [Coverage Reporting](#coverage-reporting)
- [TMI-UX Testing Utilities](#tmi-ux-testing-utilities)

## Testing Philosophy

TMI follows a comprehensive testing approach:

1. **Unit Tests** - Fast tests with no external dependencies
2. **Integration Tests** - Tests with real database and services
3. **API Tests** - Complete API workflow testing with Postman/Newman
4. **E2E Tests** - Full user journey testing with Playwright

### Test Pyramid

```
        /\
       /E2E\          Few, slow, expensive
      /------\
     /  API  \        Some, medium speed
    /----------\
   /Integration\     More, medium speed
  /--------------\
 /   Unit Tests  \   Many, fast, cheap
/------------------\
```

### Testing Principles

- **Test business logic thoroughly** - Unit test all business rules
- **Test integration points** - Verify components work together
- **Test user workflows** - Ensure complete features work end-to-end
- **Automate everything** - All tests should be automated
- **Fast feedback** - Unit tests run in seconds
- **Realistic testing** - Integration tests use real databases

## Unit Testing

### Server Unit Tests (Go)

TMI server uses Go's built-in testing framework.

#### Running Unit Tests

```bash
# Run all unit tests
make test-unit

# Run specific test
go test -v ./api -run TestCreateThreatModel

# Run with coverage
make test-coverage-unit
```

#### Writing Unit Tests

**Test File Naming**: `*_test.go`

**Example Test**:
```go
// api/threat_model_test.go
package api

import (
    "testing"
    "github.com/stretchr/testify/assert"
)

func TestCreateThreatModel(t *testing.T) {
    // Arrange
    tm := ThreatModel{
        Name:        "Test Threat Model",
        Description: stringPtr("Test description"),
    }

    // Act
    result, err := createThreatModelLogic(tm)

    // Assert
    assert.NoError(t, err)
    assert.NotEmpty(t, result.ID)
    assert.Equal(t, tm.Name, result.Name)
}
```

#### Test Patterns

**Table-Driven Tests**:
```go
func TestAuthorizationRoles(t *testing.T) {
    tests := []struct {
        name     string
        role     string
        canRead  bool
        canWrite bool
        canDelete bool
    }{
        {"owner", "owner", true, true, true},
        {"writer", "writer", true, true, false},
        {"reader", "reader", true, false, false},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            assert.Equal(t, tt.canRead, canRead(tt.role))
            assert.Equal(t, tt.canWrite, canWrite(tt.role))
            assert.Equal(t, tt.canDelete, canDelete(tt.role))
        })
    }
}
```

**Mocking External Dependencies**:
```go
type MockDatabase struct {
    mock.Mock
}

func (m *MockDatabase) GetThreatModel(id string) (*ThreatModel, error) {
    args := m.Called(id)
    return args.Get(0).(*ThreatModel), args.Error(1)
}

func TestWithMock(t *testing.T) {
    // Create mock
    mockDB := new(MockDatabase)
    mockDB.On("GetThreatModel", "123").Return(&ThreatModel{
        ID: "123",
        Name: "Test",
    }, nil)

    // Use mock in test
    tm, err := mockDB.GetThreatModel("123")

    assert.NoError(t, err)
    assert.Equal(t, "123", tm.ID)
    mockDB.AssertExpectations(t)
}
```

### Web App Unit Tests (Angular/TypeScript)

TMI-UX uses Vitest for unit testing.

#### Running Unit Tests

```bash
# Run all tests
pnpm run test

# Run in watch mode
pnpm run test:watch

# Run with UI
pnpm run test:ui

# Run specific test
pnpm run test -- src/app/pages/tm/tm.component.spec.ts

# Coverage report
pnpm run test:coverage
```

#### Writing Unit Tests

**Test File Naming**: `*.spec.ts`

**Example Component Test** (using Vitest):
```typescript
// src/app/pages/tm/tm.component.spec.ts
import '@angular/compiler';
import { vi, expect, beforeEach, describe, it } from 'vitest';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { TmComponent } from './tm.component';
import { ApiService } from '../../core/services/api.service';
import { of } from 'rxjs';

describe('TmComponent', () => {
  let component: TmComponent;
  let fixture: ComponentFixture<TmComponent>;
  let mockApiService: {
    getThreatModels: ReturnType<typeof vi.fn>;
  };

  beforeEach(async () => {
    vi.clearAllMocks();

    // Create mock using Vitest
    mockApiService = {
      getThreatModels: vi.fn()
    };

    await TestBed.configureTestingModule({
      imports: [TmComponent],
      providers: [
        { provide: ApiService, useValue: mockApiService }
      ]
    }).compileComponents();

    fixture = TestBed.createComponent(TmComponent);
    component = fixture.componentInstance;
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('should load threat models on init', () => {
    // Arrange
    const mockThreatModels = [
      { id: '1', name: 'TM 1' },
      { id: '2', name: 'TM 2' }
    ];
    mockApiService.getThreatModels.mockReturnValue(of(mockThreatModels));

    // Act
    component.ngOnInit();

    // Assert
    expect(mockApiService.getThreatModels).toHaveBeenCalled();
    expect(component.threatModels).toEqual(mockThreatModels);
  });
});
```

**Service Test**:
```typescript
// src/app/core/services/api.service.spec.ts
import { TestBed } from '@angular/core/testing';
import { HttpClientTestingModule, HttpTestingController } from '@angular/common/http/testing';
import { ApiService } from './api.service';

describe('ApiService', () => {
  let service: ApiService;
  let httpMock: HttpTestingController;

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [HttpClientTestingModule],
      providers: [ApiService]
    });

    service = TestBed.inject(ApiService);
    httpMock = TestBed.inject(HttpTestingController);
  });

  afterEach(() => {
    httpMock.verify();
  });

  it('should fetch threat models', () => {
    const mockThreatModels = [{ id: '1', name: 'TM 1' }];

    service.getThreatModels().subscribe(tms => {
      expect(tms).toEqual(mockThreatModels);
    });

    const req = httpMock.expectOne('/api/threat_models');
    expect(req.request.method).toBe('GET');
    req.flush(mockThreatModels);
  });
});
```

#### DFD Service Integration Testing (Vitest)

<!-- Migrated from: docs/agent/dfd-integration-testing-approach.md on 2026-01-25 -->

For DFD services with complex interdependent behavior, TMI-UX uses an **integration testing approach** with Vitest instead of mocks that would require duplicating business logic.

**Key Principles:**

1. **Use Real Service Instances**: Replace mocks with actual service instances for business logic services
2. **Mock Cross-Cutting Concerns**: Keep `LoggerService` mocked since it's a cross-cutting concern
3. **Test Real Integration**: Verify actual service integration and behavior
4. **Eliminate Logic Duplication**: No need to replicate service logic in mocks

**Example - Testing DFD Edge Service:**

\`\`\`typescript
// src/app/pages/dfd/infrastructure/services/infra-edge.service.spec.ts
import { Graph } from '@antv/x6';
import { InfraEdgeService } from './infra-edge.service';
import { InfraEdgeQueryService } from './infra-edge-query.service';
import { InfraPortStateService } from './infra-port-state.service';
import { InfraX6CoreOperationsService } from './infra-x6-core-operations.service';
import { createTypedMockLoggerService, type MockLoggerService } from '../../../../../testing/mocks';

describe('InfraEdgeService - X6 Integration Tests', () => {
  let service: InfraEdgeService;
  let queryService: InfraEdgeQueryService;
  let portStateManager: InfraPortStateService;
  let x6CoreOps: InfraX6CoreOperationsService;
  let mockLogger: MockLoggerService;

  beforeEach(() => {
    // Create mock for LoggerService only (cross-cutting concern)
    mockLogger = createTypedMockLoggerService();

    // Create REAL service instances for integration testing
    queryService = new InfraEdgeQueryService(mockLogger as unknown as LoggerService);
    portStateManager = new InfraPortStateService(
      queryService,
      mockLogger as unknown as LoggerService,
    );
    x6CoreOps = new InfraX6CoreOperationsService(mockLogger as unknown as LoggerService);

    // Create service under test with real dependencies
    service = new InfraEdgeService(
      mockLogger as unknown as LoggerService,
      portStateManager,
      x6CoreOps,
    );
  });
});
\`\`\`

**Service Dependency Chain:**

\`\`\`
InfraEdgeService
+-- InfraPortStateService (REAL)
|   +-- InfraEdgeQueryService (REAL)
|   +-- LoggerService (MOCK)
+-- InfraX6CoreOperationsService (REAL)
|   +-- LoggerService (MOCK)
+-- LoggerService (MOCK)
\`\`\`

**When to Use Integration Testing:**

- Services have complex interdependent behavior
- Mocking would require duplicating significant business logic
- You need to verify actual integration between services
- The services are part of the same bounded context (e.g., DFD infrastructure layer)

**When to Use Unit Testing with Mocks:**

- Testing isolated units of functionality
- Dependencies are simple or cross-cutting concerns (like logging)
- You want to test error conditions that are hard to reproduce with real services
- Performance is a concern for test execution speed

**Testing Strategy Decision Tree:**

\`\`\`
Is this a high-level orchestrator/coordinator?
+- YES: Mock all dependencies (test orchestration logic only)
|       Example: AppDfdOrchestrator with 12 mocked dependencies
+- NO: Use integration testing approach
        +- Create real service instances
        +- Only mock cross-cutting concerns (LoggerService)
        +- Test actual service integration
             Example: InfraEdgeService with real InfraPortStateService
\`\`\`

**Angular + Vitest Setup:**

The test setup in \`src/test-setup.ts\` handles Angular JIT compilation globally via \`src/testing/compiler-setup.ts\`. Zone.js is loaded globally via \`src/testing/zone-setup.ts\`. TestBed state is NOT serializable across Vitest's forked processes, so each test file must initialize TestBed in its own \`beforeAll()\` hook if needed.

For complete implementation examples, see:
- \`src/app/pages/dfd/infrastructure/services/infra-edge.service.spec.ts\`
- \`src/app/pages/dfd/infrastructure/services/infra-port-state.service.spec.ts\`


## Integration Testing

Integration tests verify that components work correctly with real databases and services.

### Server Integration Tests (Go)

#### Running Integration Tests

```bash
# Run all integration tests (automatic setup and cleanup)
make test-integration

# This automatically:
# 1. Starts PostgreSQL container
# 2. Starts Redis container
# 3. Runs migrations
# 4. Starts server
# 5. Runs tests
# 6. Cleans up everything
```

#### Test Configuration

Integration tests use dedicated ports to avoid conflicts:
- **PostgreSQL**: Port 5433 (vs 5432 for development)
- **Redis**: Port 6380 (vs 6379 for development)
- **Server**: Port 8080

#### Writing Integration Tests

**Test File Naming**: `*_integration_test.go`

**Example**:
```go
// api/threat_model_integration_test.go
package api

import (
    "testing"
    "net/http"
    "net/http/httptest"
    "github.com/stretchr/testify/assert"
)

func TestDatabaseThreatModelIntegration(t *testing.T) {
    suite := SetupIntegrationTest(t)
    defer suite.TeardownIntegrationTest(t)

    // Create threat model
    threatModelData := map[string]interface{}{
        "name": "Integration Test TM",
        "description": "Test with real database",
    }

    req := suite.makeAuthenticatedRequest("POST", "/threat_models", threatModelData)
    w := suite.executeRequest(req)

    assert.Equal(t, http.StatusCreated, w.Code)

    // Verify in database
    var tm ThreatModel
    err := suite.db.First(&tm).Error
    assert.NoError(t, err)
    assert.Equal(t, "Integration Test TM", tm.Name)
}
```

#### Test Data Management

**Predictable Test Users** (using login hints):
```go
func createTestUser(hint string) (*User, string) {
    // Create specific test user 'alice@test.tmi' instead of random
    resp, _ := http.Get(
        "http://localhost:8080/oauth2/authorize?idp=test&login_hint=" + hint
    )

    // Parse token from response
    token := parseTokenFromResponse(resp)
    return &User{Email: hint + "@test.tmi"}, token
}

func TestMultiUserScenario(t *testing.T) {
    alice, aliceToken := createTestUser("alice")
    bob, bobToken := createTestUser("bob")

    // Test with both users
}
```

#### Test Patterns

**Complete Entity Lifecycle**:
```go
func TestThreatModelLifecycle(t *testing.T) {
    suite := SetupIntegrationTest(t)
    defer suite.TeardownIntegrationTest(t)

    // 1. Create
    createReq := suite.makeAuthenticatedRequest("POST", "/threat_models", data)
    createW := suite.executeRequest(createReq)
    assert.Equal(t, http.StatusCreated, createW.Code)
    tmID := parseID(createW.Body)

    // 2. Read
    getReq := suite.makeAuthenticatedRequest("GET", "/threat_models/" + tmID, nil)
    getW := suite.executeRequest(getReq)
    assert.Equal(t, http.StatusOK, getW.Code)

    // 3. Update
    updateReq := suite.makeAuthenticatedRequest("PUT", "/threat_models/" + tmID, updatedData)
    updateW := suite.executeRequest(updateReq)
    assert.Equal(t, http.StatusOK, updateW.Code)

    // 4. Delete
    deleteReq := suite.makeAuthenticatedRequest("DELETE", "/threat_models/" + tmID, nil)
    deleteW := suite.executeRequest(deleteReq)
    assert.Equal(t, http.StatusNoContent, deleteW.Code)

    // 5. Verify deletion
    verifyReq := suite.makeAuthenticatedRequest("GET", "/threat_models/" + tmID, nil)
    verifyW := suite.executeRequest(verifyReq)
    assert.Equal(t, http.StatusNotFound, verifyW.Code)
}
```

**Authorization Testing**:
```go
func TestAuthorizationMatrix(t *testing.T) {
    suite := SetupIntegrationTest(t)
    defer suite.TeardownIntegrationTest(t)

    alice, aliceToken := createTestUser("alice")
    bob, bobToken := createTestUser("bob")

    // Alice creates threat model
    tm := createThreatModel(aliceToken)

    // Test reader permissions
    addAuthorization(tm.ID, bob.Email, "reader", aliceToken)

    // Bob can read
    getReq := makeRequestWithToken("GET", "/threat_models/" + tm.ID, nil, bobToken)
    assert.Equal(t, http.StatusOK, suite.executeRequest(getReq).Code)

    // Bob cannot write
    updateReq := makeRequestWithToken("PUT", "/threat_models/" + tm.ID, data, bobToken)
    assert.Equal(t, http.StatusForbidden, suite.executeRequest(updateReq).Code)

    // Bob cannot delete
    deleteReq := makeRequestWithToken("DELETE", "/threat_models/" + tm.ID, nil, bobToken)
    assert.Equal(t, http.StatusForbidden, suite.executeRequest(deleteReq).Code)
}
```

### OpenAPI-Driven Integration Test Framework

<!-- Migrated from: docs/developer/testing/integration-test-plan.md on 2025-01-24 -->

TMI uses an OpenAPI-driven integration test framework located in `test/integration/`. The framework provides:

- **OAuth Authentication**: Automated OAuth flows via the OAuth callback stub
- **Request Building**: Type-safe request construction with fixtures
- **Response Validation**: OpenAPI schema validation for all responses
- **Assertion Helpers**: Specialized assertions for API responses

#### Framework Structure

```
test/integration/
├── framework/
│   ├── client.go       # HTTP client with authentication
│   ├── oauth.go        # OAuth authentication utilities
│   ├── fixtures.go     # Test data fixtures
│   ├── assertions.go   # Test assertion helpers
│   └── database.go     # Database utilities
├── spec/
│   ├── schema_loader.go    # OpenAPI schema loading
│   └── openapi_validator.go # Response validation
└── workflows/
    ├── example_test.go          # Framework demonstration
    ├── oauth_flow_test.go       # OAuth tests
    ├── threat_model_crud_test.go # Threat model CRUD
    ├── diagram_crud_test.go     # Diagram CRUD
    ├── user_operations_test.go  # User operations
    ├── user_preferences_test.go # User preferences
    └── admin_promotion_test.go  # Admin promotion
```

#### Writing Framework Tests

```go
package workflows

import (
    "os"
    "testing"
    "github.com/ericfitz/tmi/test/integration/framework"
)

func TestResourceCRUD(t *testing.T) {
    // Skip if not running integration tests
    if os.Getenv("INTEGRATION_TESTS") != "true" {
        t.Skip("Skipping integration test")
    }

    serverURL := os.Getenv("TMI_SERVER_URL")
    if serverURL == "" {
        serverURL = "http://localhost:8080"
    }

    // Ensure OAuth stub is running
    if err := framework.EnsureOAuthStubRunning(); err != nil {
        t.Fatalf("OAuth stub not running: %v", err)
    }

    // Authenticate
    userID := framework.UniqueUserID()
    tokens, err := framework.AuthenticateUser(userID)
    framework.AssertNoError(t, err, "Authentication failed")

    // Create client
    client, err := framework.NewClient(serverURL, tokens)
    framework.AssertNoError(t, err, "Client creation failed")

    // Use subtests for each operation
    t.Run("Create", func(t *testing.T) {
        fixture := framework.NewThreatModelFixture().
            WithName("Test Model")

        resp, err := client.Do(framework.Request{
            Method: "POST",
            Path:   "/threat_models",
            Body:   fixture,
        })
        framework.AssertNoError(t, err, "Request failed")
        framework.AssertStatusCreated(t, resp)
    })
}
```

#### Test Coverage Plan

TMI aims for 100% API coverage (178 operations across 92 paths) organized in three tiers:

| Tier | Purpose | Run Frequency | Time Budget |
|------|---------|---------------|-------------|
| Tier 1 | Core workflows (OAuth, CRUD) | Every commit | < 2 min |
| Tier 2 | Feature tests (metadata, webhooks, addons) | Nightly | < 10 min |
| Tier 3 | Edge cases & admin operations | Weekly | < 15 min |

For the complete integration test plan including implementation roadmap and coverage tracking, see the source documentation at `docs/migrated/developer/testing/integration-test-plan.md`.

## API Testing

TMI uses Postman collections and Newman for comprehensive API testing.

### Running API Tests

```bash
# Run all API tests
make test-api

# Or run manually
cd test/postman
./run-tests.sh
```

### Test Collections

Located in `test/postman/` directory:
- `comprehensive-test-collection.json` - Main test suite
- `unauthorized-tests-collection.json` - 401 error testing
- `threat-crud-tests-collection.json` - Threat CRUD operations
- `metadata-tests-collection.json` - Metadata operations
- `complete-metadata-tests-collection.json` - Full metadata operations
- `permission-matrix-tests-collection.json` - Authorization testing
- `bulk-operations-tests-collection.json` - Batch operations
- `collaboration-tests-collection.json` - WebSocket collaboration
- `advanced-error-scenarios-collection.json` - 409, 422 edge cases
- `oauth-complete-flow-collection.json` - OAuth flow testing
- `saml-tests-collection.json` - SAML testing
- `webhooks-tests-collection.json` - Webhook operations
- `addons-tests-collection.json` - Addon operations
- `survey-tests-collection.json` - Survey operations
- `ownership-transfer-tests-collection.json` - Ownership transfer

### Test Coverage

API tests cover:
- 70+ endpoints
- 91 workflow methods
- All HTTP status codes (200, 201, 204, 400, 401, 403, 404, 409, 422, 500)
- Authentication and authorization
- CRUD operations for all entities
- Metadata operations
- Batch operations
- Error scenarios

### Threat Model API Coverage Analysis

<!-- Migrated from: docs/developer/testing/postman-threat-model-coverage.md on 2026-01-24 -->

A comprehensive coverage analysis tracks test coverage across all 41 threat model paths (105 operations):

| Metric | Value |
|--------|-------|
| Total Threat Model Paths | 41 |
| Total Operations | 105 |
| Operations with Success Tests | ~85 (81%) |
| Operations with 401 Tests | ~25 (24%) |
| Operations with 403 Tests | ~15 (14%) |
| Operations with 404 Tests | ~35 (33%) |
| Operations with 400 Tests | ~30 (29%) |

**Key Gap Areas:**
- Sub-resource 401 tests (threats, diagrams, metadata endpoints)
- Authorization 403 tests for writer/reader role scenarios
- Rate limit (429) and server error (500) tests

**Collection Files** (`test/postman/`):
- `comprehensive-test-collection.json` - Full workflow tests
- `unauthorized-tests-collection.json` - 401 authentication tests
- `permission-matrix-tests-collection.json` - Multi-user authorization
- `threat-crud-tests-collection.json` - Threat entity CRUD
- `collaboration-tests-collection.json` - WebSocket collaboration
- `advanced-error-scenarios-collection.json` - 409, 422 edge cases

For complete coverage matrix, gap analysis, and implementation recommendations, see `docs/migrated/developer/testing/postman-threat-model-coverage.md`.

### Writing Postman Tests

**Basic Test**:
```javascript
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Response has threat models", function () {
    const response = pm.response.json();
    pm.expect(response).to.be.an('array');
    pm.expect(response.length).to.be.above(0);
});
```

**Advanced Test with Setup**:
```javascript
// Pre-request Script
const data = {
    name: "Test Threat Model",
    description: "Created by test"
};
pm.collectionVariables.set("threat_model_data", JSON.stringify(data));

// Test Script
pm.test("Threat model created", function () {
    pm.response.to.have.status(201);
    const response = pm.response.json();

    pm.expect(response).to.have.property('id');
    pm.expect(response.name).to.equal("Test Threat Model");

    // Save ID for subsequent tests
    pm.collectionVariables.set("threat_model_id", response.id);
});
```

## End-to-End Testing

TMI-UX uses Playwright for E2E testing.

### Running E2E Tests

```bash
# Run all E2E tests
pnpm run test:e2e

# Run in headed mode (visible browser)
pnpm run test:e2e:headed

# Run with Playwright UI
pnpm run test:e2e:ui

# Run in debug mode
pnpm run test:e2e:debug

# Run specific browser
pnpm run test:e2e:chromium
pnpm run test:e2e:firefox
pnpm run test:e2e:webkit
```

### Playwright Configuration

E2E tests are configured in `playwright.config.ts` and test files live under `e2e/`. The configuration runs tests against three browser projects (Chromium, Firefox, WebKit) and starts a local dev server automatically.

### Writing E2E Tests

**Test File Naming**: `*.spec.ts` (in `e2e/tests/`)

**Example Login Test**:
```typescript
// e2e/tests/login.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Login Flow', () => {
  test.beforeEach(async ({ page }) => {
    await page.goto('/');
  });

  test('should display login page', async ({ page }) => {
    await expect(page.getByText('Sign In')).toBeVisible();
  });

  test('should login with test provider', async ({ page }) => {
    await page.getByText('Test Login').click();
    await expect(page).toHaveURL(/.*dashboard/);
    await expect(page.getByText('Threat Models')).toBeVisible();
  });
});
```

**Example Diagram Test**:
```typescript
// e2e/tests/diagram.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Diagram Editor', () => {
  test.beforeEach(async ({ page }) => {
    // Login and navigate to diagram
    await page.goto('/threat-models/123/diagrams/456');
  });

  test('should add process to diagram', async ({ page }) => {
    // Open shape palette
    await page.getByTestId('shape-palette').click();

    // Select process shape
    await page.getByTestId('shape-process').click();

    // Click on canvas to add
    await page.getByTestId('diagram-canvas').click({ position: { x: 200, y: 200 } });

    // Verify process added
    await expect(page.locator('[data-shape=process]')).toBeVisible();
  });

  test('should edit process label', async ({ page }) => {
    await page.locator('[data-shape=process]').first().dblclick();
    await page.getByTestId('label-input').fill('Authentication Service');
    await page.getByTestId('label-save').click();

    await expect(page.locator('[data-shape=process]').first())
      .toContainText('Authentication Service');
  });
});
```

### DFD Component Integration Test Plan

<!-- Migrated from: docs/agent/dfd-integration-test-plan.md on 2026-01-25 -->

This section defines a comprehensive browser-based integration test plan for the DFD (Data Flow Diagram) component. The plan prioritizes catching selection styling persistence issues while providing complete coverage of all DFD features.

**Note:** This is a planned test suite. Existing DFD integration tests use Vitest and are located in `src/app/pages/dfd/integration/`. Those tests are currently skipped pending conversion to browser-based Playwright E2E tests due to Angular CDK JIT compilation issues in the Vitest environment.

#### Testing Philosophy

The DFD component requires browser-first integration testing because:
- Real browser environments test actual user interactions
- DOM verification inspects actual SVG elements and CSS properties
- Visual regression detection catches styling issues that unit tests miss
- Performance monitoring measures actual browser rendering performance

#### Critical Issues Priority

| Priority | Issue | Impact | Test Focus |
|----------|-------|--------|------------|
| 1 (Highest) | Selection Styling Persistence | After undo operations, restored cells retain selection styling (glow effects, tools) | Verify clean state restoration after undo/redo |
| 2 | Visual Effects State Management | Visual effects may accumulate or persist across operations | State transitions maintain correct styling throughout workflows |
| 3 | History System Integration | Visual effects may pollute undo/redo history | History contains only structural changes, not visual effects |

#### Proposed Test Structure

\`\`\`
e2e/tests/dfd/
├── critical/
│   ├── selection-styling-persistence.spec.ts    # Priority 1 bug
│   ├── visual-effects-consistency.spec.ts       # Visual state management
│   └── history-system-integrity.spec.ts         # History filtering
├── core-features/
│   ├── node-creation-workflows.spec.ts          # Node creation and styling
│   ├── edge-creation-connections.spec.ts        # Edge creation and validation
│   ├── drag-drop-operations.spec.ts             # Movement and positioning
│   └── port-management.spec.ts                  # Port visibility and connections
├── user-workflows/
│   ├── complete-diagram-creation.spec.ts        # End-to-end workflows
│   ├── context-menu-operations.spec.ts          # Right-click operations
│   ├── keyboard-interactions.spec.ts            # Keyboard shortcuts
│   └── multi-user-collaboration.spec.ts         # Real-time collaboration
├── advanced-features/
│   ├── z-order-embedding.spec.ts                # Layer management
│   ├── export-functionality.spec.ts             # Export to various formats
│   ├── label-editing.spec.ts                    # In-place text editing
│   └── performance-testing.spec.ts              # Large diagram performance
└── browser-specific/
    ├── responsive-behavior.spec.ts              # Window resize, zoom, pan
    ├── cross-browser-compatibility.spec.ts      # Browser-specific behaviors
    └── accessibility-testing.spec.ts            # Keyboard navigation, a11y
\`\`\`

#### Critical Test: Selection Styling Persistence

The highest priority test verifies that deleted and restored cells have clean state:

\`\`\`typescript
import { test, expect } from '@playwright/test';
import { DfdPage } from '../../helpers/dfd-page';

test.describe('Selection Styling Persistence Bug', () => {
  test('should restore deleted nodes without selection styling', async ({ page }) => {
    const dfd = new DfdPage(page);

    // Create node
    await dfd.createNode('actor', { x: 100, y: 100 });
    await expect(dfd.getNode('actor')).toBeVisible();

    // Select node and verify selection styling
    await dfd.selectNode('actor');
    await dfd.verifySelectionStyling('actor', true);
    await dfd.verifyTools('actor', ['button-remove', 'boundary']);

    // Delete selected node
    await dfd.deleteSelected();
    await expect(dfd.getNodes()).toHaveCount(0);

    // Undo deletion - CRITICAL VERIFICATION
    await dfd.undo();
    await expect(dfd.getNodes()).toHaveCount(1);

    // VERIFY: No selection styling artifacts
    await dfd.verifySelectionStyling('actor', false);
    await dfd.verifyTools('actor', []);
    await dfd.verifyCleanState('actor');

    // VERIFY: Graph selection is empty
    await expect(dfd.getSelectedCells()).toHaveCount(0);
  });
});
\`\`\`

#### Styling Constants Reference

Tests should use centralized styling constants from \`src/app/pages/dfd/constants/styling-constants.ts\`:

| Constant | Value | Usage |
|----------|-------|-------|
| \`DFD_STYLING.SELECTION.GLOW_COLOR\` | \`rgba(255, 0, 0, 0.8)\` | Selection glow effect |
| \`DFD_STYLING.HOVER.GLOW_COLOR\` | \`rgba(255, 0, 0, 0.6)\` | Hover glow effect |
| \`DFD_STYLING.CREATION.GLOW_COLOR\` | \`rgba(0, 150, 255, 0.9)\` | Creation highlight (blue) |
| \`DFD_STYLING.CREATION.FADE_DURATION_MS\` | \`500\` | Fade animation duration |
| \`DFD_STYLING.SELECTION.GLOW_BLUR_RADIUS\` | \`8\` | Selection blur radius |

#### Implementation Priority

| Phase | Week | Focus |
|-------|------|-------|
| 1 | Week 1 | Selection styling persistence tests, visual effects state management, basic Playwright infrastructure |
| 2 | Week 2 | Node/edge creation workflows, history system integration, port management and connections |
| 3 | Week 3 | Complete user workflows, performance testing, browser-specific behaviors |
| 4 | Week 4 | Multi-user collaboration, export functionality, cross-browser compatibility |

#### Success Criteria

- Selection styling persistence eliminated - no selection artifacts after undo
- Visual effects state management - clean state transitions
- History system integrity - only structural changes in history
- Complete workflow testing - end-to-end diagram creation
- Performance validation - large diagrams handle smoothly
- Real DOM verification - actual SVG and CSS inspection

For the complete test plan with all test scenarios and implementation details, see \`docs/migrated/agent/dfd-integration-test-plan.md\`.

## WebSocket Testing

### Manual WebSocket Testing

TMI provides a WebSocket test harness for manual testing:

```bash
# Build test harness
make build-wstest

# Run 3-terminal test (alice as host, bob and charlie as participants)
make wstest

# Run monitor mode
make monitor-wstest

# Clean up
make clean-wstest
```

### Automated WebSocket Testing

**Test File**: `postman/collaboration-tests-collection.json`

Tests WebSocket functionality:
- Session creation and joining
- Diagram operations broadcast
- Presenter mode
- Cursor sharing
- User join/leave events

## CATS Security Fuzzing

<!-- Migrated from: docs/developer/testing/README.md on 2025-01-24 -->

CATS (Contract-driven Automatic Testing Suite) is a security fuzzing tool that tests API endpoints for vulnerabilities and spec compliance.

### What is CATS

CATS automatically generates, runs, and reports tests with minimum configuration and no coding effort. Tests are self-healing and do not require maintenance.

**Features:**

- Boundary testing (very long strings, large numbers)
- Type confusion testing
- Required field validation
- Authentication bypass testing
- Malformed input handling

### Running CATS

```bash
# Full fuzzing with OAuth authentication
make cats-fuzz

# Fuzz with specific user
make cats-fuzz FUZZ_USER=alice

# Fuzz specific endpoint
make cats-fuzz ENDPOINT=/addons

# Fuzz specific server
make cats-fuzz FUZZ_SERVER=http://localhost:8080

# Analyze results
make analyze-cats-results
```

### Supported Fuzzing Topology

CATS drives a high, sustained request rate (`maxRequestsPerMinute=3000`, ≈50 req/s) against the dev server, so the dev environment must expose the server on a path that does not collapse under load and must not let the server be restarted mid-run. The supported topology (see issue #463) is:

1. **Server reached via NodePort, not `kubectl port-forward`.** The kind dev cluster publishes the `tmi-server` Service NodePort (`30080`) on the host as `localhost:8080` via `extraPortMappings` (`deployments/k8s/dev/kind-cluster.yml`). `kubectl port-forward` is a single-process userspace proxy that drops connections under CATS's rate — earlier runs through it returned ~99% `CONNECTION_ERROR_999` (TCP-level failures, not HTTP rejections). The NodePort path uses Docker's published port + kube-proxy DNAT and has no userspace bottleneck. `scripts/lib/deploy.py` therefore does **not** port-forward the server (only Redis, which is low-throughput, is forwarded for host integration tests).

2. **Tolerant health probes.** The probe target `/` runs a full DB+Redis health check on every request. Under fuzz load it can exceed the default 1 s probe timeout; with tight probes Kubernetes then restarts a server that is merely *busy*, crashlooping it mid-fuzz (which also surfaces as mass `CONNECTION_ERROR_999`). The dev manifests (`server.yml`, `server-oracle.yml`) use deliberately tolerant readiness/liveness probes (`timeoutSeconds: 5`, raised `failureThreshold`) and extra CPU/memory headroom so a busy server keeps serving and only a truly hung one is restarted. This is dev-only tuning, not the production posture.

3. **Database reachability from the in-cluster server.** `config-development.yml` points the DB at `localhost:5432` (correct for host-side tools such as `bin/tmi-dbtool` / `cats-seed`, which connect from the host). When that file is delivered to the in-cluster server as a ConfigMap, `scripts/lib/deploy.py` rewrites **only** the database-URL host to `host.docker.internal` so the server pod can reach the host-published Postgres. Do not change `config-development.yml` back to `host.docker.internal` — host-side seeding would then fail to resolve it.

**Prerequisites for a run:** a running kind dev environment (`make dev-up`) **created after** these settings landed (an existing cluster must be recreated for the NodePort mapping to take effect — `make dev-nuke`, or `make dev-cluster-down && make dev-cluster-up`), the OAuth stub (`make start-oauth-stub`, used by `cats-seed`), and the host Postgres container.

> **Note (Docker Desktop for Mac):** host→container traffic still traverses Docker Desktop's userspace network proxy, which saturates at request rates **far above** CATS's ≈50 req/s (unbounded bursts of hundreds/sec can still cause loss and even OOM-restart the single dev replica). This is well above the fuzzer's configured rate; keep `maxRequestsPerMinute` at its default. If you need rates beyond that ceiling, run CATS from inside the cluster (as a Job) so traffic never leaves the cluster network.

### Public Endpoint Handling

<!-- Migrated from: docs/developer/testing/cats-public-endpoints.md on 2025-01-24 -->

TMI has 17 public endpoints (OAuth, OIDC, SAML) that are intentionally accessible without authentication per RFC specifications:

**Public Endpoint Categories:**

| Category | Count | RFC/Standard |
|----------|-------|--------------|
| OIDC Discovery | 5 | RFC 8414 |
| OAuth Flow | 6 | RFC 6749 |
| SAML Flow | 6 | SAML 2.0 |

**Implementation:**
- Marked with `x-public-endpoint: true` vendor extension in OpenAPI spec
- CATS uses `--skipFuzzersForExtension=x-public-endpoint=true:BypassAuthentication` to skip auth bypass tests
- All other security fuzzers still run on these endpoints

**Cacheable Endpoints:**

6 discovery endpoints use `Cache-Control: public, max-age=3600` (intentionally cacheable per RFC 8414/7517/9728):
- Marked with `x-cacheable-endpoint: true` vendor extension
- CATS uses `--skipFuzzersForExtension=x-cacheable-endpoint=true:CheckSecurityHeaders`

**IDOR False Positive Handling:**

Filter parameters (like `threat_model_id`, `addon_id`) are not IDOR vulnerabilities - they narrow results, not authorize access. The results parser marks these as false positives.

For complete documentation, see `docs/migrated/developer/testing/cats-public-endpoints.md`.

### Output

Results are stored in `test/outputs/cats/`:

- `cats-results.db` - SQLite database of parsed results
- `report/` - Detailed HTML and JSON reports

### Analyzing CATS Results

<!-- Migrated from: docs/developer/prompts/cats-fuzzer-analysis.md on 2025-01-24 -->

Test results are saved as individual JSON files (`Test*.json`) in `test/outputs/cats/report/`. Each result has one of these statuses:
- `error` - Test failed with unexpected behavior
- `warn` - Test produced warnings
- `success` - Test passed

After running CATS, parse results into a SQLite database for analysis:

```bash
# Parse results into SQLite
make parse-cats-results

# Query parsed results (excludes false positives)
make query-cats-results

# Full analysis pipeline
make analyze-cats-results
```

When reviewing CATS results, categorize each finding as:

| Category | Description | Action |
|----------|-------------|--------|
| **Should Fix (High)** | Security vulnerability | Fix immediately |
| **Should Fix (Medium)** | API contract violation | Fix in next sprint |
| **Should Fix (Low)** | Minor compliance issue | Add to backlog |
| **Should Investigate** | Unclear behavior | Review with team |
| **False Positive** | Expected/correct behavior | Mark as ignored |
| **Should Ignore** | By design or not applicable | Document reason |

**Example Classifications:**

- **False Positive**: Server returns 200 for `GET /` without authorization - this endpoint is intentionally public (`security: []`)
- **Should Investigate**: Unexpected Accept-Language header handling - needs design decision
- **Should Fix (Low)**: Server returns 400 instead of 405 for unsupported HTTP method
- **Should Fix (Medium)**: Response Content-Type doesn't match OpenAPI schema

**AI-Assisted Analysis**: For large result sets, use AI agents to analyze `test/outputs/cats/report/` files, classifying each error/warning as "should fix", "should ignore", "false positive", or "should investigate" with priority and reasoning.

#### Example Security Analysis Report

<!-- Migrated from: docs/security/cats-fuzzer-analysis.md on 2026-01-24 -->

A comprehensive security analysis report from a CATS fuzzing run (November 2025, CATS v13.3.2) is available at `docs/migrated/security/cats-fuzzer-analysis.md`. This report demonstrates the analysis approach for CATS results, including:

- **Executive summary** with test statistics and key findings
- **Prioritized findings** categorized by severity (Must Fix, Should Fix, Ignore)
- **False positive identification** with RFC references for expected behavior
- **Recommended action plan** with time estimates and file locations

The report analyzed 35,680 test results and identified 2 actionable patterns (security headers and error response content types) while documenting 7 false positive categories.

**Key Security Headers Identified:**
- `Cache-Control: no-store` - Prevents caching of sensitive data
- `X-Content-Type-Options: nosniff` - Prevents MIME-type sniffing attacks
- `X-Frame-Options: DENY` - Prevents clickjacking attacks
- `Content-Security-Policy: frame-ancestors 'none'` - Modern clickjacking protection

See [OWASP HTTP Headers Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Headers_Cheat_Sheet.html) for current header recommendations.

#### Historical Findings Analysis

<!-- Migrated from: docs/developer/testing/cats-findings-plan.md on 2025-01-24 -->

Early CATS fuzzing identified several important issues that have been resolved:

1. **CheckDeletedResourcesNotAvailable Bug** - `DeleteGroupAndData` was looking up groups by name instead of `internal_uuid`, causing incorrect deletions when multiple groups shared the same name. Fixed in `auth/repository/deletion_repository.go`.

2. **RemoveFields on oneOf Schemas** - CATS doesn't fully understand `oneOf` constraints. When removing fields from `CreateAdministratorRequest` (which requires exactly one of `email`, `provider_user_id`, or `group_name`), the API correctly returns 400.

3. **XSS on Query Parameters** - XSS warnings on GET requests are false positives for JSON APIs. TMI returns `application/json`, not HTML, so XSS payloads in query parameters are not exploitable. The `parse-cats-results.py` script now automatically flags these.

For the complete historical analysis and bug traces, see `docs/migrated/developer/testing/cats-findings-plan.md`.

### CATS False Positives

<!-- Migrated from: docs/developer/testing/cats-oauth-false-positives.md on 2025-01-24 -->

CATS may flag legitimate API responses as "errors" due to expected behavior patterns. These are **not security vulnerabilities** - they are correct, RFC-compliant responses or expected API behavior.

The `scripts/parse-cats-results.py` script automatically detects and marks false positives using the `is_false_positive()` function, which handles 16+ categories:

| Category | Response Codes | Description |
|----------|---------------|-------------|
| OAuth/Auth | 401, 403 | Expected authentication failures during fuzzing |
| Rate Limiting | 429 | Infrastructure protection, not API behavior |
| Validation | 400 | API correctly rejects malformed input |
| Not Found | 404 | Expected when fuzzing with random/invalid resource IDs |
| IDOR | 200 | Filter parameters and admin endpoints behave correctly |
| HTTP Methods | 400, 405 | Correct rejection of unsupported methods |
| Response Contract | Various | Header mismatches are spec issues, not security issues |
| Conflict | 409 | Duplicate name conflicts from fuzzed values |
| Content Type | 400 | Go HTTP layer transport errors (text/plain) |
| Injection | Various | JSON API data reflection is not XSS |
| Header Validation | 400 | Correct rejection of malformed headers |
| Transfer Encoding | 501 | Correct rejection per RFC 7230 |

**Using Filtered Results:**

The database provides two views:
- `test_results_view` - All tests with `is_oauth_false_positive` flag
- `test_results_filtered_view` - Excludes false positives (recommended)

```sql
-- Query actual errors (excluding false positives)
SELECT * FROM test_results_filtered_view WHERE result = 'error';

-- View false positives separately
SELECT * FROM test_results_view WHERE is_oauth_false_positive = 1;
```

**Quick Reference:**

| Scenario | Is False Positive? | Reason |
|----------|-------------------|---------|
| 401 with "invalid_token" | Yes | Correct OAuth error response |
| 403 with "forbidden" | Yes | Correct permission denied |
| 409 on POST /admin/groups | Yes | Duplicate name from fuzzed values |
| 400 from header fuzzers | Yes | Correct header validation |
| 429 rate limit | Yes | Infrastructure protection |
| 404 from boundary fuzzers | Yes | Expected with invalid IDs |
| 500 with "NullPointerException" | No | Actual server error |

For complete details on all false positive categories, see `docs/migrated/developer/testing/cats-oauth-false-positives.md`.

#### Detailed False Positive Categories

<!-- Migrated from: docs/developer/testing/cats-false-positives.md on 2026-01-24 -->

The following are documented false positives with detailed explanations:

**1. PrefixNumbersWithZeroFields (400 Bad Request)**
- CATS sends numeric values as strings with leading zeros (e.g., `"0095"`)
- JSON numbers with leading zeros are invalid per RFC 8259
- The API correctly rejects these malformed inputs

**2. NoSQL Injection Detection (201 Created)**
- CATS reports "NoSQL injection vulnerability detected" when payloads like `{ $where: function() { return true; } }` are stored
- TMI uses PostgreSQL, not MongoDB - NoSQL operators have no effect
- The payload is stored as a literal string, not executed

**3. POST /admin/administrators Validation (400 Bad Request)**
- This endpoint uses `oneOf` schema requiring exactly one of: `email`, `provider_user_id`, or `group_name`
- CATS generates bodies that may not satisfy the oneOf constraint
- The API correctly validates and returns 400 for invalid combinations

**4. Connection Errors (Response Code 999)**
- HTTP 999 is not a real status code - it indicates connection errors (CATS code 953, TCP-level failures, not HTTP rejections)
- A *small* number can occur with URL encoding issues (e.g., trailing `%`) — those are genuine CATS/network artifacts, not API bugs
- A *large* fraction of 999s (e.g. most of the run) means the dev topology is wrong, not the API. This was issue #463: routing through `kubectl port-forward` and/or the server crashlooping when its health-check probe timed out under load produced ~99% 999s. See **Supported Fuzzing Topology** above — use the NodePort path, tolerant probes, and a cluster recreated after those settings landed. A healthy run has effectively zero 999s.

**5. StringFieldsLeftBoundary on Optional Fields (201 Created)**
- CATS sends empty strings for optional fields and expects 4XX
- Empty strings on optional fields are valid input
- The API correctly creates resources with empty optional fields

**6. GET Filter Parameters Returning Empty Results (200 OK)**
- CATS sends fuzzing values as filter parameters
- Returning empty results for non-matching filters is standard REST behavior
- Endpoints: `/admin/groups`, `/admin/users`, `/admin/administrators`

**7. XSS on Query Parameters (200 OK)**
- TMI is a JSON API, not an HTML-rendering application
- XSS requires HTML context to execute - JSON responses don't render HTML
- Client applications handle output encoding, not the API

**8. POST /admin/groups Duplicate Rejection (409 Conflict)**
- CATS's boundary fuzzers may trigger duplicate group creation
- 409 Conflict is proper REST semantics for duplicate resources

**9. POST /admin/administrators User/Group Not Found (404)**
- CATS generates random values for reference fields
- 404 is correct when referenced users/groups don't exist

#### CATS Bugs Fixed in 13.6.0

The following fuzzers were previously skipped due to CATS 13.5.0 bugs but are now re-enabled:

- **MassAssignmentFuzzer**: Was crashing with `JsonPath.InvalidModificationException` on array properties ([#191](https://github.com/Endava/cats/issues/191))
- **InsertRandomValuesInBodyFuzzer**: Was crashing with `IllegalArgumentException: count is negative` during HTML report generation ([#193](https://github.com/Endava/cats/issues/193))

Ensure you're running CATS 13.6.0 or later to avoid these issues.

#### Template Injection Protection

TMI validates addon `name` and `description` fields for template injection patterns (defense-in-depth):

| Pattern | Description | Example |
|---------|-------------|---------|
| `{{` / `}}` | Handlebars, Jinja2, Angular, Go templates | `{{constructor.constructor('alert(1)')()}}` |
| `${` | JavaScript template literals, Freemarker | `${alert(1)}` |
| `<%` / `%>` | JSP, ASP, ERB server templates | `<%=System.getProperty('user.home')%>` |
| `#{` | Spring EL, JSF EL expressions | `#{T(java.lang.Runtime).exec('calc')}` |
| `${{` | GitHub Actions context injection | `${{github.event.issue.title}}` |

NoSQL syntax is allowed since it's harmless in a SQL (PostgreSQL) context.

### CATS Remediation Plan

<!-- Migrated from: docs/developer/testing/cats-remediation-plan.md on 2026-01-24 -->

TMI maintains a detailed remediation plan documenting the analysis and resolution of all CATS fuzzing findings. The plan tracks:

- **24,211 successes** (99.4%), **116 errors** (0.5%), **39 warnings** (0.2%)
- Issue categories: False positives, OpenAPI spec issues, potential security issues, SAML documentation, input validation edge cases
- All issues resolved with documented resolutions

Key resolutions include:
- **IDOR on DELETE /addons/{id}**: False positive - admin-only endpoint by design (see `api/addon_handlers.go` line 207)
- **Admin endpoint HappyPath failures**: OpenAPI spec updated with `oneOf` and `maximum` constraints
- **WebhookQuota schema mismatch**: Added `created_at`/`modified_at` fields to schema
- **SAML 400 responses**: Added to OpenAPI spec for `/saml/{provider}/login` and `/saml/{provider}/metadata`

For complete remediation details including OpenAPI changes and expected metrics, see `docs/migrated/developer/testing/cats-remediation-plan.md`.

### Fuzzer Coverage Analysis

<!-- Added: 2026-02-01 -->

CATS v13.7.0 includes 193 registered fuzzers across 4 categories: Field (83), Header (39), HTTP (26), and Linter (41). TMI runs **106 fuzzers** with the following configuration:

#### Security-Critical Fuzzers (Verified Running)

| Fuzzer | Tests/Run | Purpose |
|--------|-----------|---------|
| MassAssignment | 6,668 | Detects mass assignment vulnerabilities |
| SSRFInUrlFields | 3,268 | Tests SSRF on 35 URI-format fields |
| CommandInjectionInStringFields | 2,760 | OS command injection testing |
| SqlInjectionInStringFields | 2,760 | SQL injection testing |
| XssInjectionInStringFields | 2,760 | Cross-site scripting testing |
| HomoglyphEnumFields | 66 | Unicode homoglyph attacks on enums |
| DefaultValuesInFields | 41 | Tests fields with default values |
| InsecureDirectObjectReferences | 37 | IDOR vulnerability testing |
| SwapDiscriminatorValuesFields | 25 | Tests polymorphic schema handling |
| OverflowMapSizeFields | 22 | Map/dict overflow testing |
| MinGreaterThanMaxFields | 1 | Boundary constraint testing |

#### Skipped Fuzzers (11 - Documented False Positives)

These fuzzers are explicitly skipped via `--skipFuzzers` because TMI correctly rejects the malformed input (returns 400), but CATS expects 2XX responses:

| Fuzzer | Reason Skipped |
|--------|----------------|
| `DuplicateHeaders` | TMI ignores duplicate headers (valid per HTTP spec) |
| `LargeNumberOfRandomAlphanumericHeaders` | TMI ignores extra headers (valid behavior) |
| `EnumCaseVariantFields` | TMI uses case-sensitive enum validation (stricter is valid) |
| `BidirectionalOverrideFields` | Unicode BiDi chars correctly rejected (security protection) |
| `ResponseHeadersMatchContractHeaders` | Flags missing optional headers as errors |
| `PrefixNumbersWithZeroFields` | Leading zeros in JSON numbers correctly rejected (RFC 8259) |
| `ZalgoTextInFields` | Exotic Unicode correctly handled |
| `HangulFillerFields` | Korean filler characters correctly handled |
| `AbugidasInStringFields` | Indic script characters correctly handled |
| `FullwidthBracketsFields` | CJK brackets correctly handled |
| `ZeroWidthCharsInValuesFields` | Zero-width characters correctly handled |

#### Conditionally Skipped Fuzzers (4 - Via Vendor Extensions)

| Extension | Fuzzer Skipped | Endpoints | Reason |
|-----------|---------------|-----------|--------|
| `x-public-endpoint=true` | BypassAuthentication | 17 public endpoints | RFC-compliant public access |
| `x-cacheable-endpoint=true` | CheckSecurityHeaders | 6 discovery endpoints | RFC 8414/7517/9728 caching |
| `x-skip-deleted-resource-check=true` | CheckDeletedResourcesNotAvailable | `/me` | Users can't delete themselves |
| `x-skip-idor-check=true` | InsecureDirectObjectReferences | `/oauth2/revoke` | Valid per RFC 7009 |

#### Optional Fuzzer Categories (Not Enabled)

CATS supports optional fuzzer categories that are **not enabled** for TMI:

| Category | Flag | Fuzzers | Why Not Enabled |
|----------|------|---------|-----------------|
| Emoji | `--includeEmojis` | ~14 | High false positive risk; JSON APIs handle emojis correctly |
| Control Chars | `--includeControlChars` | ~8 | Already skip similar fuzzers; TMI rejects control chars correctly |
| Whitespace | `--includeWhitespaces` | ~7 | Already skip ZeroWidthChars; high false positive risk |

These categories generate false positives because TMI's input validation correctly rejects malformed Unicode (returns 400), but CATS expects 2XX responses.

#### Schema-Specific Fuzzers

Some fuzzers only trigger when specific schema features exist:

| Fuzzer | Schema Feature | TMI Count | Status |
|--------|---------------|-----------|--------|
| SwapDiscriminatorValuesFields | Discriminator schemas | 5 | Running |
| DateRangeInversion | Paired date fields (startDate/endDate) | 0 | Won't trigger (correct) |
| TemporalLogicFields | Date logic validation | 0 | Won't trigger (correct) |
| MinGreaterThanMaxFields | min/max constraints | 25 | Running |
| UserDictionaryFields | --words file | N/A | Not configured |

#### Verifying Fuzzer Coverage

Query the CATS results database to see which fuzzers ran:

```bash
# List all fuzzers that ran
sqlite3 test/outputs/cats/cats-results.db "SELECT DISTINCT name FROM fuzzers ORDER BY name"

# Check security-critical fuzzer test counts
sqlite3 test/outputs/cats/cats-results.db "
SELECT f.name, COUNT(*) as tests
FROM tests t JOIN fuzzers f ON t.fuzzer_id = f.id
WHERE f.name IN ('SSRFInUrlFields','MassAssignment','SqlInjectionInStringFields')
GROUP BY f.name"
```

### CATS Test Data Setup

<!-- Migrated from: docs/developer/testing/cats-test-data-setup.md on 2026-01-24 -->
<!-- Updated 2026-04-10: cats-seed replaced by tmi-dbtool -->

CATS fuzzing can report false positives when testing endpoints that require prerequisite objects (e.g., testing `GET /threat_models/{id}/threats/{threat_id}` fails with 404 when no threat model exists). TMI addresses this by pre-creating a complete object hierarchy before fuzzing.

Test data is defined declaratively in `test/seeds/cats-seed-data.json` (a JSON seed file) rather than being hardcoded in Go source. The `tmi-dbtool` processes this file in import test data mode to create all required entities. See [[Database-Tool-Reference]] for full documentation of the tool and seed file format.

#### Object Hierarchy

```
threat_model (root)
├── threats
│   └── metadata
├── diagrams
│   └── metadata
├── documents
│   └── metadata
├── assets
│   └── metadata
├── notes
│   └── metadata
├── repositories
│   └── metadata
└── metadata

addons (independent root)
└── invocations

webhooks (independent root)
└── deliveries

client_credentials (independent root)
```

#### Creating Test Data

Test data is created automatically when running `make cats-fuzz`:

```bash
# Full fuzzing (includes test data creation via tmi-dbtool)
make cats-fuzz

# Or seed test data separately
make cats-seed
```

The `make cats-seed` target internally calls `tmi-dbtool --import-test-data` with the CATS seed file. It:

1. Builds `tmi-dbtool` if needed
2. Starts the OAuth callback stub
3. Authenticates via OAuth as the configured user
4. Creates one of each object type via the TMI API or direct DB writes
5. Generates a JSON reference file (`test/outputs/cats/cats-test-data.json`)
6. Generates YAML reference data for CATS (`test/outputs/cats/cats-test-data.yml`)

#### CATS Reference Data Format

CATS uses the `--refData` parameter to substitute path parameters with real IDs. The YAML file uses the `all:` key for global substitution:

```yaml
# CATS Reference Data - Path-based format for parameter replacement
all:
  id: <threat_model_uuid>
  threat_model_id: <threat_model_uuid>
  threat_id: <threat_uuid>
  diagram_id: <diagram_uuid>
  document_id: <document_uuid>
  asset_id: <asset_uuid>
  note_id: <note_uuid>
  repository_id: <repository_uuid>
  webhook_id: <webhook_uuid>
  addon_id: <addon_uuid>
  client_credential_id: <credential_uuid>
  key: cats-test-key
  # Admin resource identifiers
  group_id: <group_uuid>
  internal_uuid: <user_internal_uuid>
```

For complete reference data format documentation, see [CATS Reference Data File](https://endava.github.io/cats/docs/getting-started/reference-data-file).

### Documentation

- [CATS Official Documentation](https://endava.github.io/cats/)
- [CATS Reference Data Format](https://endava.github.io/cats/docs/getting-started/reference-data-file)
- [CATS GitHub Repository](https://github.com/Endava/cats)

## Coverage Reporting

<!-- Migrated from: docs/developer/testing/coverage-reporting.md on 2025-01-24 -->

### Server Coverage

The TMI server provides comprehensive test coverage reporting with both unit and integration test coverage.

#### Quick Start

```bash
# Generate full coverage report (unit + integration + merge + reports)
make test-coverage

# Run only unit tests with coverage
make test-coverage-unit

# Run only integration tests with coverage
make test-coverage-integration

# Generate reports from existing profiles
make generate-coverage
```

#### Output Files

**Coverage Directory (`coverage/`):**
- `unit_coverage.out` - Raw unit test coverage data
- `integration_coverage.out` - Raw integration test coverage data
- `combined_coverage.out` - Merged coverage data
- `unit_coverage_detailed.txt` - Detailed unit test coverage by function
- `integration_coverage_detailed.txt` - Detailed integration test coverage
- `combined_coverage_detailed.txt` - Detailed combined coverage
- `coverage_summary.txt` - Executive summary with key metrics

**HTML Reports Directory (`coverage_html/`):**
- `unit_coverage.html` - Interactive unit test coverage report
- `integration_coverage.html` - Interactive integration test coverage report
- `combined_coverage.html` - Interactive combined coverage report

**View HTML Report:**
```bash
open coverage_html/combined_coverage.html
```

#### Coverage Goals

- **Unit Tests**: Target 80%+ coverage for core business logic
- **Integration Tests**: Target 70%+ coverage for API endpoints and workflows
- **Combined**: Target 85%+ overall coverage

#### Key Areas of Focus

High priority areas for coverage:

1. **API Handlers** - All HTTP endpoints should be tested
2. **Business Logic** - Core threat modeling functionality
3. **Authentication & Authorization** - Security-critical code
4. **Database Operations** - Data persistence and retrieval
5. **Cache Management** - Performance-critical caching logic

#### Prerequisites

- Go 1.26 or later
- Docker (for integration tests with PostgreSQL and Redis)
- `gocovmerge` tool (automatically installed if missing)

#### Test Database Configuration

Coverage integration tests use the same test infrastructure as integration tests:
- **PostgreSQL**: localhost:5433 (container: tmi-postgresql-test)
- **Redis**: localhost:6380 (container: tmi-redis-test)

These ports avoid conflicts with development databases (5432, 6379).

#### Troubleshooting

**Docker Not Available:**
```bash
# Start Docker on macOS
open -a Docker

# Verify Docker is running
docker info
```

**Database Connection Issues:**
```bash
# Clean up any existing containers
make clean-everything

# Or manually clean up
docker stop tmi-postgresql-test tmi-redis-test 2>/dev/null
docker rm tmi-postgresql-test tmi-redis-test 2>/dev/null
```

**Coverage Tool Missing:**
```bash
go install github.com/wadey/gocovmerge@latest
```

#### Advanced Usage

**Custom Coverage Profiles:**
```bash
# Test specific packages
go test -coverprofile=custom.out ./api/...

# Test with race detection
go test -race -coverprofile=race.out ./...

# Generate HTML from custom profile
go tool cover -html=custom.out -o custom.html
```

**Coverage Analysis:**
```bash
# Find functions with zero coverage
go tool cover -func=coverage/combined_coverage.out | awk '$3 == "0.0%" {print $1}'

# Show files sorted by coverage
go tool cover -func=coverage/combined_coverage.out | sort -k3 -n
```

### Web App Coverage

```bash
# Generate coverage report
pnpm run test:coverage

# View report
open coverage/index.html
```

**Coverage Configuration**: `vitest.config.ts`

```typescript
export default defineConfig({
  test: {
    coverage: {
      provider: 'v8',
      reporter: ['text', 'html'],
      exclude: [
        'node_modules/',
        'src/test-setup.ts',
        '**/*.d.ts',
        '**/*.spec.ts',
        '**/environments/**',
        'unused/**'
      ]
    }
  }
});
```

## Testing Best Practices

### 1. Test Organization

- **One test file per source file**
- **Group related tests with describe blocks**
- **Use clear, descriptive test names**
- **Follow AAA pattern**: Arrange, Act, Assert

### 2. Test Data

- **Use factories for test data**
- **Create minimal test data**
- **Clean up after tests**
- **Use predictable test users** (login hints)

### 3. Isolation

- **Tests should be independent**
- **Don't rely on test order**
- **Clean up between tests**
- **Mock external dependencies**

### 4. Assertions

- **Test one thing per test**
- **Use specific assertions**
- **Test both happy path and error cases**
- **Verify side effects**

### 5. Performance

- **Keep unit tests fast** (<1s each)
- **Use before/after hooks efficiently**
- **Parallelize tests when possible**
- **Cache test fixtures**

### 6. Maintainability

- **DRY - Don't Repeat Yourself**
- **Use helper functions**
- **Keep tests simple**
- **Update tests with code**

## Continuous Integration

### GitHub Actions

The TMI server has two CI workflows:

1. **Security & Quality** (`.github/workflows/security.yml`) - Runs on pushes and PRs to main:
   - **Lint & Static Analysis** - golangci-lint with gosec
   - **Build Verification** - Ensures the server compiles
   - **Unit Tests** - Runs `go test -v -race -short ./...`
   - **OpenAPI Validation** - JSON syntax check and vacuum linting with OWASP rules
   - **Dependency Review** - Checks for high-severity vulnerabilities on PRs

2. **CodeQL** (`.github/workflows/codeql.yml`) - Deep semantic code analysis:
   - Runs on pushes and PRs to main
   - Scheduled weekly (Sunday at midnight UTC)
   - Analyzes Go code for security vulnerabilities

**Security & Quality Workflow** (`.github/workflows/security.yml`):
```yaml
name: "Security & Quality"

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-go@v6
        with:
          go-version-file: go.mod
      - uses: golangci/golangci-lint-action@v9

  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-go@v6
        with:
          go-version-file: go.mod
      - run: go build -o bin/tmiserver ./cmd/server

  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-go@v6
        with:
          go-version-file: go.mod
      - run: go test -v -race -short ./...

  openapi-validation:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - run: jq empty api-schema/tmi-openapi.json
      - run: vacuum lint -r vacuum-ruleset.yaml api-schema/tmi-openapi.json

  dependency-review:
    runs-on: ubuntu-latest
    if: github.event_name == 'pull_request'
    steps:
      - uses: actions/checkout@v6
      - uses: actions/dependency-review-action@v4
        with:
          fail-on-severity: high
```

## Troubleshooting Tests

### Integration Tests Fail

```bash
# Clean everything and retry
make clean-everything
make test-integration

# Check container logs
docker logs tmi-postgresql-test
docker logs tmi-redis-test

# Verify ports are free
lsof -ti :5433  # PostgreSQL
lsof -ti :6380  # Redis
```

### API Tests Fail

```bash
# Check server is running
curl http://localhost:8080/

# Check authentication
curl -H "Authorization: Bearer TOKEN" http://localhost:8080/threat_models

# Run specific collection
newman run test/postman/comprehensive-test-collection.json
```

### E2E Tests Fail

```bash
# Run in headed mode to see what's happening
pnpm run test:e2e:headed

# Run with debug mode
pnpm run test:e2e:debug

# Run with Playwright UI for interactive debugging
pnpm run test:e2e:ui
```

## TMI-UX Testing Utilities

<!-- Migrated from: docs/testing/UNIT_TEST_CHECKLIST.md on 2026-01-25 -->
<!-- Migrated from: docs/testing/UNIT_TEST_PROGRESS.md on 2026-01-25 -->

TMI-UX provides standardized testing utilities in the `src/testing/` directory to make testing easier, more consistent, and more maintainable.

TMI-UX uses Vitest with promise-based async patterns (no `done()` callbacks). This section documents established patterns and utilities for service unit testing.

### Service Test Coverage

<!-- Updated from: docs/testing/UNIT_TEST_PLAN_SUMMARY.md verification on 2026-01-25 -->

| Metric | Value |
|--------|-------|
| Total Services | 72 |
| Services with Tests | 66 (91.7%) |
| Services Needing Tests | 6 (8.3%) |

**Services still requiring tests:**
1. `client-credential.service.ts` - Client credential management
2. `user-preferences.service.ts` - User preferences storage
3. `threat-model-report.service.ts` - Report generation
4. `import-orchestrator.service.ts` - Multi-step import workflow (high complexity)
5. `app-websocket-event-processor.service.ts` - WebSocket event processing
6. `ui-presenter-cursor-display.service.ts` - Cursor rendering

Unit tests have been implemented across the following categories:

**Core Services** (`src/app/core/services/`):
- Dialog direction, theme, operator, server connection
- Addon, administrator, quota, webhook management
- Collaboration session and DFD collaboration state

**TM Services** (`src/app/pages/tm/services/`):
- Authorization checking and role management
- Import utilities: ID translation, field filtering, reference rewriting
- Provider adapters and authorization preparation

**DFD Application Services** (`src/app/pages/dfd/application/services/`):
- Diagram loading, state management, history (undo/redo)
- Export and SVG optimization
- Operation state management and broadcasting
- Event handling and rejection recovery

**DFD Presentation Services** (`src/app/pages/dfd/presentation/services/`):
- Tooltip content and positioning
- Presenter coordination with WebSocket
- Cursor tracking and selection broadcasting

**Shared Services** (`src/app/shared/services/`):
- Notification with spam prevention
- Form validation with multiple validators
- Framework JSON loading
- Cell data extraction from X6 and threat models

**I18N Services** (`src/app/i18n/`):
- Language switching and direction management
- Translation file loading via HTTP

### Key Testing Patterns

#### Mock Setup
- Use typed mocks with `ReturnType<typeof vi.fn>`
- Cast to service types with `as unknown as Type`
- For properties (not methods), include them directly in mock object

```typescript
let mockAuthService: {
  userEmail: string;
  isAuthenticated: ReturnType<typeof vi.fn>;
};

beforeEach(() => {
  mockAuthService = {
    userEmail: 'test@example.com',  // property, not vi.fn()
    isAuthenticated: vi.fn().mockReturnValue(true)
  };
});
```

#### Timer Testing
- `vi.useFakeTimers()` in beforeEach
- `vi.useRealTimers()` in afterEach
- `vi.advanceTimersByTimeAsync(1)` to trigger scheduled operations
- **Avoid** `vi.runAllTimersAsync()` (causes infinite loops with intervals)

### Known Issues and Solutions

| Issue | Problem | Solution |
|-------|---------|----------|
| Timer Infinite Loops | `vi.runAllTimersAsync()` causes infinite recursion | Use `vi.advanceTimersByTimeAsync(milliseconds)` |
| Mock Property Access | Services accessing properties not methods | Include properties directly in mock object |
| Event Handler Types | ESLint complains about `Function` type | Use explicit signature: `(event: EventType) => void` |

### DFD Service Mock Factories

Shared mock factories in `src/app/pages/dfd/application/services/test-helpers/mock-services.ts`:

- LoggerService, AppStateService, AppHistoryService
- AppOperationStateManager, AppDiagramService
- InfraNodeConfigurationService, InfraX6GraphAdapter
- Graph (with batchUpdate), DfdCollaborationService
- InfraDfdWebsocketAdapter, AppDiagramResyncService

## Next Steps

- [[Contributing]] -- Learn the contribution workflow
- [[Getting-Started-with-Development]] -- Set up your development environment
- [[API-Integration]] -- Learn API patterns

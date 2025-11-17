# CLAUDE.md - AI Assistant Guide for proxy-to-gemini

**Last Updated:** 2025-11-17
**Target Audience:** AI coding assistants (Claude, GitHub Copilot, etc.)

---

## Quick Reference

**Project Type:** Go HTTP proxy server
**Primary Language:** Go 1.21+
**Architecture:** Stateless REST API proxy
**Status:** Maintenance mode (see UPDATES.md)
**Build Tool:** Docker + Makefile
**Testing:** `go test ./...`
**Entry Point:** `cmd/proxy-to-gemini/main.go`

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Codebase Structure](#codebase-structure)
3. [Architecture & Design Patterns](#architecture--design-patterns)
4. [Development Workflows](#development-workflows)
5. [Key Conventions](#key-conventions)
6. [Testing Strategy](#testing-strategy)
7. [Common Tasks](#common-tasks)
8. [Troubleshooting](#troubleshooting)
9. [Important Context](#important-context)

---

## Project Overview

### What This Project Does

proxy-to-gemini is an HTTP proxy server that translates API requests from OpenAI and Ollama formats into Google Gemini API calls. It enables developers to use existing OpenAI/Ollama client libraries to access Gemini models without code changes.

**Request Flow:**
```
OpenAI Client → proxy-to-gemini → Gemini API
                (port 5555)
```

### Why It Exists

Originally created to help developers test Gemini models with familiar APIs. Now in **maintenance mode** since Gemini officially supports OpenAI API compatibility. Still relevant for Ollama protocol support.

### Key Technologies

- **Go 1.21+** - Primary language
- **Gorilla Mux** - HTTP routing
- **Google Generative AI Go SDK** - Gemini API client
- **Docker** - Containerization (Alpine-based)
- **GitHub Actions** - CI/CD

---

## Codebase Structure

### Directory Layout

```
proxy-to-gemini/
├── cmd/proxy-to-gemini/    # Application entry point
│   └── main.go             # HTTP server setup, routing, flags (75 lines)
│
├── openai/                 # OpenAI API compatibility layer
│   ├── openai.go           # Request/response data structures (107 lines)
│   ├── chat.go             # Chat completions handler (154 lines)
│   ├── chat_test.go        # Unit tests (131 lines)
│   ├── embeddings.go       # Embeddings handler (73 lines)
│   └── streaming.go        # SSE streaming support (47 lines)
│
├── ollama/                 # Ollama API compatibility layer
│   └── ollama.go           # Generate & embed handlers (186 lines)
│
├── internal/               # Shared utilities
│   └── internal.go         # Error handling utilities (29 lines)
│
├── docs/                   # User documentation
│   └── quickstart.md       # Python client setup guide
│
├── .github/workflows/      # CI/CD configuration
│   └── go.yml              # GitHub Actions workflow
│
├── Dockerfile              # Multi-stage Docker build
├── Makefile                # Build automation
├── go.mod                  # Go module definition
├── go.sum                  # Dependency checksums
├── README.md               # User-facing documentation
├── CONTRIBUTING.md         # Contribution guidelines
├── LICENSE                 # Apache 2.0
├── UPDATES.md              # Project status report
└── CLAUDE.md               # This file
```

### File Responsibilities

#### `cmd/proxy-to-gemini/main.go`
- **Purpose:** Application entry point
- **Responsibilities:**
  - Parse CLI flags (`-listen`, `-api`)
  - Load `GEMINI_API_KEY` from environment
  - Initialize Gemini client
  - Set up HTTP routes with Gorilla Mux
  - Start HTTP server
- **Key Functions:**
  - `main()` - Entry point
  - `indexHandler()` - Root endpoint showing status

#### `openai/openai.go`
- **Purpose:** Data structure definitions
- **Responsibilities:**
  - Define OpenAI-compatible request/response types
  - Match OpenAI API specification structures
- **Key Types:**
  - `ChatCompletionRequest` - Chat request format
  - `ChatCompletionResponse` - Chat response format
  - `ChatMessage` - Message structure
  - `EmbeddingRequest` - Embedding request format
  - `EmbeddingResponse` - Embedding response format

#### `openai/chat.go`
- **Purpose:** Chat completions endpoint handler
- **Responsibilities:**
  - Handle `/v1/chat/completions` endpoint
  - Parse OpenAI-formatted requests
  - Transform to Gemini API calls
  - Convert Gemini responses to OpenAI format
  - Route to streaming handler if requested
- **Key Functions:**
  - `ChatCompletionsHandler()` - Main HTTP handler
  - `toOpenAIResponse()` - Gemini → OpenAI response transformer
  - `toGeminiFinishReason()` - Finish reason mapper
- **Important Notes:**
  - Lines 69-73: Contains hack for stripping last message role (SDK limitation)
  - System messages are handled separately in `model.SystemInstruction`

#### `openai/streaming.go`
- **Purpose:** Server-Sent Events streaming
- **Responsibilities:**
  - Stream chat completions in chunks
  - Format as SSE events (`data: {...}\n\n`)
  - Send `[DONE]` marker at end
- **Key Functions:**
  - `streamingChatCompletionsHandler()` - SSE streaming handler

#### `openai/embeddings.go`
- **Purpose:** Embeddings endpoint handler
- **Responsibilities:**
  - Handle `/v1/embeddings` endpoint
  - Support single and batch embedding requests
  - Transform to/from Gemini embedding format
- **Key Functions:**
  - `EmbeddingsHandler()` - Main HTTP handler

#### `openai/chat_test.go`
- **Purpose:** Unit tests for response transformation
- **Responsibilities:**
  - Test Gemini → OpenAI conversion
  - Cover edge cases (no parts, multiple candidates)
  - Test finish reason mapping
- **Test Strategy:** Table-driven tests with `reflect.DeepEqual`

#### `ollama/ollama.go`
- **Purpose:** Complete Ollama API implementation
- **Responsibilities:**
  - Handle `/api/generate` endpoint
  - Handle `/api/embed` endpoint
  - Transform Ollama format to/from Gemini
- **Key Functions:**
  - `RegisterHandlers()` - Route registration
  - `generateHandler()` - Text generation
  - `embedHandler()` - Embeddings
- **Key Types:**
  - `GenerateRequest` - Ollama generate request
  - `GenerateResponse` - Ollama generate response
  - `EmbedRequest` - Ollama embed request
  - `EmbedResponse` - Ollama embed response
  - `Options` - Ollama model parameters

#### `internal/internal.go`
- **Purpose:** Shared utilities
- **Responsibilities:**
  - Centralized error handling
  - HTTP error response formatting
- **Key Functions:**
  - `ErrorHandler()` - Consistent error responses

---

## Architecture & Design Patterns

### Architectural Style

**Pattern:** Protocol Adapter / Translator
**Type:** Stateless HTTP proxy
**Scalability:** Horizontally scalable (no shared state)

### Request Flow Diagram

```
┌─────────────┐
│   Client    │
│ (OpenAI SDK)│
└──────┬──────┘
       │ HTTP POST /v1/chat/completions
       ▼
┌─────────────────────────────────┐
│   proxy-to-gemini (port 5555)   │
│  ┌───────────────────────────┐  │
│  │  Gorilla Mux Router       │  │
│  └───────────┬───────────────┘  │
│              ▼                   │
│  ┌───────────────────────────┐  │
│  │  openai.ChatCompletions   │  │
│  │  Handler                  │  │
│  └───────────┬───────────────┘  │
│              ▼                   │
│  ┌───────────────────────────┐  │
│  │  Transform Request        │  │
│  │  OpenAI → Gemini          │  │
│  └───────────┬───────────────┘  │
└──────────────┼──────────────────┘
               ▼
      ┌─────────────────┐
      │  Gemini API     │
      │  (ai.google.dev)│
      └─────────┬───────┘
                ▼
      ┌─────────────────┐
      │  Response       │
      │  Gemini → OpenAI│
      └─────────┬───────┘
                ▼
      ┌─────────────────┐
      │  Client         │
      └─────────────────┘
```

### Design Patterns Used

1. **Adapter Pattern**
   - Adapts OpenAI/Ollama APIs to Gemini API
   - Located in: `openai/` and `ollama/` packages

2. **Strategy Pattern**
   - Different handlers for different protocols
   - Selected via `-api` flag at startup

3. **Handler Pattern**
   - HTTP handlers with signature: `func(w http.ResponseWriter, r *http.Request)`
   - Registered with Gorilla Mux

4. **Builder Pattern**
   - `strings.Builder` for efficient string concatenation
   - Used in response construction

### Data Flow

#### Chat Completion (Non-Streaming)

```
1. HTTP POST → ChatCompletionsHandler()
2. Read & parse JSON body → ChatCompletionRequest
3. Create Gemini model with config
4. Build chat history from messages
5. Extract last message as prompt
6. Call chat.SendMessage(ctx, lastPart)
7. Transform response → toOpenAIResponse()
8. JSON encode & write response
```

#### Chat Completion (Streaming)

```
1. HTTP POST with "stream": true
2. Detect stream flag in handler
3. Route to streamingChatCompletionsHandler()
4. Call chat.SendMessageStream(ctx, lastPart)
5. For each chunk:
   - Transform to OpenAI format
   - Write as SSE: "data: {...}\n\n"
6. Write final marker: "data: [DONE]\n\n"
```

### Error Handling Strategy

- **Centralized:** All errors go through `internal.ErrorHandler()`
- **HTTP Status Codes:**
  - 400: Bad request / parse errors
  - 405: Method not allowed
  - 500: Internal errors / Gemini API failures
- **Logging:** All errors logged with `log.Printf()`
- **Response Format:** Plain text error messages

### State Management

**Stateless Design:**
- No session storage
- No request caching
- Each request is independent
- Gemini client reused across requests (connection pooling)

**Global State:**
- `apikey` - Loaded from environment at startup
- `hostport` - CLI flag, default `:5555`
- `api` - CLI flag, default `openai`
- Gemini client - Created once in `main()`

---

## Development Workflows

### Initial Setup

```bash
# Clone repository
git clone https://github.com/google-gemini/proxy-to-gemini.git
cd proxy-to-gemini

# Set API key
export GEMINI_API_KEY=your_api_key_here

# Option 1: Run with Docker (recommended)
docker build -t proxy-to-gemini .
docker run -p 5555:5555 -e GEMINI_API_KEY=$GEMINI_API_KEY proxy-to-gemini

# Option 2: Run with Go
go run cmd/proxy-to-gemini/main.go

# Option 3: Build binary
go build -o proxy ./cmd/proxy-to-gemini
./proxy -listen :5555 -api openai
```

### Development Cycle

```bash
# 1. Make code changes in your editor

# 2. Format code
go fmt ./...

# 3. Run tests
go test ./...

# 4. Build
go build ./...

# 5. Test locally
go run cmd/proxy-to-gemini/main.go -listen :5555

# 6. Test with curl
curl http://localhost:5555/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "gemini-1.5-pro", "messages": [{"role": "user", "content": "test"}]}'
```

### Docker Workflow

```bash
# Build image
make build
# OR
docker build -t googlegemini/proxy-to-gemini .

# Run image
make run
# OR
docker run -p 5555:5555 -e GEMINI_API_KEY=$GEMINI_API_KEY googlegemini/proxy-to-gemini

# Publish (requires Docker Hub access)
make publish
```

### Git Workflow

```bash
# Create feature branch
git checkout -b feature/your-feature

# Make changes and commit
git add .
git commit -m "Brief description of changes"

# Push to GitHub
git push origin feature/your-feature

# Open PR on GitHub
```

### CI/CD Pipeline

**Trigger:** Push or PR to `main` branch

**Steps:**
1. Checkout code
2. Set up Go 1.22
3. Build: `go build -v ./...`
4. Test: `go test -v ./...`

**Badge:** Shows build status in README

---

## Key Conventions

### Code Style

#### General Go Conventions
- **Formatting:** Use `go fmt` (enforced)
- **Naming:**
  - Exported: `ChatCompletionsHandler` (PascalCase)
  - Unexported: `toOpenAIResponse` (camelCase)
  - Acronyms: `API`, `HTTP`, `URL` (all caps when exported)
- **Error Handling:**
  - Always check errors immediately
  - Use `internal.ErrorHandler()` for HTTP errors
  - Log errors with context
- **Context:** Always use `r.Context()` for Gemini API calls

#### Package Organization
- **cmd/**: Executable entry points only
- **openai/**: OpenAI-specific code only
- **ollama/**: Ollama-specific code only
- **internal/**: Shared utilities (not importable by external projects)

#### Handler Pattern
```go
func (h *handlers) SomeHandler(w http.ResponseWriter, r *http.Request) {
    // 1. Read & validate request
    body, err := io.ReadAll(r.Body)
    if err != nil {
        internal.ErrorHandler(w, r, http.StatusInternalServerError, "error: %v", err)
        return
    }
    defer r.Body.Close()

    // 2. Parse JSON
    var req SomeRequest
    if err := json.Unmarshal(body, &req); err != nil {
        internal.ErrorHandler(w, r, http.StatusBadRequest, "parse error: %v", err)
        return
    }

    // 3. Call Gemini API
    resp, err := h.client.SomeMethod(r.Context(), ...)
    if err != nil {
        internal.ErrorHandler(w, r, http.StatusInternalServerError, "API error: %v", err)
        return
    }

    // 4. Transform & respond
    result := transformResponse(resp)
    json.NewEncoder(w).Encode(result)
}
```

### Naming Conventions

#### Variables
- `req` - Request object
- `resp` - Response object
- `gresp` - Gemini response
- `w` - http.ResponseWriter
- `r` - *http.Request
- `ctx` - context.Context
- `err` - error

#### Functions
- Handlers: `*Handler` suffix (e.g., `ChatCompletionsHandler`)
- Transformers: `to*` prefix (e.g., `toOpenAIResponse`)
- Registers: `Register*` prefix (e.g., `RegisterHandlers`)

#### Types
- Request types: `*Request` suffix
- Response types: `*Response` suffix
- Options/config: `*Options` or `*Config` suffix

### Error Messages

```go
// Good: Contextual error messages
internal.ErrorHandler(w, r, 500, "failed to generate content: %v", err)

// Bad: Generic error messages
internal.ErrorHandler(w, r, 500, "error")
```

### Logging

```go
// Startup/shutdown
log.Printf("Starting server on %v", hostport)

// Errors (with context)
log.Printf("failed to process content part; type = %v", reflect.TypeOf(p))

// Not logged: Successful requests (too verbose)
```

### Testing

```go
// Table-driven tests
func TestToOpenAIResponse(t *testing.T) {
    tests := []struct {
        name string
        input *genai.GenerateContentResponse
        want ChatCompletionResponse
    }{
        {
            name: "basic response",
            input: &genai.GenerateContentResponse{...},
            want: ChatCompletionResponse{...},
        },
        // ... more cases
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            got := toOpenAIResponse(tt.input, "chat.completion", "gemini-1.5-pro")
            if !reflect.DeepEqual(got, tt.want) {
                t.Errorf("got %+v, want %+v", got, tt.want)
            }
        })
    }
}
```

### Configuration

- **API Key:** MUST be in `GEMINI_API_KEY` environment variable
- **Port:** Default `:5555`, configurable via `-listen` flag
- **Protocol:** Default `openai`, switch with `-api ollama`
- **No config files:** All configuration via flags/env vars

---

## Testing Strategy

### Current Test Coverage

- ✅ **openai/chat_test.go** - Response transformation tests
- ❌ No tests for: streaming, embeddings, ollama, main
- **Coverage:** ~18% (1 of 8 source files tested)

### Running Tests

```bash
# All tests
go test ./...

# Specific package
go test ./openai

# Verbose output
go test -v ./...

# With coverage
go test -cover ./...

# Coverage report
go test -coverprofile=coverage.out ./...
go tool cover -html=coverage.out
```

### Test Requirements

**Unit Tests Should:**
- Use table-driven test pattern
- Test edge cases (empty inputs, nil values)
- Use `t.Run()` for subtests
- Use `reflect.DeepEqual` for struct comparison
- Not require network access
- Not require Gemini API key

**When Adding Tests:**
- Place in same package as code being tested
- Name: `<file>_test.go` (e.g., `chat.go` → `chat_test.go`)
- Test function: `Test<FunctionName>` (e.g., `TestChatCompletionsHandler`)

### Manual Testing

```bash
# Health check
curl http://localhost:5555/healthz

# OpenAI chat (non-streaming)
curl http://localhost:5555/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "gemini-1.5-pro", "messages": [{"role": "user", "content": "Hello"}]}'

# OpenAI chat (streaming)
curl http://localhost:5555/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "gemini-1.5-pro", "messages": [{"role": "user", "content": "Hello"}], "stream": true}'

# OpenAI embeddings
curl http://localhost:5555/v1/embeddings \
  -H "Content-Type: application/json" \
  -d '{"model": "text-embedding-004", "input": ["hello"]}'

# Ollama generate (requires -api=ollama)
curl http://localhost:5555/api/generate \
  -H "Content-Type: application/json" \
  -d '{"model": "gemini-1.5-pro", "prompt": "Hello"}'

# Ollama embed
curl http://localhost:5555/api/embed \
  -H "Content-Type: application/json" \
  -d '{"model": "text-embedding-004", "input": ["hello"]}'
```

---

## Common Tasks

### Adding a New OpenAI Endpoint

1. **Define data structures** in `openai/openai.go`:
   ```go
   type NewFeatureRequest struct {
       Model string `json:"model"`
       // ... fields
   }

   type NewFeatureResponse struct {
       // ... fields
   }
   ```

2. **Create handler** in new file `openai/newfeature.go`:
   ```go
   func (h *handlers) NewFeatureHandler(w http.ResponseWriter, r *http.Request) {
       // Implementation
   }
   ```

3. **Register route** in `openai/openai.go` `RegisterHandlers()`:
   ```go
   r.HandleFunc("/v1/newfeature", h.NewFeatureHandler)
   ```

4. **Add tests** in `openai/newfeature_test.go`

5. **Update README.md** with examples and limitations

### Adding a New Ollama Endpoint

1. **Add handler** to `ollama/ollama.go`:
   ```go
   func (h *handlers) newFeatureHandler(w http.ResponseWriter, r *http.Request) {
       // Implementation
   }
   ```

2. **Register route** in `RegisterHandlers()`:
   ```go
   r.HandleFunc("/api/newfeature", h.newFeatureHandler)
   ```

3. **Add request/response types** at bottom of `ollama/ollama.go`

4. **Update README.md**

### Adding Parameter Support

**Example: Adding `frequency_penalty` to OpenAI chat**

1. **Add field** to `ChatCompletionRequest` in `openai/openai.go`:
   ```go
   FrequencyPenalty *float32 `json:"frequency_penalty,omitempty"`
   ```

2. **Map to Gemini config** in `openai/chat.go`:
   ```go
   model.GenerationConfig = genai.GenerationConfig{
       // ... existing fields
       FrequencyPenalty: chatReq.FrequencyPenalty, // If Gemini supports it
   }
   ```

3. **Document limitation** in README if not supported by Gemini

### Updating Dependencies

```bash
# Update specific dependency
go get -u github.com/google/generative-ai-go@latest

# Update all dependencies
go get -u ./...

# Tidy up
go mod tidy

# Verify
go mod verify
```

### Debugging

```bash
# Run with race detector
go run -race cmd/proxy-to-gemini/main.go

# Build with debug symbols
go build -gcflags="all=-N -l" ./cmd/proxy-to-gemini

# Use delve debugger
dlv debug ./cmd/proxy-to-gemini

# Add debug logging
log.Printf("DEBUG: request = %+v", req)
```

### Releasing a New Version

1. **Update version** (if versioned) in relevant files
2. **Update CHANGELOG.md** (if exists)
3. **Tag release:**
   ```bash
   git tag -a v1.0.0 -m "Release v1.0.0"
   git push origin v1.0.0
   ```
4. **Build and push Docker image:**
   ```bash
   make build
   make publish
   ```
5. **Create GitHub release** with changelog

---

## Troubleshooting

### Common Issues

#### Issue: `GEMINI_API_KEY environment variable not set`
**Cause:** API key not in environment
**Solution:**
```bash
export GEMINI_API_KEY=your_key_here
```

#### Issue: Tests fail with DNS lookup errors
**Cause:** Sandboxed environment / network restrictions
**Solution:**
- Tests require network access to download dependencies
- Run in normal environment with internet access
- CI pipeline has network access and should pass

#### Issue: `method not allowed`
**Cause:** Wrong HTTP method (e.g., GET instead of POST)
**Solution:** Use POST for all endpoints except `/healthz` and `/`

#### Issue: `failed to generate content`
**Cause:** Gemini API error (invalid key, rate limit, model not found)
**Solution:**
- Check API key validity
- Verify model name is correct (e.g., `gemini-1.5-pro`)
- Check Gemini API status

#### Issue: Streaming not working
**Cause:** Only supported for OpenAI chat, not Ollama
**Solution:**
- Use `-api openai` mode
- Ensure `"stream": true` in request
- Check client supports SSE

#### Issue: Docker image build fails
**Cause:** Network issues or dependency download failures
**Solution:**
```bash
# Clear Docker cache and rebuild
docker build --no-cache -t proxy-to-gemini .
```

### Debug Checklist

When investigating issues:

1. ✅ Check API key is set: `echo $GEMINI_API_KEY`
2. ✅ Verify server is running: `curl http://localhost:5555/healthz`
3. ✅ Check request format matches examples in README
4. ✅ Look at server logs for error messages
5. ✅ Test with curl before using client library
6. ✅ Verify model name is valid Gemini model
7. ✅ Check Gemini API quota and limits

---

## Important Context

### Project Status

**⚠️ MAINTENANCE MODE**

Gemini now officially supports OpenAI API compatibility. This proxy is:
- ✅ Still maintained for bug fixes
- ✅ Still useful for Ollama protocol
- ❌ Not actively adding new features (OpenAI side)
- ❌ Not the recommended approach for OpenAI compatibility

See: [Official Gemini OpenAI Support Blog Post](https://developers.googleblog.com/en/gemini-is-now-accessible-from-the-openai-library/)

### Known Limitations

**Critical Technical Debt:**
- **chat.go:69-73** - Role stripping hack due to SDK limitations
  - Last message role is lost in conversion
  - SDK doesn't allow flexible content list passing
  - TODO comment indicates need for SDK fix

**Missing Features:**
- Tool/function calling (marked WIP in README)
- Image support (Gemini supports, not implemented here)
- Response format control
- Ollama streaming (OpenAI streaming works)
- Many OpenAI endpoints (assistants, files, etc.)

### Dependencies to Watch

**Security-Critical:**
- `golang.org/x/crypto` - Recently updated to 0.31.0
- Monitor for updates from dependabot

**Functional-Critical:**
- `github.com/google/generative-ai-go` - Gemini SDK, watch for:
  - Function calling support
  - SDK API changes that could remove role hack
  - New model support

### When to Add Features

**DO add features for:**
- ✅ Bug fixes
- ✅ Security updates
- ✅ Ollama-specific improvements (streaming, etc.)
- ✅ Test coverage improvements

**DON'T add features for:**
- ❌ New OpenAI endpoints (use official Gemini OpenAI support)
- ❌ Complex OpenAI features already supported officially
- ❌ Breaking API changes

### Contributing Guidelines

1. **Read CONTRIBUTING.md** - Google CLA required
2. **Check existing issues** - Don't duplicate work
3. **Ask first** - Open issue before major features
4. **Tests required** - Add tests for new code
5. **Format code** - Run `go fmt`
6. **Update docs** - README, CLAUDE.md, UPDATES.md as needed

### Useful Resources

- **Gemini API Docs:** https://ai.google.dev/gemini-api/docs
- **OpenAI API Spec:** https://platform.openai.com/docs/api-reference
- **Ollama API Spec:** https://github.com/ollama/ollama/blob/main/docs/api.md
- **Gemini Go SDK:** https://pkg.go.dev/github.com/google/generative-ai-go
- **Gorilla Mux Docs:** https://github.com/gorilla/mux

### Quick Command Reference

```bash
# Development
go run cmd/proxy-to-gemini/main.go              # Run
go test ./...                                    # Test
go fmt ./...                                     # Format
go build ./...                                   # Build

# Docker
docker build -t proxy-to-gemini .               # Build image
docker run -p 5555:5555 -e GEMINI_API_KEY=$GEMINI_API_KEY proxy-to-gemini  # Run

# Testing
curl http://localhost:5555/healthz             # Health check
curl -X POST http://localhost:5555/v1/chat/completions -H "Content-Type: application/json" -d '{...}'  # Test

# Maintenance
go get -u ./...                                 # Update deps
go mod tidy                                     # Clean deps
go mod verify                                   # Verify deps
```

---

## For AI Assistants: Best Practices

When working on this codebase:

1. **Always read UPDATES.md first** to understand current project status
2. **Check project status** before proposing major new features (maintenance mode)
3. **Maintain existing patterns** - Don't introduce new frameworks
4. **Test your changes** - At minimum, ensure `go build ./...` succeeds
5. **Update documentation** - Keep README, CLAUDE.md, UPDATES.md in sync
6. **Follow Go conventions** - Use `go fmt`, proper error handling, clear naming
7. **Keep it simple** - This is a small, focused project; don't over-engineer
8. **Security first** - Never log API keys, validate inputs, handle errors properly

### When Asked to Make Changes

**Before coding:**
- ✅ Understand if change aligns with maintenance mode status
- ✅ Check if feature already exists in official Gemini OpenAI support
- ✅ Read relevant source files completely
- ✅ Identify all files that need changes

**While coding:**
- ✅ Follow existing patterns and conventions
- ✅ Add appropriate error handling
- ✅ Update tests if they exist
- ✅ Keep changes minimal and focused

**After coding:**
- ✅ Run `go fmt ./...`
- ✅ Verify `go build ./...` succeeds
- ✅ Test with `go test ./...` if possible
- ✅ Update README.md if user-facing changes
- ✅ Update CLAUDE.md if architecture/workflow changes

---

**End of CLAUDE.md**

*This guide is maintained alongside the codebase. If you find inaccuracies or have suggestions, please update this file or open an issue.*

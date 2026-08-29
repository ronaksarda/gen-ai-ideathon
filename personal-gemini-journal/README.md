# Private Journal — Zero-Knowledge Encrypted AI Reflection Assistant

A private, client-side encrypted personal journaling and decision-review application powered by Google Gemini and Firebase. Built with end-to-end Zero-Knowledge AES-256 encryption, automatic credential sanitization, prompt-injection defense, and a distraction-free dark/light obsidian workspace.

---

## Key Features

- **Zero-Knowledge Client-Side Encryption (AES-GCM-256)**:
  - Transcripts are encrypted and decrypted directly in your browser using the Web Crypto API (`crypto.subtle`) via PBKDF2 (100,000 iterations, SHA-256).
  - Your passphrase and unencrypted transcripts never leave your device.
- **Supportive & Grounded AI Companion**:
  - Powered by Google Gemini 2.0 / 1.5 Flash.
  - Concise, human-level conversation (1–2 sentences, no lectures, no bloated buzzwords) to help you think through decisions, blockers, and priorities.
- **Multi-Model Auto-Rotation & Fallback**:
  - Resilient API caller that dynamically failovers across candidate models (`gemini-2.0-flash-exp`, `gemini-1.5-flash-latest`, `gemini-1.5-flash`, `gemini-2.5-flash`).
  - Graceful offline fallbacks ensure notes can always be saved even during upstream rate limits.
- **Trend & Pattern Review**:
  - Compares your current reflection with past notes to identify recurring themes, shifted priorities, and open questions.
- **Automatic Credential Scrubbing (Pre-flight Sanitization)**:
  - Real-time client-side regex detection and server-side scrubbing for Google API keys, GitHub tokens, AWS keys, JWTs, and private keys before messages reach Gemini.
- **Prompt Injection Defense**:
  - Strict XML tag sandboxing (`<journal_transcript>`, `<historical_entries>`, `<current_draft>`) with security directives commanding the model to treat all bracketed content as raw passive text.
- **Zero State Bleed Between Accounts**:
  - Total in-memory and DOM cleanup on Google sign-out or account switching.
- **Interactive Obsidian Workspace**:
  - 60fps canvas particle repulsion matrix backdrop.
  - Light & Dark mode with instant theme toggle switch.
  - Fluid mobile-friendly dashboard with quick thought starters and metrics overview.

---

## Tech Stack

| Layer | Technology | Details |
|---|---|---|
| **Backend Runtime** | Node.js 18+ / Express 4 | Secure API proxy, token verification, and model orchestration |
| **AI Model** | Google Gemini API | `@google/generative-ai` with multi-model fallback array |
| **Authentication** | Firebase Auth | Google OAuth 2.0 with Bearer token validation |
| **Database** | Google Cloud Firestore | Per-user encrypted journal storage (`users/{userId}/journals`) |
| **Cryptography** | Web Crypto API | Client-side AES-GCM-256, PBKDF2 (100k iterations, SHA-256) |
| **Styling & UI** | Tailwind CSS + Vanilla CSS | Dark Obsidian / Light Slate themes, Glassmorphism, Google Inter & JetBrains Mono |
| **Containerization** | Docker | Minimal Node.js 18 alpine image |

---

## Prerequisites

Before running the application locally, ensure you have:

- **Node.js**: v18.0.0 or higher ([Download Node.js](https://nodejs.org/))
- **npm**: v9.0.0 or higher
- **Google Cloud / Firebase Project**:
  - Firebase Authentication enabled with **Google Sign-In**.
  - Cloud Firestore enabled in production or test mode.
  - A valid **Gemini API Key** from [Google AI Studio](https://aistudio.google.com/).

---

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/personal-gemini-journal.git
cd personal-gemini-journal
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Copy `.env.example` to `.env`:

```bash
cp .env.example .env
```

Populate the `.env` file with your configuration:

```ini
# Google Cloud / Firebase Web Credentials
GCP_API_KEY=AIzaSy...
GCP_PROJECT_ID=your-gcp-project-id
FIREBASE_MESSAGING_SENDER_ID=627489802955
FIREBASE_APP_ID=1:627489802955:web:488201bf66791b7c6a694e

# Google Gemini API Key
GEMINI_API_KEY=AQ.Ab8RN...

# Server Port
PORT=8080
```

> **Note**: For local Firebase Admin authentication, ensure your Google Cloud project is authenticated via `gcloud auth application-default login` or set `GOOGLE_APPLICATION_CREDENTIALS=/path/to/serviceAccountKey.json`.

### 4. Start the Application

```bash
npm start
```

Open [http://localhost:8080](http://localhost:8080) in your web browser.

---

## Project Structure

```
personal-gemini-journal/
├── public/
│   └── index.html           # Single-page client UI (Auth, Canvas, Chat, Trends, AES-256)
├── server.js                # Express backend proxy (Auth middleware, Gemini SDK, Firestore)
├── firestore.rules          # Firestore security rules enforcing user data isolation
├── Dockerfile               # Production Docker container definition
├── package.json             # Dependencies and scripts
├── .env.example             # Environment variable template
├── .gitignore               # Security exclusions (.env, serviceAccountKey, node_modules)
└── README.md                # Project documentation
```

---

## Security Architecture

```
                                  [ BROWSER CLIENT ]
  +---------------------------------------------------------------------------------+
  | 1. User Types Message                                                          |
  | 2. Preflight Regex Sanitizer -> Scrubs API keys / secrets                       |
  | 3. Local WebCrypto (AES-GCM-256) -> Encrypts transcript with local passphrase    |
  | 4. Passes Auth Bearer Token to Express backend                                  |
  +---------------------------------------------------------------------------------+
                                         |
                                         | (HTTPS + Bearer ID Token)
                                         v
                            [ EXPRESS BACKEND PROXY ]
  +---------------------------------------------------------------------------------+
  | 1. verifyFirebaseToken Middleware -> Validates Firebase ID Token with Admin SDK |
  | 2. Sanitizes input payload (Server Regex Defense)                               |
  | 3. Wraps prompt with Injection Defense Directives & XML Tags                     |
  | 4. Dispatches to Gemini (with Multi-Model Quota Fallback)                       |
  | 5. Stores Encrypted Ciphertext + Plaintext Summary in Firestore                 |
  +---------------------------------------------------------------------------------+
                    /                                           \
                   v                                             v
        [ Google Gemini API ]                         [ Cloud Firestore ]
    (Answers & Summarizes sanitized text)         (Persists encrypted ciphertexts)
```

### Encryption Details
- **Derivation Algorithm**: PBKDF2 (`iterations: 100000`, `hash: SHA-256`, `salt: 16 random bytes`).
- **Cipher**: AES-GCM 256-bit with a 12-byte cryptographically secure initialization vector (IV).
- **Zero-Knowledge Guarantee**: The server and database only ever receive `encryptedTranscript`, `iv`, `salt`, and an AI-generated non-sensitive high-level summary.

---

## API Endpoints

All endpoints except `GET /api/config` require `Authorization: Bearer <Firebase_ID_Token>`.

### 1. `GET /api/config`
Serves client-safe Firebase configuration dynamically from server environment variables without exposing backend secrets.

### 2. `POST /api/chat`
Dispatches chat conversation turns to Google Gemini.
- **Request Body**:
  ```json
  {
    "messages": [
      { "role": "user", "content": "I am deciding between PostgreSQL and MongoDB." }
    ]
  }
  ```
- **Response**:
  ```json
  {
    "reply": "If your data structure is relational with strict schemas, PostgreSQL is great. What data model fits your project best?",
    "sentinelTriggered": false,
    "redactedCount": 0
  }
  ```

### 3. `POST /api/summarize`
Generates a 1-sentence summary, actionable takeaways, and tags for the reflection.
- **Request Body**: `{ "transcript": "USER: ... \nASSISTANT: ..." }`
- **Response**:
  ```json
  {
    "summary": "Discussed database selection tradeoffs between SQL and NoSQL.",
    "actionableTakeaways": ["Review data schema relationships", "Benchmark read/write loads"],
    "moodTags": ["decisions", "architecture"]
  }
  ```

### 4. `POST /api/socratic-audit` (alias `/api/audit`)
Reviews the current reflection draft against recent entries stored in Firestore.
- **Request Body**: `{ "currentDraft": "Thinking about switching frameworks..." }`
- **Response**:
  ```json
  {
    "audit": {
      "cognitiveDriftDetected": false,
      "driftAnalysis": "Notes show consistent focus on architectural stability.",
      "conflictingPriorities": [],
      "socraticQuestions": ["What is your main priority for tomorrow?"]
    }
  }
  ```

### 5. `POST /api/journals` & `GET /api/journals`
Saves and retrieves encrypted journal records in Firestore under `users/{userId}/journals`.

---

## Docker Deployment

Build and run using Docker:

```bash
# 1. Build the Docker image
docker build -t private-gemini-journal .

# 2. Run the container with environment variables
docker run -d -p 8080:8080 \
  --name private-journal \
  --env-file .env \
  private-gemini-journal
```

---

## Troubleshooting

### 1. 429 Quota Exceeded on Gemini
- **Issue**: Google AI free tier limits reached.
- **Resolution**: The server automatically attempts fallback through `gemini-2.0-flash-exp`, `gemini-1.5-flash-latest`, and `gemini-1.5-flash`. If all API quotas are exhausted, the app operates in offline mode so you can continue to write and save encrypted notes without disruption.

### 2. Google Profile Avatar Not Loading (403 Forbidden)
- **Issue**: Google CDN (`lh3.googleusercontent.com`) blocks avatar requests due to referrer policies.
- **Resolution**: Fixed via `referrerpolicy="no-referrer"` with an automatic dynamic identicon fallback.

### 3. Data Bleed When Switching Google Accounts
- **Issue**: Cached entries from a previous session appearing in another account.
- **Resolution**: `window.resetUserState()` automatically flushes in-memory history, DOM containers, and active encryption keys on every auth change.

---

## License

MIT License. Designed for privacy and focused personal reflection.

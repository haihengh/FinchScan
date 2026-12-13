# Technical Design Document: Native iOS & iPadOS App with Apple Foundation Models (AFM) & Hybrid LLM Architecture

**Document Version:** 1.0

**Target Platforms:** iOS 26.0+ / iPadOS 26.0+ (with iOS 27 / iPadOS 27 enhancements)

**Language & UI Stack:** Swift 6, SwiftUI, SwiftData

**Primary AI Engine:** Apple `FoundationModels` Framework (AFM On-Device + Private Cloud Compute + Pluggable Fallback Providers)

---

## 1. Executive Summary & Architectural Philosophy

### 1.1 Purpose

This document defines the end-to-end software architecture, library dependencies, data flows, UI/UX patterns, and testing strategy for a universal **iPhone and iPad application** featuring deeply integrated Large Language Model (LLM) capabilities.

### 1.2 Core Design Principles

1. **Local-First, Zero-Cost Inference:** Default to Apple’s on-device Foundation Model (`SystemLanguageModel`) for fast, offline-capable, zero-marginal-cost tasks (classification, summarization, structured extraction, local tool execution).
2. **Type-Safe Structured Generation:** Eliminate fragile JSON string parsing by leveraging Swift’s `@Generable` and `@Guide` macros for guaranteed schema adherence.
3. **Tiered Intelligence Routing:** Automatically escalate complex reasoning, large-context windows, or unsupported hardware requests from on-device AFM to **Private Cloud Compute (`PrivateCloudComputeLanguageModel`)** or a pluggable third-party/open-source model via the `LanguageModel` protocol.
4. **Adaptive Multi-Form-Factor UX:** Design a single codebase that scales cleanly from compact one-handed iPhone layouts to multi-column iPad split views with Apple Pencil and keyboard shortcut support.

---

## 2. System Architecture & Routing Layer

### 2.1 High-Level Component Diagram

* **Presentation Layer (SwiftUI):**
* iPhone: `NavigationStack` + bottom sheet/drawer AI assistant.
* iPad: `NavigationSplitView` (Sidebar + Primary Canvas + Collapsible AI Inspector Pane).


* **Domain & Orchestration Layer (`IntelligenceCoordinator`):**
* Inspects hardware capability (`SystemLanguageModel.default.availability`).
* Routes prompts based on token budget, privacy sensitivity, and task complexity.
* Manages `LanguageModelSession` lifecycles, Dynamic Profiles, and KV-cache reuse.


* **Tool & Context Layer (`AppToolRegistry`):**
* Exposes local app data (SwiftData), system frameworks (`Vision`, `EventKit`, `CoreLocation`), and Spotlight indexes to the LLM via typed `Tool` conformance.


* **Inference Backends (Conforming to `LanguageModel` Protocol):**
1. **Tier 1 (Primary On-Device):** `SystemLanguageModel.default` (~3B–20B sparse Apple silicon model, 8,192-token context).
2. **Tier 2 (Private Cloud Escalation):** `PrivateCloudComputeLanguageModel` (32,000-token context, deeper reasoning, zero data retention).
3. **Tier 3 (Fallback / Custom Bundle):** MLX Swift local weights (for custom fine-tunes) or remote REST provider (Claude / Gemini / OpenAI via `LanguageModel` adapter) for non-Apple-Intelligence devices.



### 2.2 Decision Routing Matrix

| Task Type | Context Size | Hardware Requirement | Selected Backend |
| --- | --- | --- | --- |
| Tagging, routing, UI form filling, short summaries | Less than 4K tokens | Apple Intelligence enabled (A17 Pro / M1+) | `SystemLanguageModel.default` (On-Device) |
| Image OCR, barcode parsing, visual Q&A | Multimodal (Image + Text) | iOS 27+ / Apple Intelligence enabled | `SystemLanguageModel` + `Vision` Tools |
| Multi-document synthesis, deep reasoning | 8K – 32K tokens | Apple Intelligence enabled + Network | `PrivateCloudComputeLanguageModel` |
| Older devices (A15/A16) or Apple Intelligence disabled | Any | Any supported iOS 26+ device | Pluggable `LanguageModel` (Cloud API or quantized MLX) |

---

## 3. Complete Library & Framework Bundle

### 3.1 First-Party Apple Frameworks (Built-In SDK)

* **`FoundationModels`:** Core LLM orchestration (`SystemLanguageModel`, `PrivateCloudComputeLanguageModel`, `LanguageModelSession`, `Instructions`, `Transcript`, `@Generable`, `@Guide`, `Tool`).
* **`Vision`:** Integrated directly as system tools for on-device OCR (`RecognizeTextRequest`), document scanning, and barcode detection.
* **`NaturalLanguage` & `CoreML`:** Fast deterministic embeddings, language identification, and custom Core AI / LoRA adapter execution.
* **`SwiftData`:** Local persistence for conversation transcripts, user workspaces, vector/keyword metadata, and cached AI summaries.
* **`AppIntents`:** Exposes app actions to Siri, Shortcuts, and Spotlight so AFM can retrieve local user context seamlessly.
* **`PencilKit` (iPadOS & iOS):** Captures handwritten notes/sketches on iPad canvas to pass as image inputs into multimodal AFM sessions.

### 3.2 Recommended Extra Open-Source Swift Package Bundle (`Package.swift`)

Include only lightweight, Swift-native packages that fill gaps not covered by Apple's SDK:

1. **`mlx-swift` & `mlx-swift-examples` (`MLXLLM`):**
* *Purpose:* Runs custom open-weight models (e.g., Llama, Qwen, Gemma) natively on Apple silicon GPU/Unified Memory via a custom `LanguageModel` protocol wrapper when specialized domain weights are needed.


2. **`swift-markdown` (Apple Official) or `MarkdownUI`:**
* *Purpose:* Renders streaming Markdown responses (tables, code blocks, lists, callouts) smoothly at 60/120Hz during token streaming.


3. **`SQLiteVec` or `VecturaKit` (Swift-native Vector Search):**
* *Purpose:* Lightweight on-device Retrieval-Augmented Generation (RAG) using `NLEmbedding` or CoreML sentence embeddings to search large user document libraries before injecting top-$k$ chunks into AFM's 8K context window.


4. **`swift-algorithms` & `swift-collections` (Apple Official):**
* *Purpose:* Efficient sliding-window token chunking, priority queues for context pruning, and ordered collections for streaming UI diffs.


5. **`Pulse` (Optional Dev/QA Dependency):**
* *Purpose:* On-device network and session transcript logger for inspecting tool-call payloads, latency, and token usage during QA.



---

## 4. Core AFM Implementation Specifications

### 4.1 Hardware Availability & Graceful Degradation

Before instantiating a session, always inspect `SystemLanguageModel.default.availability`:

* `.available`: Proceed with on-device AFM.
* `.unavailable(.appleIntelligenceNotEnabled)`: Prompt user with non-blocking banner to enable Apple Intelligence in Settings, or route to fallback provider.
* `.unavailable(.modelNotReady)`: Assets are downloading; display progress state and queue background tasks.
* `.unavailable(.deviceNotEligible)`: Automatically bind `IntelligenceCoordinator` to the fallback `LanguageModel` implementation.

### 4.2 Guided Generation (`@Generable` Structs)

Use `@Generable` for every workflow where the UI expects structured data rather than conversational prose:

```swift
import FoundationModels

@Generable
struct ActionableNoteSummary {
    @Guide(description: "A concise 3-to-6 word title summarizing the content")
    var title: String

    @Guide(description: "Primary category tag", .anyOf(["Work", "Personal", "Research", "Finance", "Idea"]))
    var category: String

    @Guide(description: "Extracted action items with clear verbs", .maximumCount(5))
    var actionItems: [String]

    @Guide(description: "Urgency score from 1 (low) to 5 (critical)", .range(1...5))
    var urgency: Int
}

```

* **Streaming Partial Updates:** Use `session.streamResponse(to: prompt, generating: ActionableNoteSummary.self)` so SwiftUI fields populate progressively as tokens arrive.

### 4.3 Custom Tool Calling (`Tool` Protocol)

Allow the model to query local SwiftData stores or external APIs autonomously:

```swift
struct SearchNotesTool: Tool {
    let name = "searchNotes"
    let description = "Searches the user's local notes by keyword or tag to answer context-specific questions."

    @Generable
    struct Arguments {
        @Guide(description: "Search query string or tag")
        var query: String
    }

    func call(arguments: Arguments) async throws -> ToolOutput {
        let matches = try await NoteStore.shared.search(keyword: arguments.query, limit: 5)
        return ToolOutput(matches.map { "\($0.title): \($0.snippet)" }.joined(separator: "\n"))
    }
}

```

### 4.4 Session Management, Dynamic Profiles & Context Budgeting

* **Token Budget Guardrails:** AFM on-device has an **8,192-token context window** (shared across `Instructions`, `Transcript` history, `Tool` schemas, and output).
* Reserve **1,000 tokens** for system `Instructions` and `@Generable` schema overhead.
* Reserve **1,500 tokens** for model output generation.
* Cap injected RAG/document context at **4,000 tokens** via a deterministic token estimator before calling `session.respond(...)`.


* **Transcript Compaction:** When `session.transcript` exceeds 70% of the context limit, summarize older turns into a compact state block and initialize a fresh `LanguageModelSession` seeded with that summary.
* **Dynamic Profiles (iOS 27+):** Switch instructions and active toolsets mid-session (e.g., transitioning from *"Brainstorm Mode"* to *"Strict Editor Mode"*) while preserving the shared transcript and KV-cache.

---

## 5. Adaptive UI/UX Design (iPhone vs. iPad)

### 5.1 iPhone Layout Specification (Compact Width)

* **Primary Navigation:** `TabView` (iOS floating tab bar) with 3 primary destinations: *Workspace*, *Capture/Scan*, and *Library*.
* **AI Invocation Patterns:**
* **Contextual Inline Pill:** Floating glassmorphic action pill above the keyboard (*Summarize*, *Extract Tasks*, *Rewrite*).
* **Interactive Sheet:** `.sheet(detents: [.medium, .large])` for multi-turn chat, allowing users to glance at underlying content while streaming responses.


* **One-Handed Ergonomics:** Place prompt input, voice dictation trigger, and stop-generation button within the bottom thumb zone.

### 5.2 iPad Layout Specification (Regular Width & Multitasking)

* **Primary Navigation:** 3-Column `NavigationSplitView`:
1. **Sidebar:** Workspaces, Smart Tags (auto-populated via AFM), and Saved Prompts.
2. **Content Canvas:** Rich document editor, PDF viewer, or `PencilKit` canvas.
3. **Collapsible AI Inspector (Trailing Pane):** Persistent side-by-side `LanguageModelSession` chat, live `@Generable` structured metadata cards, and cited local sources.


* **iPad-Specific Capabilities:**
* **Drag & Drop:** Drag text selections, images, or PDFs directly from another Split View / Stage Manager app into the AI Inspector to trigger multimodal analysis.
* **Apple Pencil:** Lasso handwritten notes on canvas and tap *"Convert & Structure with AI"* to pass the rendered image to AFM.
* **Hardware Keyboard Shortcuts:** `Cmd + K` to open quick AI command palette; `Cmd + Return` to submit prompt; `Esc` to cancel active streaming generation.



### 5.3 Generative UI States & Feedback

* **Streaming State:** Disable duplicate submission (`session.isResponding`), render progressive text/fields smoothly, and provide an explicit **Stop** button.
* **Guardrail / Safety Handling:** Catch `LanguageModelSession.GenerationError.guardrailViolation` and display a neutral, helpful explanation without crashing or exposing raw error codes.
* **Transparency Indicators:** Show a subtle badge indicating whether a response was processed **On-Device (Private)** or via **Private Cloud Compute**.

---

## 6. Data Persistence & Privacy Architecture

### 6.1 SwiftData Schema

* `WorkspaceItem`: `id`, `title`, `rawContent`, `structuredSummaryJSON`, `embeddingVector`, `updatedAt`.
* `ChatSessionRecord`: `id`, `workspaceItemID`, `serializedTranscript`, `activeProfileID`, `createdAt`.
* `PromptVersion`: Tracks versioned `Instructions` strings so prompt updates do not corrupt historical session replays.

### 6.2 Privacy & App Store Compliance

* **Zero Telemetry on Prompts:** User prompts and local tool outputs remain strictly in volatile memory or encrypted local SwiftData storage.
* **App Privacy Nutrition Label:** When using purely on-device AFM and Private Cloud Compute, user prompt content is not linked to user identity or collected by the developer.
* **Entitlements:** Add `com.apple.developer.private-cloud-compute` only if explicitly routing sessions to `PrivateCloudComputeLanguageModel`.

---

## 7. Performance, Evaluation & QA Strategy

### 7.1 Profiling with Xcode Instruments

* Use the **Foundation Models Instrument** in Xcode to measure:
* **Time-to-First-Token (TTFT):** Target less than 350 ms on-device.
* **Tokens Per Second (TPS):** Monitor thermal throttling on sustained multi-turn sessions.
* **KV-Cache Hit Rate:** Ensure static `Instructions` prefixes remain identical across turns so Apple silicon reuses cached key-value states.



### 7.2 Automated Prompt Evaluations

* Use Apple's **Foundation Models Evaluations Framework** (`FoundationModels` Evaluation APIs) in Xcode Test Targets to run batch regression suites across 50+ golden test cases before shipping prompt or model updates.
* Score outputs deterministically on:
1. `@Generable` schema validity and enum accuracy.
2. Tool-calling precision (verifying the model invokes `SearchNotesTool` only when external context is needed).
3. Hallucination rate against grounded context snippets.



---

## 8. Phased Implementation Roadmap

1. **Phase 1 (Foundation & Core Engine — Weeks 1–2):** Set up SwiftData models, `IntelligenceCoordinator`, `SystemLanguageModel` availability checks, and basic streaming chat on iPhone/iPad.
2. **Phase 2 (Structured Outputs & Tools — Weeks 3–4):** Implement `@Generable` schemas, `SearchNotesTool`, `Vision` OCR tool integration, and token budget compaction.
3. **Phase 3 (iPad Pro Workflows & Multimodal — Weeks 5–6):** Build the 3-column `NavigationSplitView` AI Inspector, `PencilKit` image prompting, and Drag-and-Drop ingestion.
4. **Phase 4 (Fallback Routing & Evals — Weeks 7–8):** Integrate `PrivateCloudComputeLanguageModel` + fallback `LanguageModel` adapter, run Instruments profiling, and pass automated Evaluation suites.

# Technical Design Document: Out-of-Print Model Kit Preservation, Multi-Pass 3D Scanning & 3D-Print Breakdown App (iPhone & iPad)

**Document Version:** 1.1 (3D Object Capture, Dual-Side Mesh Fusion & Hobbyist 3D-Printing Edition)

**Target Platforms:** iOS 26.0+ / iPadOS 26.0+ (with iOS 27 / iPadOS 27 enhancements)

**Language & UI Stack:** Swift 6, SwiftUI, RealityKit, ModelIO, SwiftData

**AI & Inference Stack:** Apple `FoundationModels` Framework (AFM On-Device + Private Cloud Compute + Pluggable Providers) + MLX Swift

---

## 1. Executive Summary & Domain Workflow

### 1.1 Purpose

This document defines the architecture, library bundle, 3D capture-and-fusion pipeline, mesh-to-3D-print breakdown workflow, and AFM integration for an **iPhone and iPad application** built to preserve **out-of-print plastic model kits** (e.g., runners/sprues, molded sub-assemblies, or individual parts) and prepare them for hobbyist 3D printing.

### 1.2 End-to-End Hobbyist Preservation & 3D-Printing Loop

1. **Multi-Pass Capture (Top + Flipped Bottom):** Capture a model part or runner plate from one orientation, flip the part to capture the underside/back faces, and align/fuse both passes into a single watertight 3D mesh (`USDZ` / `OBJ` / `STL`).
2. **Real-World Calibration:** Measure physical reference dimensions (using LiDAR when available, or a known calibration scale/caliper input) so exported STL/OBJ files match real millimeter/inch dimensions for fitment.
3. **Part Breakdown & Print Prep:** Split multi-part scans or large assemblies along logical seams, add alignment keys/pins or hollowing/drainage logic for resin/FDM printing, inspect wall thickness, and export print-ready `STL` / `3MF` / `OBJ` files.
4. **AFM Copilot:** Use Apple Foundation Models (`FoundationModels`) to identify kit parts/runners, plan cut planes and print orientation, audit mesh/printability warnings, and generate part catalogs and assembly notes.

---

## 2. System Architecture & 3D + LLM Pipeline

### 2.1 High-Level Layers

* **Capture & 3D Engine (`RealityKit` + `ModelIO`):**
* Runs `ObjectCaptureSession` on supported iPhone/iPad hardware to gather multi-angle RGB + depth/gravity data for Pass A (top/front) and Pass B (flipped bottom/back).
* Performs dual-pass alignment, Boolean/surface stitching, hole-filling, smoothing, and scale calibration.
* Handles part segmentation, plane/seam splitting, peg-and-socket alignment generation, and `STL` / `USDZ` / `OBJ` export.


* **AI Orchestration Layer (`IntelligenceCoordinator`):**
* Wraps Apple's `FoundationModels` (`SystemLanguageModel` on-device, `PrivateCloudComputeLanguageModel`, and pluggable `LanguageModel` backends).
* Uses `@Generable` structured schemas and custom `Tool` definitions to inspect mesh metrics, suggest split planes, and log kit metadata.


* **Persistence Layer (`SwiftData` + File Vault):**
* Stores kit projects, capture passes, mesh revisions, calibration records, print profiles, and AFM session transcripts.



### 2.2 Multi-Pass ("Scan Top, Flip, Mesh Together") Pipeline

Scanning a flat runner plate or part sitting on a table leaves the underside occluded. The app handles this through a structured **Dual-Pass Fusion Workflow**:

1. **Pass A — Primary Orientation:** User frames the part/runner inside the `ObjectCaptureSession` bounding box and completes the orbit/elevation scan pass.
2. **Pass B — Flipped Orientation:** User flips the part/runner over (using diffuse lighting and non-slip/textured support so feature tracking remains locked) and captures the underside pass.
3. **Pass Alignment & Stitching:**
* Extract overlapping surface geometry and visual/geometric landmarks between Pass A and Pass B.
* Compute a rigid 3D transform (`simd_float4x4`) aligning Pass B to Pass A, trim redundant/noisy overlapping triangles, and stitch the boundary seam into a closed manifold mesh.


4. **Scale & Datum Lock:**
* Apply known reference dimensions (e.g., measured runner length or caliper measurement in millimeters) to lock real-world scale before splitting or exporting for 3D printing.



> **Plastic Model Kit Tip:** Glossy bare styrene, thin sprues/gates, and uniform-color plastic confuse optical feature matching. Recommend matte/diffused lighting, subtle contrast on the surface/turntable, and scanning individual parts or small runner sections rather than razor-thin gates alone.

---

## 3. Complete Library & Framework Bundle

### 3.1 First-Party Apple Frameworks (Built-In SDK)

* **`RealityKit`:** Drives `ObjectCaptureSession` and `ObjectCaptureView` for guided multi-angle capture and flip prompts on iOS/iPadOS.
* **`ModelIO` (`MDLAsset`, `MDLMesh`, `MDLSubmesh`):** Loads, inspects bounding boxes/normals/winding order, merges meshes, applies transforms, and exports 3D assets (`OBJ`, `USDZ`, `STL` via custom/bridge exporters).
* **`FoundationModels`:** Provides `LanguageModelSession`, `SystemLanguageModel`, `PrivateCloudComputeLanguageModel`, `@Generable`, `@Guide`, and `Tool` for structured AI guidance, part naming, and print-prep checklists.
* **`Vision` & `CoreImage`:** Reads kit box labels, part numbers, or manual diagrams on-device, and preprocesses capture frames/masks when needed.
* **`SwiftData`:** Persists model kit archives, capture sessions, calibration scales, split parts, and AI transcripts.
* **`PencilKit` (iPadOS & iOS):** Lets users sketch cut lines, seam locations, or missing-detail reconstructions directly over a 2D/projected view of a scanned part on iPad.

### 3.2 Recommended Extra Open-Source Swift Package Bundle (`Package.swift`)

1. **Mesh Processing / Geometry Bridge (Swift or C++/Obj-C++ wrapper around `OpenMesh` / `libigl` / `manifold`):**
* *Purpose:* `ModelIO` handles basic mesh I/O and transforms well, but hobbyist 3D printing benefits from dedicated manifoldness checks, non-manifold edge cleanup, plane slicing, and Boolean subtraction (for alignment pins/sockets). Wrap a compact C++/Objective-C++ geometry core behind a clean Swift `MeshEngine` actor.


2. **`swift-markdown` (Apple Official) or `MarkdownUI`:**
* *Purpose:* Renders streaming AFM build guides, part notes, and print-orientation recommendations smoothly in SwiftUI.


3. **`mlx-swift` (`MLXLLM`):**
* *Purpose:* Optional local execution of specialized open-weight models via a custom `LanguageModel` wrapper when running custom domain prompts or offline experimentation.


4. **`swift-algorithms` & `swift-collections` (Apple Official):**
* *Purpose:* Handles bounding-box sorting, chunking mesh-part manifests for context budgets, and fast collection operations during geometry/UI updates.


5. **`Pulse` (Dev/QA Only):**
* *Purpose:* Logs `LanguageModelSession` transcripts, tool invocations, and reconstruction timings during development.



---

## 4. Core AFM Integration Specifications

### 4.1 Structured Breakdown & Print-Prep Plan (`@Generable`)

When a user finishes a dual-pass scan of a kit part or runner section, AFM can propose a non-destructive breakdown and 3D-print plan as strongly typed Swift data:

```swift
import FoundationModels

@Generable
struct PartBreakdownPlan {
    @Guide(description: "Suggested part name and kit runner reference if visible")
    var partName: String

    @Guide(description: "Recommended 3D printing process", .anyOf(["Resin (MSLA/SLA)", "FDM (PLA/PETG)", "Either"]))
    var recommendedProcess: String

    @Guide(description: "Whether the part should be split into smaller sub-pieces for clean printing or support removal")
    var shouldSplit: Bool

    @Guide(description: "Concise reasons for splitting, orientation, or fragility warnings", .maximumCount(5))
    var engineeringNotes: [String]

    @Guide(description: "Suggested print orientation and support placement summary")
    var orientationAdvice: String
}

```

### 4.2 Mesh Inspection & Calibration Tools (`Tool`)

Give AFM read-only/actionable tools over the active mesh project so its advice reflects actual geometry rather than guessing:

```swift
struct InspectMeshMetricsTool: Tool {
    let name = "inspectMeshMetrics"
    let description = "Returns bounding-box dimensions in millimeters, triangle count, and watertight status for the active 3D scan."

    @Generable
    struct Arguments {
        @Guide(description: "Project identifier")
        var projectID: String
    }

    func call(arguments: Arguments) async throws -> ToolOutput {
        let metrics = try await MeshProjectStore.shared.metrics(for: arguments.projectID)
        return ToolOutput(
            "Size (mm): \(metrics.widthMM) x \(metrics.depthMM) x \(metrics.heightMM), Triangles: \(metrics.triangleCount), Watertight: \(metrics.isWatertight)"
        )
    }
}

```

### 4.3 Routing & Context Guardrails

* Check `SystemLanguageModel.default.availability` before starting an on-device AFM session.
* Route short part-tagging, schema generation, and tool-assisted mesh checks to `SystemLanguageModel.default` on-device.
* Escalate to `PrivateCloudComputeLanguageModel` (with `com.apple.developer.private-cloud-compute` entitlement) or a fallback `LanguageModel` when larger context or unsupported hardware requires it.
* Keep `Instructions` concise and static across turns so KV-cache reuse stays high and token usage stays well inside the on-device context budget.

---

## 5. Adaptive UI/UX Design (iPhone vs. iPad)

### 5.1 iPhone Layout (Compact Width)

* **Capture-First Flow:** Full-screen `ObjectCaptureView` with clear prompts for **Pass 1 (Top/Front)**, **Flip Object**, and **Pass 2 (Bottom/Back)**, plus a real-time coverage dial and feedback badges.
* **Scale & Export Sheet:** Bottom sheet displaying real-world dimensions in `mm`, a quick calibration scale slider/input, **Merge & Repair**, and **Export STL / USDZ**.
* **AFM Drawer:** Compact sheet for asking AFM to label parts, check printability notes, or summarize a kit archive.

### 5.2 iPad Layout (Regular Width)

* **3-Column `NavigationSplitView`:**
1. **Sidebar:** Vintage model kits, runner plates, individual scanned parts, and exported print builds.
2. **Center 3D Viewport:** Interactive `RealityKit` mesh viewer with axis gizmos, cross-section/slice plane preview, wall/hole highlight overlay, and `PencilKit` markup support.
3. **Trailing AI & Print Inspector:** Live `PartBreakdownPlan` card, calibration controls, split/alignment-pin actions, and `LanguageModelSession` chat.


* **iPad Productivity:** Drag-and-drop reference photos or manual scans into the workspace; use keyboard shortcuts (`Cmd + E` to export `STL`, `Cmd + K` for AI commands).

---

## 6. Data Model, Printability & QA Strategy

### 6.1 SwiftData Entities

* `ModelKitProject`: `id`, `kitTitle`, `manufacturer`, `scaleRatio` (e.g., `"1/144"`, `"1/48"`), `createdAt`.
* `ScannedPart`: `id`, `projectID`, `partCode`, `passAFolderURL`, `passBFolderURL`, `fusedMeshURL`, `scaleFactorToMM`, `isWatertight`.
* `PrintableSubpart`: `id`, `partID`, `name`, `meshURL`, `targetPrinterType`, `hasAlignmentPins`, `exportedSTLURL`.
* `AISessionLog`: `id`, `partID`, `serializedTranscript`, `updatedAt`.

### 6.2 Hobbyist 3D-Print Verification & Testing

* **Geometry Checks Before Export:** Verify non-zero volume, consistent outward face winding, closed/manifold edges (or explicit warning if holes remain), and real-world millimeter scaling.
* **Slicer & Physical Fit Testing:** Test exported `STL` files in a desktop slicer (e.g., PrusaSlicer / Bambu Studio / Chitubur) and print calibration test cubes/parts to verify dimensional accuracy and peg-and-socket tolerance.
* **Xcode Instruments & Evaluations:** Profile reconstruction memory peaks and AFM latency in Instruments, and run automated Xcode tests against `@Generable` output schemas and `Tool` calls.

---

## 7. Phased Roadmap

1. **Phase 1 (Dual-Pass Capture & Viewer — Weeks 1–2):** Implement `ObjectCaptureSession` Pass A + Pass B capture, `SwiftData` project storage, and basic `RealityKit` 3D preview on iPhone and iPad.
2. **Phase 2 (Mesh Fusion, Scaling & STL Export — Weeks 3–4):** Build dual-pass alignment/stitching, millimeter scale calibration, and `STL` / `USDZ` / `OBJ` export.
3. **Phase 3 (Part Splitting & iPad Split Inspector — Weeks 5–6):** Add plane splitting, alignment pin generation, and the 3-column iPad inspector with `PencilKit` annotations.
4. **Phase 4 (AFM Integration & Print QA — Weeks 7–8):** Wire `FoundationModels` (`@Generable` breakdown plans + mesh inspection `Tool`), add fallback routing, and validate physical 3D prints.

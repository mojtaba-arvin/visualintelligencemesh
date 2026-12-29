# VisualIntelligenceMesh — Project Positioning and Repository Metadata

This document records the proposed shared-capability position and public discovery metadata for VisualIntelligenceMesh. Keep it aligned with the [README](../README.md) and [product-readiness decision](PRODUCT-READINESS.md).

## One-sentence description

VisualIntelligenceMesh is a proposed shared capability for reusable visual inference primitives, including model adapters, preprocessing, detection, segmentation, classification, tracking, visual embeddings, and evidence-linked outputs.

**Maturity:** shared capability candidate; implementation and release are deferred. The default distribution is PACKAGE/EXTEND, not an independently operated hosted service.

**Naming status:** VisualIntelligenceMesh is a provisional planning identity, not trademark-cleared.

## The problem space

Products may need image and video-frame inference across different formats, models, and vertical workflows. Reimplementing model adapters, preprocessing, detection, segmentation, classification, tracking, embeddings, and evidence references in each product can create duplicated maintenance and inconsistent contracts.

A shared capability may provide reusable visual primitives while leaving each consumer responsible for its own domain taxonomy, business policy, user experience, and final decisions. Its value must be demonstrated by actual consumers.

## Proposed capability

Subject to consumer evidence and explicit contracts, the shared capability may include:
- Versioned model adapters and preprocessing for supported image/frame formats.
- Detection, segmentation, classification, and tracking outputs.
- Visual embeddings with explicit model/version provenance.
- Evidence-linked outputs with confidence/uncertainty metadata and source references.
- Consumer-facing contracts and conformance fixtures.

These are proposed components, not shipped features or production accuracy claims.

## Distribution and consumer boundaries

### PACKAGE/EXTEND first

Prefer versioned libraries, SDKs, model adapters, and stable contracts consumed inside product-owned workflows. A standalone hosted vision service requires confirmed independent deployment and versioning needs.

### Consumer-owned taxonomies and policy

Consumers retain their vertical taxonomies, business rules, user experience, and final decisions. VisualIntelligenceMesh may provide reusable inference primitives; it must not decide consumer-specific domain outcomes.

Planning consumer mappings are not confirmed adopters. No model, dataset, integration, or shared dependency is assumed available until its maintainer, contract, version, permissions, and operational status are verified.

## Explicit Video-Service boundary

This repository is a proposed shared visual-primitives capability. It is **not** the separate greenfield Video Intelligence Analysis Engine described by Video-Service Engineering Decision Document v2. Do not merge the systems without an explicit portfolio decision.

Video-Service remains the separate transcode provider. Its engine integration uses the versioned gRPC contract tracked in Video-Service Issue #613. VisualIntelligenceMesh does not replace Video-Service ingest, transcoding, clip extraction, packaging, or delivery APIs.

## Intended audience

Candidate users may include engineering teams building image/frame inference into products across different verticals. These are exploratory users, not confirmed customers or adopters.

The first consumer, supported runtimes, image/frame formats, model families, and exact integration boundary remain undecided.

## What VisualIntelligenceMesh is not

- Not a currently operating vision-inference service.
- Not a catalogue of verified production models or accuracy benchmarks.
- Not a consumer's vertical taxonomy, business policy, or decision engine.
- Not the Video-Service Video Intelligence Analysis Engine.
- Not a replacement for Video-Service media ingest, transcoding, clip extraction, packaging, or delivery.
- Not a standalone hosted service by default.
- Not a confirmed adopter or production dependency for any mapped repository.

## Readiness gates

Implementation remains **DEFER** until:
1. A canonical maintainer and explicit support commitment are named.
2. At least two confirmed consumers provide maintainer-backed requirements.
3. Versioned contracts for model adapters, preprocessing, detection/segmentation/classification/tracking, embeddings, and evidence references are defined.
4. Supported runtimes, dependency policy, compatibility, deprecation, and model provenance strategy are approved.
5. Conformance fixtures cover formats, malformed inputs, uncertainty, missing detections, model-version drift, and evidence traceability.
6. Data rights, image/video permissions, privacy, retention/deletion, tenant boundaries, and source provenance are documented.
7. Package/SDK/adapter is evidenced as the smallest suitable distribution form; no standalone service without independent deployment/versioning evidence.

## Deferred decisions

Do not infer the following from the repository name or engineering scaffold:
- Canonical maintainer, first consumer, and supported external systems.
- Supported image/frame formats, runtimes, and dependency policy.
- Model adapter and preprocessing contracts.
- Detection/segmentation/classification/tracking output semantics.
- Embedding versions, confidence, uncertainty, and evidence references.
- Consumer taxonomies, data permissions, and policy ownership.
- Distribution model, support commitments, and final brand.

## Recommended GitHub About metadata

### Description

Proposed description:

> Package-first visual inference primitives for image/frame detection, segmentation, classification, tracking, and embeddings.

This describes the proposed capability only; it must not imply that models or inference services are implemented.

### Website

Do not set a separate website until a dedicated, maintained documentation site or demo exists.

### Topics

Suggested topics:
- `computer-vision`
- `image-inference`
- `object-detection`
- `image-segmentation`
- `visual-embeddings`
- `model-adapters`
- `video-frames`

Avoid tags implying production accuracy or a hosted vision platform.

## Public messaging

**Short:** Proposed package-first building blocks for reusable visual inference.

**Medium:** VisualIntelligenceMesh explores shared model adapters, preprocessing, image/frame inference, embeddings, and evidence-linked outputs while preserving consumer-owned taxonomies and policies.

**Technical differentiator to validate:** Versioned visual-inference contracts and provenance may reduce duplicated integration work across consumers. This remains a hypothesis until confirmed adopters, conformance evidence, and model evaluation exist.

## Evidence required for stronger claims

Do not claim production vision accuracy, model coverage, consumer adoption, or hosted-service readiness without corresponding evidence. Confirmed consumers, versioned contracts, permissioned data, reproducible conformance fixtures, and model provenance are prerequisites.

# VisualIntelligenceMesh product readiness

**Disposition: PACKAGE/EXTEND first; implementation and release DEFER.** Repository creation is authorized by the portfolio-wide 133-repository authorization, but that does not change the package-first product disposition or establish consumer adoption.

## Proposed shared capability

Reusable image/frame inference primitives: model adapters, preprocessing, detection, segmentation, classification, tracking, visual embeddings, and evidence-linked outputs. Consumers own domain taxonomies, policies, and decisions.

## Explicit Video-Service boundary

This proposed shared visual-primitives package is not the separate greenfield Video Intelligence Analysis Engine described by Video-Service Engineering Decision Document v2. Do not merge the systems without an explicit portfolio decision. Video-Service remains the separate transcode provider; engine integration uses the versioned gRPC contract tracked in Video-Service Issue #613.

## Required evidence before implementation/release

1. Named canonical maintainer and explicit support commitment.
2. At least two confirmed consumers with maintainer evidence; planning mappings alone do not count.
3. Versioned contracts for model adapters, preprocessing, detection/segmentation/classification/tracking, embeddings, and evidence references.
4. Supported runtimes, dependency policy, compatibility, deprecation, and model provenance strategy.
5. Conformance fixtures for formats, malformed inputs, uncertainty, missing detections, model-version drift, and evidence traceability.
6. Data rights, image/video permissions, privacy, retention/deletion, tenant boundaries, and source provenance.
7. Evidence that package/SDK/adapter is the smallest suitable distribution form; no standalone service without independent deployment/versioning evidence.

## Candidate consumers and shared dependencies

The planning record maps yarn quality, brand visual studio, gaming coach, resale fashion, mineral exploration, mine slope stability, architectural compliance, construction QA, interior design procurement, catalog builder, mining maintenance, mine operations, fabric inspection, textile design, pharma machine vision, urban sensing, industrial safety, and rotating-asset monitoring as potential consumers. None is a confirmed adopter. Verify contracts, maintainers, data permissions, and operational status before integration.

## Explicit non-claims

No production vision accuracy, model coverage, consumer adoption, or hosted vision service is implemented or verified.

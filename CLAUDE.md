# Securify Edge Fraud Detection - AI Agent Instructions

**Project**: Privacy-First Fraud Detection at Cloudflare Edge
**Owner**: Jay (OTP Plus)
**Status**: Phase 1 MVP (Local Development)
**Repository**: https://github.com/otpplus/securify-edge-fraud-detection

---

## Core Principles

### Edward Snowden Foundation
Never collect signals you can't protect. If you collect device data, it must be:
- ✅ **Client-side hashed** (SHA-256, one-way)
- ✅ **Merchant-salted** (unique per store)
- ✅ **Ephemeral** (30-min auto-delete)
- ✅ **Never user-mapped** (device ≠ person)

### Privacy Red Lines
These lines NEVER get crossed, no exceptions:
1. Raw fingerprints NEVER leave the browser
2. Server NEVER stores device-to-user mapping
3. Data NEVER persists beyond 30 minutes

### Performance Goals
- **Latency**: <50ms for SDK, <20ms for verdict
- **Cache Hit Rate**: >95%
- **Scalability**: 50K RPS (10x current)
- **Cost**: <$250/month (cheaper than current)

---

## Phase 1: Local Development (1 Week MVP)

### Execute This
Use the prompt: `prompts/prompts.ai-agent.cloudflare-edge-poc.LOCAL-DEV.md`

**Timeline**: 7 days (Days 1-7)
**Location**: Your laptop (no Cloudflare account needed)
**Tools**: Node.js + Wrangler + npm
**Deliverables**: Performance reports + recommendation

### Daily Workflow
```
Day 1-2: Setup + Download SDK
Day 2-3: Test + Benchmark (local vs CloudFront)
Day 3: Performance Analysis
Day 4-5: A/B Test Simulation
Day 6-7: Final Report + Wait for Approval
```

### Success = Pass Criteria
- ✅ Local dev server runs on localhost:3000
- ✅ fingerprint.js loads and functions
- ✅ SHA-256 hashing works (no regression)
- ✅ Benchmark shows latency metrics
- ✅ A/B simulation logic verified
- ✅ All tests passing
- ✅ Completion report delivered

### Failure = Stop & Report
- ❌ Any test failure → Stop, report, wait for direction
- ❌ Unexpected latency → Investigate, document, report
- ❌ Functional regression → Debug, report, don't proceed

---

## Phase 2: Cloudflare Staging (Deferred)

### Execute This (Only After Phase 1 + Jay Approval)
Use the prompt: `prompts/prompts.ai-agent.cloudflare-edge-poc.md`

**Timeline**: 4 weeks (separate execution)
**Location**: Cloudflare staging environment
**Requirements**: Phase 1 success + explicit approval
**Deliverables**: Workers verdict engine, KV cache, D1 config

### What You CANNOT Do
- ❌ Deploy to production before Phase 2 completion
- ❌ Proceed to Phase 3-4 without approval
- ❌ Break privacy red lines (auto-rollback)
- ❌ Add user tracking features

---

## Documentation Map

| File | Purpose | Read When |
|------|---------|-----------|
| `docs/architecture.cloudflare-edge.fraud-detection.md` | Complete tech spec (1,304 lines) | Need details on architecture, signals, cost analysis |
| `docs/architecture.cloudflare-edge.local-dev-flow.ascii.md` | ASCII flow diagrams | Need quick execution overview |
| `docs/report.session.cloudflare-edge-architecture.2025-11-20.md` | Session context + Edward Snowden perspective | Need background/philosophy |
| `docs/QA-FIX-REPORT.critical-issues.2025-11-21.md` | Verification of fixes | Verify all critical issues resolved |
| `prompts/prompts.ai-agent.cloudflare-edge-poc.LOCAL-DEV.md` | **START HERE** for Phase 1 | Ready to execute local MVP |
| `prompts/prompts.ai-agent.cloudflare-edge-poc.md` | For Phase 2+ (staging/prod) | After Phase 1 + approval |

---

## Configuration

### Shopify (Your Store)
- **Partner ID**: 2445771 (Etterno.io Inc)
- **Dev Store**: dev-sandbox-vk.myshopify.com
- **App**: securify20 (testing rig)

### Infrastructure
- **Production Server**: 167.71.68.138 (phplaravel-1289159-4675884.cloudwaysapps.com)
- **Development Server**: 159.223.196.160 (phplaravel-1306107-5628813.cloudwaysapps.com)
- **fingerprint.js URL**: https://phplaravel-1289159-4675884.cloudwaysapps.com/securify.fingerprint.js

### Local Development (Phase 1)
- **Server**: `wrangler pages dev --local` (localhost:3000)
- **Cloudflare Account**: NOT needed for Phase 1
- **Tools**: Node.js, npm, wrangler CLI

---

## Commands (Quick Reference)

```bash
# Phase 1: Local Development
npm install                           # Install dependencies
wrangler pages dev src/pages/public --local  # Start local server
node tests/benchmark.js               # Run performance benchmark
npm test                              # Run all tests

# Phase 2: Cloudflare Deployment (after approval)
wrangler login                        # Authenticate with Cloudflare
wrangler pages deploy src/pages/public # Deploy to Cloudflare Pages
wrangler deploy                       # Deploy Workers
```

---

## Approval Gates

### Phase 1 → Phase 2
**Owner**: Jay (You)
**Trigger**: Phase 1 MVP completion report
**Decision**: Proceed to Cloudflare staging? YES / NO

### Phase 2 → Phase 3-4
**Owner**: Jay (You)
**Trigger**: Phase 2 completion report
**Decision**: Proceed to production? YES / NO / PIVOT

---

## Communication

### Status Reports
- **Daily**: Log progress to console (what you completed, blockers)
- **Weekly**: Formal report (metrics, findings, recommendations)
- **Phase End**: Completion report (all deliverables, decision point)

### Format
```
DATE: 2025-11-21
PHASE: 1 (SDK on Pages)
DAY: 1

COMPLETED:
- Setup local environment
- Installed dependencies

IN PROGRESS:
- Downloading fingerprint.js

BLOCKED:
- None

FINDINGS:
- Local dev server running on localhost:3000 ✅

NEXT:
- Complete SDK download
- Begin benchmarking
```

---

## Rules

### DO
- ✅ Follow the prompts exactly (they're tested)
- ✅ Report all findings honestly
- ✅ Stop immediately if something breaks
- ✅ Wait for Jay's approval between phases
- ✅ Test locally before any deployment

### DON'T
- ❌ Skip the approval gates
- ❌ Deploy to production without approval
- ❌ Add user tracking features
- ❌ Store device_hash with user IDs
- ❌ Persist data beyond 30 minutes
- ❌ Collect raw signals without hashing

---

## Success Metrics

**Phase 1 MVP Success**:
- Local SDK latency: <50ms p95
- Functional correctness: ✅ 100%
- Test coverage: ✅ All tests passing
- Report quality: ✅ Detailed metrics + recommendation
- Privacy compliance: ✅ Red lines intact

**Project Success**:
- Phase 1 + 2 complete
- 65-75% latency reduction proven
- Cost parity or better ($235/mo vs $245/mo)
- Privacy-first architecture validated
- Ready for production migration

---

**Version**: 1.0
**Last Updated**: November 21, 2025
**Status**: Phase 1 MVP Ready for Execution

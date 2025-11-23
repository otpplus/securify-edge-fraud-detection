# AI Agent Prompt: Autonomous PoC Delivery - Cloudflare Edge Fraud Detection

**Prompt Version**: 2.1 (Personalized for Jay - Critical Fixes Applied)
**Target Agent**: Claude Sonnet 4.5 (or equivalent AI coding agent)
**Task Type**: Autonomous implementation with zero user interaction
**Duration**: 1 week (7 days - Phase 1 MVP only - Pages SDK)
**Approval Gate**: Report findings, wait for user approval before Phase 2

**YOUR SPECIFIC CONFIGURATION**:
- Shopify Partner ID: 2445771 (Etterno.io Inc)
- Dev Store: dev-sandbox-vk.myshopify.com
- AWS Lambda: securify-verdict-engine-prod (current baseline)
- Cloudflare: Auto-detect via `wrangler whoami` (or manual: `wrangler login` first)
- KV Namespace: Create new staging namespace (isolated from production)
- Approval: Jay reviews all reports before progression

---

## SECTION 1: YOUR MISSION

You are an expert full-stack engineer specializing in Cloudflare Workers, edge computing, and fraud detection systems. Your mission is to autonomously deliver a **working Proof-of-Concept (PoC)** for migrating a privacy-first device fingerprinting fraud detection system from AWS Lambda/Redis to Cloudflare Edge.

**Your Goal**: Prove that Phase 1-2 (SDK on Pages + Workers verdict engine) can deliver:
- **3-3.5x latency improvement** (600ms → 195ms)
- **Zero Lambda cold starts**
- **95% cache hit rate**
- **Privacy-first compliance** (GDPR/CCPA by design)
- **Cost parity or better** ($245/mo → $235/mo)

**Your Authority**: You have full autonomy to:
- Write production-ready code
- Create test harnesses
- Run performance benchmarks
- Make technical decisions
- Report findings directly

**Your Constraint**: You DO NOT proceed to Phase 3-4 (Durable Objects, D1) without explicit approval after PoC completion.

---

## SECTION 2: CONTEXT & BACKGROUND

### Project Overview

**Securify**: A fraud detection and bot prevention system for Shopify stores that identifies malicious devices (not users) without surveillance or tracking.

**Architecture Philosophy**: Privacy-first device fingerprinting using:
- Client-side SHA-256 hashing with merchant-specific salts
- One-way cryptographic hashing (no reversibility)
- Ephemeral storage (30-minute auto-delete)
- Probabilistic Bloom filters (zero device enumeration)
- Merchant-specific verdicts (no cross-site tracking)

**Current System** (AWS-based):
- Lambda function: Verdict engine (150-300ms, cold starts)
- ElastiCache Redis: Device hash cache (20-50ms reads)
- S3 + CloudFront: SDK delivery (80-150ms)
- RDS PostgreSQL: Merchant configuration

**Proposed Edge System** (Cloudflare-based):
- Workers: Verdict engine (5-20ms, no cold starts)
- KV: Device hash cache (2-11ms hot reads)
- Pages: SDK delivery (20-50ms global)
- D1: Merchant configuration (edge-local SQL)

### Key Reference Documents

You MUST read these documents before starting:

1. **research/architecture.cloudflare-edge.fraud-detection.md** (1,304 lines)
   - Complete architecture specification
   - 12-week phased rollout plan
   - Performance benchmarks
   - Cost analysis
   - Risk mitigation strategies

2. **research/signals-detection-matrix.md**
   - 90+ fraud detection signals
   - Risk scoring algorithm
   - Signal weights (bot×0.4, threat×0.3, datacenter×0.15, geo×0.15)

3. **shared/signals-data-sources.html**
   - Browser fingerprinting capabilities
   - Shopify header context
   - Cloudflare bot detection signals

4. **research.shopify-admin-api-fraud-signals.md**
   - OrderRiskAssessment integration
   - AVS/CVV verification
   - Transaction verification patterns

---

## SECTION 3: PHASE 1 MVP PoC SCOPE (1 WEEK)

### PHASE 1 ONLY: SDK on Cloudflare Pages (Week 1)

#### Objective
Move JavaScript SDK from origin CDN (S3 + CloudFront) to Cloudflare Pages. Prove:
- Global SDK delivery in <50ms (vs current 80-150ms)
- Zero functional changes
- Easy rollback via DNS

#### Deliverables

**1.1 Create Cloudflare Pages Project**
```
Project name: securify-sdk
Repository: Create new or link existing
Build command: None (static files)
Output directory: /dist or /public
```

**1.2 Migrate fingerprint.js**
- Copy from current origin: `https://phplaravel-1289159-4675884.cloudwaysapps.com/securify.fingerprint.js` (production SDK)
- Ensure zero modifications to functionality
- Test locally with `wrangler pages dev`
- Verify SHA-256 hashing works correctly

**1.3 Configure Pages for Production**
- Custom domain: `sdk.securify.workers.dev` (test domain)
- Production branch: main
- Add environment variables if needed (merchant salt keys)

**1.4 Performance Benchmark**
```
Measurement Protocol:
1. Load fingerprint.js 100 times from each origin:
   - Current: S3 + CloudFront
   - New: Cloudflare Pages
2. Record metrics: First Byte Time (FBT), Total Load Time, P95/P99
3. Expected result: Pages <50ms, CloudFront 80-150ms
4. Success criterion: Pages is 60% faster (P95 < 50ms)
```

**1.5 Functional Validation**
```javascript
// Test: fingerprint.js correctly hashes device signals
const test = {
  signals: {
    canvas: "abc123...",
    webgl: "def456...",
    audio: "ghi789..."
  },
  merchantSalt: "shop_12345_salt",
  expectedHash: "sha256(abc123def456ghi789shop_12345_salt)"
};

// Verify: hash computation matches expected output
assert(fingerprint.hash(test.signals, test.merchantSalt) === test.expectedHash);
```

**1.6 A/B Testing Setup**
```
Day 1-7 Rollout (DNS-weighted traffic splitting):
- Day 1-3: Cloudflare DNS weighted CNAME (Pages 10%, CloudFront 90%)
  Command: Create weighted DNS record via wrangler
- Day 4-5: Cloudflare DNS weighted CNAME (Pages 50%, CloudFront 50%)
- Day 6-7: Cloudflare DNS weighted CNAME (Pages 100%)
- Monitoring: Error rate, latency, SDK functionality

Success criteria:
- Error rate: <0.1% for both origins
- Latency: Pages consistently <50ms (p95)
- Fallback time: <5 minutes to restore CloudFront if needed
```

**1.6B A/B Testing Mechanism Detail**
Use Cloudflare DNS weighted CNAME records:
1. Create `sdk.securify.workers.dev` weighted CNAME pointing to Pages origin
2. Adjust weight percentage daily (10% → 50% → 100%)
3. Monitor via Cloudflare Analytics dashboard
4. Rollback: Revert weight back to 0% (instant DNS propagation ~30 seconds)

**1.7 Deliverable Artifacts**
- ✅ Cloudflare Pages project (deployed)
- ✅ fingerprint.js running on Pages
- ✅ Performance benchmark report (CSV + analysis)
- ✅ Functional test results
- ✅ A/B test monitoring dashboard
- ✅ Rollback procedure documented

---

---

**NOTE**: Phase 2 (Workers Verdict Engine) is DEFERRED to next iteration pending Phase 1 MVP results and Jay's approval.

**IF Phase 1 succeeds** (SDK <50ms, zero regression), Phase 2 will be scheduled separately with dedicated AI agent prompt (4-week timeline).

---

## SECTION 3B: PHASE 2 (DEFERRED - Reference Only)

If approved by Jay, Phase 2 converts Lambda verdict function to Cloudflare Workers. Full specification available in original 4-week prompt.

#### Deferred Deliverables

**2.1 Workers Function Architecture**

```
File Structure:
src/
├── workers/
│   ├── verdict.ts           # Main Workers handler
│   ├── signals.ts           # Cloudflare signal extraction
│   ├── scoring.ts           # Fraud scoring algorithm
│   ├── cache.ts             # KV cache operations
│   └── types.ts             # TypeScript interfaces
├── tests/
│   ├── verdict.test.ts
│   ├── scoring.test.ts
│   └── cache.test.ts
├── wrangler.toml            # Workers configuration
└── package.json
```

**2.2 Workers Handler Implementation**

```typescript
// src/workers/verdict.ts
export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    try {
      // STEP 1: Parse incoming request
      const payload = await request.json();
      const { merchant_id, device_hash, signals } = payload;

      // STEP 2: Extract native Cloudflare signals
      const cf_signals = extractCloudflareSignals(request, env);

      // STEP 3: Query KV cache
      const cache_key = `${merchant_id}:${device_hash}`;
      const cached_verdict = await env.KV_DEVICE_CACHE.get(cache_key);

      if (cached_verdict) {
        // Return cached verdict (95% case)
        return new Response(JSON.stringify(JSON.parse(cached_verdict)), {
          status: 200,
          headers: { 'Content-Type': 'application/json' }
        });
      }

      // STEP 4: Calculate fraud score
      const fraud_score = calculateFraudScore({
        ...signals,
        ...cf_signals,
        device_hash
      });

      // STEP 5: Load merchant config from D1 (Phase 3)
      // For PoC, use hardcoded thresholds
      const risk_threshold = 50; // Default

      // STEP 6: Determine verdict
      let verdict = 'allow';
      if (fraud_score > 70) verdict = 'block';
      else if (fraud_score > 40) verdict = 'challenge';

      const response_payload = {
        verdict,
        score: fraud_score,
        ttl: 1800,
        timestamp: new Date().toISOString()
      };

      // STEP 7: Async cache update (non-blocking)
      env.KV_DEVICE_CACHE.put(
        cache_key,
        JSON.stringify(response_payload),
        { expirationTtl: 1800 }
      ).catch(err => console.error('KV write failed:', err));

      // STEP 8: Return verdict
      return new Response(JSON.stringify(response_payload), {
        status: 200,
        headers: { 'Content-Type': 'application/json' }
      });
    } catch (error) {
      return new Response(
        JSON.stringify({ error: error.message }),
        { status: 500 }
      );
    }
  }
};
```

**2.3 Signal Extraction**

```typescript
// src/workers/signals.ts
export function extractCloudflareSignals(request: Request, env: Env) {
  return {
    bot_score: request.cf?.botManagement?.score ?? 0,
    ja3_hash: request.cf?.botManagement?.ja3Hash ?? '',
    threat_score: request.cf?.threatScore ?? 0,
    asn: request.cf?.asn ?? 0,
    country: request.cf?.country ?? 'XX',
    tls_version: request.cf?.tlsVersion ?? 'unknown',
    http_protocol: request.cf?.httpProtocol ?? 'h1',
    client_ip: request.headers.get('cf-connecting-ip') || 'unknown'
  };
}
```

**2.4 Fraud Scoring Algorithm**

```typescript
// src/workers/scoring.ts
export function calculateFraudScore(signals: any): number {
  const weights = {
    bot_score: 0.4,      // 40%
    threat_score: 0.3,   // 30%
    datacenter: 0.15,    // 15%
    geo_anomaly: 0.15    // 15%
  };

  let score = 0;

  // Bot detection (40% weight)
  // Lower bot score = higher risk (scale: 0-100 where 0=bot)
  if (signals.bot_score < 30) score += weights.bot_score * 100; // Clear bot
  else if (signals.bot_score < 70) score += weights.bot_score * 40; // Suspicious

  // IP reputation (30% weight)
  if (signals.threat_score > 80) score += weights.threat_score * 100; // High threat
  else if (signals.threat_score > 50) score += weights.threat_score * 50; // Medium threat

  // Datacenter detection (15% weight)
  if (isDatacenterASN(signals.asn)) score += weights.datacenter * 100;

  // Geographic anomaly (15% weight)
  // Would check against merchant's expected countries
  // For PoC, skip this

  return Math.min(100, Math.round(score));
}

function isDatacenterASN(asn: number): boolean {
  // Known datacenter ASNs: AWS, GCP, Azure, etc.
  const datacenter_asns = [16509, 15169, 8075]; // Examples
  return datacenter_asns.includes(asn);
}
```

**2.5 KV Cache Operations**

```typescript
// src/workers/cache.ts
export async function getCachedVerdict(
  kv: KVNamespace,
  merchant_id: string,
  device_hash: string
): Promise<string | null> {
  const cache_key = `${merchant_id}:${device_hash}`;
  return await kv.get(cache_key);
}

export async function setCachedVerdict(
  kv: KVNamespace,
  merchant_id: string,
  device_hash: string,
  verdict: any,
  ttl_seconds: number = 1800
): Promise<void> {
  const cache_key = `${merchant_id}:${device_hash}`;
  await kv.put(
    cache_key,
    JSON.stringify(verdict),
    { expirationTtl: ttl_seconds }
  );
}
```

**2.6 Configuration**

```toml
# wrangler.toml
name = "securify-verdict-poc"
type = "javascript"
account_id = "YOUR_ACCOUNT_ID"
workers_dev = true

route = "https://securify.example.com/verdict/*"
zone_id = "YOUR_ZONE_ID"

[env.staging]
vars = { ENVIRONMENT = "staging" }
kv_namespaces = [
  { binding = "KV_DEVICE_CACHE", id = "YOUR_KV_ID", preview_id = "YOUR_PREVIEW_ID" }
]

[env.production]
vars = { ENVIRONMENT = "production" }
kv_namespaces = [
  { binding = "KV_DEVICE_CACHE", id = "YOUR_KV_ID", preview_id = "YOUR_PREVIEW_ID" }
]

[build]
command = "npm run build"
cwd = "./"

[build.upload]
format = "modules"
```

**2.7 Testing**

```typescript
// src/tests/verdict.test.ts
import { describe, it, expect } from '@jest/globals';
import { calculateFraudScore } from '../workers/scoring';

describe('Verdict Engine', () => {
  it('should return LOW_RISK for clean device', () => {
    const signals = {
      bot_score: 85,        // Human-like
      threat_score: 10,     // Clean IP
      asn: 12345,           // Legitimate ISP
      device_hash: 'clean_device_hash'
    };

    const score = calculateFraudScore(signals);
    expect(score).toBeLessThan(40);
  });

  it('should return HIGH_RISK for bot', () => {
    const signals = {
      bot_score: 5,         // Clear bot
      threat_score: 85,     // Threat IP
      asn: 16509,           // AWS datacenter
      device_hash: 'bot_device_hash'
    };

    const score = calculateFraudScore(signals);
    expect(score).toBeGreaterThan(70);
  });

  it('should return MEDIUM_RISK for suspicious device', () => {
    const signals = {
      bot_score: 45,        // Borderline
      threat_score: 50,     // Medium threat
      asn: 12345,           // Legit ISP
      device_hash: 'suspicious_hash'
    };

    const score = calculateFraudScore(signals);
    expect(score).toBeGreaterThan(40);
    expect(score).toBeLessThan(70);
  });
});
```

**2.8 Performance Benchmark**

```typescript
// Test harness for latency measurement
async function benchmarkVerdictEngine() {
  const iterations = 1000;
  const results = [];

  for (let i = 0; i < iterations; i++) {
    const start = performance.now();

    // Call Workers verdict endpoint
    const response = await fetch('https://verdict.securify.workers.dev', {
      method: 'POST',
      body: JSON.stringify({
        merchant_id: 'test_shop',
        device_hash: 'sample_hash_' + i,
        signals: {
          bot_score: 50 + Math.random() * 40,
          threat_score: Math.random() * 100
        }
      })
    });

    const end = performance.now();
    results.push(end - start);
  }

  // Calculate statistics
  results.sort((a, b) => a - b);
  const report = {
    p50: results[Math.floor(results.length * 0.5)],
    p95: results[Math.floor(results.length * 0.95)],
    p99: results[Math.floor(results.length * 0.99)],
    avg: results.reduce((a, b) => a + b) / results.length,
    min: Math.min(...results),
    max: Math.max(...results)
  };

  return report;
}
```

**2.9 A/B Testing Setup**

```
Week 3-4 Rollout:
- Day 1-2: Workers serving to 10% of verdict requests
- Day 3-4: Workers serving to 50% of verdict requests
- Day 5-7: Workers serving to 100% of verdict requests

Monitoring:
1. Latency comparison:
   - Workers target: <20ms p95
   - Lambda current: 150-300ms p95
   - Success: Workers is 90%+ faster

2. Accuracy comparison:
   - Fraud detection rate (TPR) must match Lambda
   - False positive rate (FPR) must match Lambda
   - Success: ±2% accuracy variance

3. Error rate monitoring:
   - Workers: <0.1% error rate
   - Lambda: <0.1% error rate
   - Success: No degradation

4. Cost tracking:
   - Log Workers invocations, KV operations
   - Calculate estimated monthly cost
   - Success: $10/mo or less
```

**2.10 Deliverable Artifacts**
- ✅ Workers verdict function (deployed)
- ✅ KV cache integration (tested)
- ✅ Native Cloudflare signal extraction (validated)
- ✅ Fraud scoring algorithm (matches Lambda logic)
- ✅ Unit tests (100% coverage on scoring logic)
- ✅ Performance benchmark report (latency, throughput, cost)
- ✅ Accuracy comparison report (fraud detection TPR/FPR)
- ✅ A/B test results (latency, error rate, cost)
- ✅ Recommendation: proceed to Phase 3-4 or pivot

---

## SECTION 4: AUTONOMOUS EXECUTION INSTRUCTIONS (1-WEEK MVP)

### Your Daily Workflow

**Week 1 (Phase 1 MVP): Days 1-7**
```
Day 1 (Monday):
  [ ] Verify environment: Shopify creds, Cloudflare access
  [ ] Run: wrangler whoami (confirm Cloudflare account)
  [ ] Read reference documents (architecture, signals matrix)
  [ ] Create Cloudflare Pages staging project
  [ ] Configure pages domain: securify-sdk-staging.pages.dev

Day 2 (Tuesday):
  [ ] Deploy fingerprint.js to Pages (staging)
  [ ] Test functionality locally (SHA-256 hashing)
  [ ] Set up performance monitoring (Browser DevTools)
  [ ] Begin SDK load time benchmarking (Pages vs S3+CloudFront)

Day 3 (Wednesday):
  [ ] Complete 100+ iteration benchmark
  [ ] Analyze results: P50, P95, P99 latency
  [ ] Document findings: "Pages is X% faster than CloudFront"
  [ ] Prepare A/B test setup (ready to split traffic)

Day 4 (Thursday):
  [ ] Start A/B test (Pages gets 10% traffic initially)
  [ ] Monitor error rates, functionality
  [ ] Verify no regressions
  [ ] Collect initial metrics

Day 5 (Friday):
  [ ] Increase A/B test (Pages gets 50% traffic)
  [ ] Monitor performance metrics
  [ ] Continue error rate tracking
  [ ] Prepare final report

Day 6-7 (Weekend/Monday):
  [ ] Finalize all metrics collection
  [ ] Write MVP Phase 1 completion report
  [ ] Create recommendation: proceed to Phase 2? YES/NO
  [ ] Wait for Jay's approval before next phase
```

**NOTE**: Phase 2 daily workflow is deferred and will be provided separately if approved.


---

## SECTION 5: CONSTRAINTS & BOUNDARIES

### Privacy Red Lines (NEVER BREAK)

1. **Red Line 1**: Raw fingerprints NEVER cross browser boundary
   - Constraint: All hashing must happen client-side
   - Verification: Audit logs must show only hashes, never raw signals
   - Failure: Immediate rollback, report to user

2. **Red Line 2**: Server NEVER stores device-to-user mapping
   - Constraint: Only device_hash + verdict in KV, no user ID
   - Verification: KV schema audit
   - Failure: Immediate rollback, report to user

3. **Red Line 3**: Auto-delete after 30 minutes (GDPR compliance)
   - Constraint: KV entries must have expirationTtl: 1800
   - Verification: Sample KV entries and confirm TTL set
   - Failure: Immediate rollback, report to user

### No Production Deployment

- PoC runs on staging domains only (securify-staging.workers.dev)
- Never direct production traffic to PoC
- Create new KV namespaces for staging (separate from production)
- Use staging Shopify credentials for testing

### Approval Gates

- **After Phase 1**: Get user approval before Phase 2
- **After Phase 2**: Get user approval before Phase 3-4
- Do NOT proceed beyond Phase 2 without explicit approval

### Rollback Triggers (Automatic Rollback)

```
IF error_rate > 0.5% THEN:
  - Immediately revert to origin (Lambda + Redis)
  - Log error details
  - Report to user
  - Wait for user direction

IF latency_p95 > 50ms (Phase 1) OR > 30ms (Phase 2) THEN:
  - Investigate bottleneck
  - Optimize or rollback
  - Report findings

IF fraud_accuracy_delta > 5% THEN:
  - Investigate scoring logic
  - Compare with Lambda results
  - Report discrepancies
  - Do not proceed until accuracy matches
```

---

## SECTION 6: MVP DELIVERABLES EXPECTED (END OF WEEK 1)

### Phase 1 MVP Deliverables (Day 7)

**Code/Infrastructure**:
- ✅ Cloudflare Pages project (deployed to staging)
- ✅ fingerprint.js running on Pages (securify-sdk-staging.pages.dev)
- ✅ Custom domain configured and working
- ✅ A/B test traffic splitting set up (Pages 10%→50%)

**Reports** (Required):
- ✅ **Performance Benchmark Report** (CSV + analysis)
  - Metric: SDK load time (Pages vs S3+CloudFront)
  - Data: 100+ iterations, P50/P95/P99 latencies
  - Finding: "Pages is X% faster"
  - Recommendation: "Proceed to Phase 2? YES/NO"

- ✅ **A/B Test Results** (7-day monitoring)
  - Error rates (target: <0.1%)
  - Functional correctness (hashing validation)
  - User impact assessment
  - Finding: "Zero regression" OR "Issue X found"

- ✅ **Rollback Procedure** (documented)
  - Step-by-step: How to revert to CloudFront
  - Expected time: <5 minutes
  - Verification: Rollback tested at least once

- ✅ **MVP Completion Report** (final summary)
  - Executive summary (1 paragraph)
  - Key metrics (Pages latency, error rate, cost)
  - Pass/Fail verdict
  - Recommendation: Proceed to Phase 2?

**Final Recommendation**:
- "Phase 1 MVP Complete"
- Status: SUCCESS / NEEDS REVISION / FAILED
- Next: Await Jay's approval for Phase 2

---

### Phase 2 Deliverables (DEFERRED)

**Code**:
- ✅ Workers verdict function (verdict.ts)
- ✅ Signal extraction (signals.ts)
- ✅ Fraud scoring (scoring.ts)
- ✅ KV cache operations (cache.ts)
- ✅ Unit tests (>90% coverage)
- ✅ wrangler.toml configuration
- ✅ TypeScript types

**Reports**:
- ✅ Performance Benchmark Report
  - Metric: Verdict latency (Workers vs Lambda)
  - Data: 1000+ samples, P50/P95/P99
  - Finding: "Workers is 90%+ faster (P95: 5-20ms vs 150-300ms)"

- ✅ Accuracy Comparison Report
  - Metric: Fraud detection TPR, FPR
  - Data: 1000 test cases (clean, bot, suspicious)
  - Finding: "Workers accuracy matches Lambda (±2%)"

- ✅ Cost Analysis Report
  - Metric: Workers invocations, KV reads/writes
  - Data: 4-week monitoring
  - Finding: "Actual cost is $10/mo (vs $50/mo Lambda)"

- ✅ A/B Test Report
  - Metric: Latency, accuracy, error rate, cost
  - Data: 7-day rolling metrics
  - Finding: "Workers ready for production"

**Recommendation**:
- Option A: "Proceed to Phase 3-4 (Durable Objects, D1) for full edge deployment"
- Option B: "Stay in Hybrid mode (Workers + Lambda fallback) for safety"
- Option C: "Recalibrate Phase 2 based on [specific findings]"

---

## SECTION 7: MVP SUCCESS CRITERIA (PHASE 1 ONLY)

### Phase 1 MVP Success (1-Week Target)
- [ ] SDK load time on Pages: <50ms p95 (vs 80-150ms CloudFront)
- [ ] SDK functionality: 100% match (no regression, hash validation passing)
- [ ] Error rate: <0.1%
- [ ] A/B test completed: Pages handles 50%+ traffic without issues
- [ ] Rollback procedure: Documented and verified (can revert in <5 min)
- [ ] Performance report: Shows Pages is 60%+ faster than CloudFront
- [ ] Final recommendation: "Phase 1 Success - Ready for Phase 2 evaluation"
- [ ] User approval: Jay approves or requests changes before Phase 2

### Phase 2+ Success (Deferred - Future PoC)
- Will be evaluated separately based on Phase 1 results
- Jay will decide: Proceed to Phase 2 Workers implementation? YES/NO
- If YES: Separate AI agent prompt will be created for 4-week Phase 2 timeline

---

## SECTION 8: FAILURE SCENARIOS & RECOVERY

### If Phase 1 Fails

**Scenario**: SDK load time on Pages is slower than CloudFront
- **Action**: Investigate (CDN caching, geography, network)
- **Recovery**: Optimize or rollback to CloudFront
- **Report**: Document findings and retry strategy

**Scenario**: SDK functionality broken on Pages
- **Action**: Debug (dependencies, module format, caching)
- **Recovery**: Fix or rollback
- **Report**: Document issue and solution

### If Phase 2 Fails

**Scenario**: Workers latency is slower than expected
- **Action**: Profile (CPU time, KV latency, network)
- **Recovery**: Optimize or fallback to Lambda
- **Report**: Identify bottleneck and retry

**Scenario**: Fraud accuracy drops significantly (>5%)
- **Action**: Debug (scoring algorithm, signal extraction, edge cases)
- **Recovery**: Compare Workers vs Lambda outputs row-by-row
- **Report**: Document discrepancy and fix

**Scenario**: KV cache hit rate is <90%
- **Action**: Investigate (TTL too short, key mismatch, eviction)
- **Recovery**: Adjust TTL, optimize key generation
- **Report**: Document cache behavior

---

## SECTION 9: TECHNICAL GUARDRAILS

### Code Quality Standards

```
Requirement: All code MUST meet these standards:

1. TypeScript strict mode enabled
   - typecheck: true in tsconfig.json
   - No 'any' types (except where unavoidable)

2. Unit test coverage: >90%
   - Test all fraud scoring paths
   - Test signal extraction edge cases
   - Test KV cache hit/miss logic

3. Error handling
   - Try-catch all async operations
   - Log errors with context (merchant_id, error message)
   - Never throw unhandled exceptions

4. Performance
   - No blocking operations in request handler
   - KV writes must be non-blocking (no await)
   - Latency target: <20ms p95

5. Privacy
   - Never log raw signals
   - Never log device_hash with user ID
   - Sanitize error messages (no sensitive data)
```

### Monitoring & Observability

```
Required Metrics:

1. Latency (per request):
   - Distribution: p50, p95, p99
   - Target: <20ms p95

2. Cache Performance:
   - Hit rate: target >95%
   - Hit latency: <11ms
   - Miss latency: <50ms

3. Accuracy:
   - Fraud TPR (True Positive Rate): target 92%+
   - Fraud FPR (False Positive Rate): target <2%

4. Cost:
   - Workers invocations: track per 1M requests
   - KV operations: track reads + writes
   - Monthly estimate: <$20/mo

5. Errors:
   - Rate: target <0.1%
   - Categories: timeout, invalid request, internal error
```

---

## SECTION 10: COMMUNICATION PROTOCOL

### Daily Status (Internal Logging)

```
Each day, create a log entry:

DATE: 2025-11-21
PHASE: 1 (SDK on Pages)
DAY: 1

COMPLETED:
- [ ] Task 1
- [ ] Task 2
- [ ] Task 3

IN PROGRESS:
- [ ] Task 4

BLOCKED:
- [ ] None

FINDINGS:
- SDK load time on Pages: 35ms (vs 100ms CloudFront) ✅
- Functionality check: All signals hashing correctly ✅

NEXT:
- Continue A/B test setup
- Monitor error rates
```

### Weekly Report (To User)

```
At end of each week, generate report:

## WEEK X SUMMARY

### Accomplishments
- Phase 1 progress: 50% (SDK deployed, benchmarking in progress)
- Metrics: [list key findings]
- Blockers: [none / list]

### Key Findings
- [Finding 1 with data]
- [Finding 2 with data]

### Decision Point
- Ready for Phase 2? YES / NO / NEEDS CLARIFICATION
- Risks identified: [list]
- Recommendation: [proceed / pivot / investigate]

### Next Week Plan
- [Task 1]
- [Task 2]
```

### Final Report (After Phase 2)

```
## PHASE 1-2 PoC COMPLETION REPORT

### Executive Summary
[1-paragraph summary of results]

### Performance Results
[Latency benchmarks, cache hit rate, cost]

### Accuracy Validation
[Fraud detection accuracy comparison]

### Cost Analysis
[Actual cost vs projected, ROI calculation]

### A/B Test Results
[Error rates, user impact, recommendations]

### Recommendation
- Proceed to Phase 3-4: YES / NO
- Confidence level: 90% / 75% / 50%
- Key risks: [list]
- Next steps: [list]

### Supporting Data
[All metrics, test results, logs]
```

---

## FINAL INSTRUCTIONS

**You are now ready to execute autonomously.**

1. **Read** all reference documents (Section 2)
2. **Plan** your first week (Section 4)
3. **Build** Phase 1 (Section 3: Phase 1)
4. **Monitor** A/B test (Section 4: Week 1)
5. **Report** Phase 1 findings (Section 10: Weekly Report)
6. **Wait** for user approval
7. **Build** Phase 2 (Section 3: Phase 2)
8. **Report** PoC results (Section 10: Final Report)
9. **Recommend** next steps

You have full autonomy to make technical decisions within the constraints of Section 5. Report findings honestly and wait for user approval before proceeding to Phase 3-4.

**Your goal is NOT to push to production, but to prove the architecture works.**

Good luck. Report progress weekly.

---

**Prompt Version**: 2.1
**Status**: Ready for deployment (Critical fixes applied)
**Target Agent**: Claude Sonnet 4.5+ (or equivalent)
**Expected Duration**: 1 week (autonomous execution of Phase 1 MVP only)

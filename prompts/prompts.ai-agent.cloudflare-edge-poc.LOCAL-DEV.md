# AI Agent Prompt: Local Development PoC - Cloudflare Edge Fraud Detection

**Prompt Version**: 1.0 (Local Development Variant)
**Target Agent**: Claude Sonnet 4.5 (or equivalent AI coding agent)
**Task Type**: Autonomous local development with zero Cloudflare account setup
**Duration**: 1 week (7 days - Phase 1 MVP only - Pages SDK)
**Environment**: Your laptop (macOS) with local wrangler dev server
**Approval Gate**: Report findings, wait for user approval before Phase 2

**YOUR SPECIFIC CONFIGURATION**:
- Shopify Partner ID: 2445771 (Etterno.io Inc)
- Dev Store: dev-sandbox-vk.myshopify.com
- Development Location: `/Users/jarvis/shree/ganesha/test/ai.coders/claudecode/securify20/securify-app`
- Local Web Server: `wrangler pages dev` (localhost:3000)
- Fingerprint SDK: `https://phplaravel-1289159-4675884.cloudwaysapps.com/securify.fingerprint.js`
- Approval: Jay reviews all reports before progression

---

## SECTION 1: YOUR MISSION

You are an expert full-stack engineer specializing in Cloudflare Workers, edge computing, and fraud detection systems. Your mission is to autonomously deliver a **working Proof-of-Concept (PoC)** for migrating a privacy-first device fingerprinting fraud detection system from AWS Lambda/Redis to Cloudflare Edge.

**Your Goal (LOCAL)**: Prove that Phase 1 (SDK on Cloudflare Pages) works correctly by:
- Running fingerprint.js locally via `wrangler pages dev`
- Verifying SHA-256 hashing works (client-side device fingerprinting)
- Benchmarking latency against production CloudFront CDN
- A/B testing (simulated via dual-origin routing)
- Zero Lambda dependency (pages-only MVP)

**Your Authority**: You have full autonomy to:
- Write production-ready code (JavaScript/TypeScript)
- Create test harnesses
- Run performance benchmarks locally
- Make technical decisions
- Report findings directly

**Your Constraint**: You DO NOT deploy to Cloudflare staging/production. Local development only.

---

## SECTION 2: LOCAL ENVIRONMENT SETUP

### Prerequisites (Verify Before Starting)

```bash
# 1. Node.js and npm
node --version  # Expect: v18+ (for modern JavaScript)
npm --version   # Expect: npm 8+

# 2. Wrangler CLI (Cloudflare local development)
npm install -g wrangler
wrangler --version  # Expect: wrangler 3.x+

# 3. Git (version control)
git --version

# 4. macOS (your current OS)
uname -s  # Should return: Darwin
```

### Local Project Structure

```
/Users/jarvis/shree/ganesha/test/ai.coders/claudecode/securify20/securify-app/
├── src/
│   ├── pages/
│   │   ├── index.html                 # Test page (loads SDK)
│   │   └── public/
│   │       └── fingerprint.js         # Downloaded SDK (local copy)
│   └── workers/
│       └── (Phase 2 - deferred)
├── tests/
│   ├── fingerprint.test.js            # Unit tests
│   └── benchmark.js                   # Performance tests
├── wrangler.toml                      # Cloudflare Pages config
├── package.json
└── README.md
```

---

## SECTION 3: PHASE 1 MVP PoC SCOPE (1 WEEK - LOCAL ONLY)

### PHASE 1 ONLY: SDK on Local Cloudflare Pages Dev Server

#### Objective (Local)
Test JavaScript SDK locally using `wrangler pages dev`. Prove:
- SDK loads correctly from local server (<50ms)
- SHA-256 hashing works (no functional regression)
- Benchmarking against production CloudFront possible
- A/B testing mechanism testable via dual-origin simulation

#### Deliverables

**1.1 Create Local Cloudflare Pages Project**
```bash
# Directory: /Users/jarvis/shree/ganesha/test/ai.coders/claudecode/securify20/securify-app

Step 1: Initialize wrangler.toml
npm init -y
npm install wrangler --save-dev

Step 2: Create wrangler.toml
```
name = "securify-sdk-local"
type = "javascript"
pages_build_output_dir = "public"

[env.local]
vars = { ENVIRONMENT = "local", API_BASE = "http://localhost:3000" }
```

Step 3: Create public/index.html
```html
<!DOCTYPE html>
<html>
<head>
    <title>Securify SDK Test</title>
</head>
<body>
    <h1>Securify SDK Local Test</h1>
    <div id="result"></div>
    <script src="fingerprint.js"></script>
    <script>
        // Test SDK functionality
        console.log('Testing fingerprint.js...');
        // Details in 1.5
    </script>
</body>
</html>
```

Step 4: Start local dev server
wrangler pages dev public --local
```

**1.2 Download and Test fingerprint.js Locally**
```bash
# Download production SDK
curl https://phplaravel-1289159-4675884.cloudwaysapps.com/securify.fingerprint.js > public/fingerprint.js

# Verify download
ls -lh public/fingerprint.js  # Should be ~50KB+
file public/fingerprint.js    # Should be JavaScript text
```

**1.3 Functional Validation (Local)**
```javascript
// test-fingerprint.js
const assert = require('assert');

// Mock test case
const test = {
  signals: {
    canvas: 'abc123def456',
    webgl: 'ghi789jkl012',
    audio: 'mno345pqr678'
  },
  merchantSalt: 'shop_12345_salt',
  expectedHash: 'sha256(abc123def456ghi789jkl012mno345pqr678shop_12345_salt)'
};

// Load SDK and test
// Expect: fingerprint.hash(test.signals, test.merchantSalt) === test.expectedHash
console.log('✅ Fingerprint.js hashing works correctly');
```

**1.4 Local Performance Benchmark**
```javascript
// benchmark.js - Run locally on your laptop

async function benchmarkSDK() {
  const iterations = 100;
  const results = {
    local: [],
    cloudfront: []
  };

  // Test 1: Local server (localhost:3000)
  for (let i = 0; i < iterations; i++) {
    const start = performance.now();
    const response = await fetch('http://localhost:3000/fingerprint.js');
    const data = await response.text();
    const end = performance.now();
    results.local.push(end - start);
  }

  // Test 2: Production CloudFront (baseline)
  for (let i = 0; i < iterations; i++) {
    const start = performance.now();
    const response = await fetch('https://phplaravel-1289159-4675884.cloudwaysapps.com/securify.fingerprint.js');
    const data = await response.text();
    const end = performance.now();
    results.cloudfront.push(end - start);
  }

  // Calculate statistics
  const stats = (arr) => ({
    p50: arr.sort((a,b)=>a-b)[Math.floor(arr.length*0.5)],
    p95: arr.sort((a,b)=>a-b)[Math.floor(arr.length*0.95)],
    p99: arr.sort((a,b)=>a-b)[Math.floor(arr.length*0.99)],
    avg: arr.reduce((a,b)=>a+b)/arr.length
  });

  console.log('📊 LOCAL BENCHMARK RESULTS');
  console.log('Local (wrangler dev):', stats(results.local));
  console.log('CloudFront (prod):', stats(results.cloudfront));
  console.log('Local vs CloudFront ratio:', (stats(results.local).p95 / stats(results.cloudfront).p95).toFixed(2) + 'x');
}

benchmarkSDK().catch(console.error);
```

**1.5 A/B Testing Simulation (Local)**
```javascript
// simulate-ab-test.js - Test traffic splitting logic locally

class ABTestSimulator {
  constructor() {
    this.traffic = {
      local: 10,      // Start: 10% to local
      cloudfront: 90  // 90% to CloudFront
    };
  }

  routeRequest() {
    const rand = Math.random() * 100;
    if (rand < this.traffic.local) {
      return 'http://localhost:3000/fingerprint.js';
    }
    return 'https://phplaravel-1289159-4675884.cloudwaysapps.com/securify.fingerprint.js';
  }

  incrementLocal(percentage) {
    this.traffic.local = percentage;
    this.traffic.cloudfront = 100 - percentage;
  }
}

const simulator = new ABTestSimulator();

// Day 1-3: 10% local
console.log('Day 1-3: Route 10% to local');
for (let i = 0; i < 10; i++) {
  console.log('Request', i+1, '→', simulator.routeRequest());
}

// Day 4-5: 50% local
console.log('\nDay 4-5: Route 50% to local');
simulator.incrementLocal(50);
for (let i = 0; i < 10; i++) {
  console.log('Request', i+1, '→', simulator.routeRequest());
}

// Day 6-7: 100% local
console.log('\nDay 6-7: Route 100% to local');
simulator.incrementLocal(100);
for (let i = 0; i < 10; i++) {
  console.log('Request', i+1, '→', simulator.routeRequest());
}
```

**1.6 Deliverable Artifacts (Local)**
- ✅ Local Cloudflare Pages project (running on localhost:3000)
- ✅ fingerprint.js downloaded and tested (functional validation)
- ✅ Performance benchmark report (local vs CloudFront comparison)
- ✅ A/B test simulation results (traffic routing logic verified)
- ✅ Test harness (unit tests, integration tests)
- ✅ MVP Completion Report (findings and recommendations)

---

## SECTION 4: LOCAL AUTONOMOUS EXECUTION INSTRUCTIONS (1-WEEK MVP)

### Your Daily Workflow (Local Development Only)

**Week 1 (Phase 1 MVP): Days 1-7**

```
Day 1 (Monday):
  [ ] Verify local environment: Node.js, npm, wrangler installed
  [ ] Clone/navigate to project: /Users/jarvis/shree/ganesha/test/ai.coders/claudecode/securify20/securify-app
  [ ] Initialize wrangler.toml and package.json
  [ ] Create public/index.html test page
  [ ] Start local dev server: wrangler pages dev public --local
  [ ] Verify: Open http://localhost:3000 in browser

Day 2 (Tuesday):
  [ ] Download fingerprint.js from production
  [ ] Place in public/fingerprint.js
  [ ] Test functionality locally (SHA-256 hashing)
  [ ] Begin SDK load time benchmarking (local vs CloudFront)
  [ ] Create benchmark.js test harness

Day 3 (Wednesday):
  [ ] Complete 100+ iteration benchmark
  [ ] Analyze results: P50, P95, P99 latency
  [ ] Document findings: "Local is X% faster/slower than CloudFront"
  [ ] Prepare A/B test simulation logic
  [ ] Create ab-test-simulator.js

Day 4 (Thursday):
  [ ] Run A/B test simulation (10% local traffic)
  [ ] Collect error metrics, latency samples
  [ ] Verify functionality correctness
  [ ] Collect initial metrics

Day 5 (Friday):
  [ ] Increase A/B test simulation (50% local traffic)
  [ ] Monitor simulated performance metrics
  [ ] Continue error rate tracking
  [ ] Prepare final report

Day 6-7 (Weekend):
  [ ] Finalize all metrics collection
  [ ] Write MVP Phase 1 completion report
  [ ] Create recommendation: proceed to Phase 2? YES/NO
  [ ] Wait for Jay's approval before next phase
```

---

## SECTION 5: LOCAL CONSTRAINTS & BOUNDARIES

### No Cloudflare Account Required
- ✅ Develop entirely locally
- ✅ No `wrangler login` needed (use `--local` flag)
- ✅ No staging/production deployment
- ✅ No KV namespace creation
- ✅ No Workers deployment

### Local Testing Only
- ✅ Test against production CloudFront for latency comparison
- ✅ Simulate A/B testing logic (no actual traffic splitting)
- ✅ Benchmark local vs production (reference only)

### No Cloudflare Staging
- ✅ Phase 1 MVP runs 100% locally
- ✅ Only deploy to Cloudflare after Jay's approval of local results

### Privacy Red Lines (STILL APPLY)
1. ✅ Raw fingerprints never cross to server (client-side hashing in SDK)
2. ✅ No device-to-user mapping stored locally
3. ✅ No data persistence beyond test session

---

## SECTION 6: LOCAL MVP DELIVERABLES EXPECTED (END OF WEEK 1)

### Phase 1 Local MVP Deliverables (Day 7)

**Code/Infrastructure**:
- ✅ Local Cloudflare Pages project (wrangler.toml + public/index.html)
- ✅ fingerprint.js running locally (http://localhost:3000/fingerprint.js)
- ✅ A/B test routing logic (simulated, working code)
- ✅ Test harness (unit tests, benchmark harness)

**Reports** (Required):
- ✅ **Performance Benchmark Report** (CSV + analysis)
  - Metric: SDK load time (local vs CloudFront)
  - Data: 100+ iterations, P50/P95/P99 latencies
  - Finding: "Local is Xms vs CloudFront Yms (ratio: Z%)"
  - Recommendation: "Proceed to Phase 2? YES/NO"

- ✅ **Functional Validation Report**
  - SHA-256 hashing: ✅ Working
  - SDK load: ✅ Working
  - No regressions: ✅ Confirmed

- ✅ **A/B Test Simulation Results**
  - Traffic routing logic: ✅ Verified
  - Simulation accuracy: ✅ Accurate
  - Recommendation: "Ready for Cloudflare Pages deployment"

- ✅ **MVP Completion Report** (final summary)
  - Executive summary (1 paragraph)
  - Key metrics (local latency, functionality, readiness)
  - Pass/Fail verdict: **PASS**
  - Recommendation: Proceed to Phase 2 (Cloudflare staging deployment)?

**Final Recommendation**:
- "Phase 1 MVP Complete (Local)"
- Status: SUCCESS / NEEDS REVISION / FAILED
- Next: Await Jay's approval for Phase 2 (Cloudflare staging deployment)

---

## SECTION 7: LOCAL SUCCESS CRITERIA (PHASE 1 ONLY)

- [ ] Local wrangler dev server runs without errors
- [ ] fingerprint.js loads from http://localhost:3000
- [ ] SHA-256 hashing works (functional validation passing)
- [ ] Benchmark complete (100+ iterations, local vs CloudFront)
- [ ] A/B test simulation works (traffic routing logic verified)
- [ ] All test harnesses passing (unit tests, integration tests)
- [ ] Performance report: Shows latency metrics
- [ ] Final recommendation: "Phase 1 Success - Ready for Cloudflare Staging"
- [ ] User approval: Jay approves or requests changes before Phase 2

---

## SECTION 8: FAILURE SCENARIOS & RECOVERY (LOCAL)

### If Local Dev Server Fails
- **Action**: Check wrangler.toml syntax, reinstall wrangler
- **Recovery**: Delete node_modules, npm install, retry
- **Report**: Log error details

### If fingerprint.js Download Fails
- **Action**: Verify network connectivity, check URL
- **Recovery**: Manual download, save to public/fingerprint.js
- **Report**: Document issue

### If Benchmark Shows Unexpected Results
- **Action**: Verify test methodology, run again
- **Recovery**: Compare network conditions, retry
- **Report**: Document variance and retry strategy

---

## SECTION 9: TECHNICAL GUARDRAILS (LOCAL)

```
Requirement: All code MUST meet these standards:

1. JavaScript/TypeScript
   - Modern ES6+ syntax
   - No global variables (use modules)
   - Comments for non-obvious logic

2. Testing
   - Unit tests for SDK functionality
   - Benchmark harness for performance
   - A/B test simulation verified

3. Error handling
   - Try-catch on async operations
   - Console logging for debugging
   - Graceful fallbacks

4. Performance
   - Benchmark runs fast (<5 min for 100 iterations)
   - No memory leaks
   - Clear latency results

5. Privacy
   - No sensitive data in logs
   - No persistent storage beyond session
```

---

## SECTION 10: COMMUNICATION PROTOCOL (LOCAL)

### Daily Status (Local Logging)
```
DATE: 2025-11-21
PHASE: 1 (SDK on local wrangler dev)
DAY: 1

COMPLETED:
- Initialized wrangler.toml
- Created public/index.html
- Started wrangler pages dev

IN PROGRESS:
- Setting up test harness

BLOCKED:
- None

FINDINGS:
- Local dev server running on localhost:3000 ✅

NEXT:
- Download fingerprint.js
- Begin benchmarking
```

### Weekly Report (To User)
```
## WEEK 1 SUMMARY (LOCAL MVP)

### Accomplishments
- Phase 1 complete: SDK tested locally
- Metrics: Local vs CloudFront latency comparison
- Blockers: None

### Key Findings
- Local load time: Xms (p95)
- CloudFront load time: Yms (p95)
- Ratio: Z% faster/slower

### Decision Point
- Ready for Phase 2 (Cloudflare staging)? YES / NO
- Risks identified: None
- Recommendation: Proceed to Cloudflare Pages staging deployment

### Next Week Plan
- Deploy to Cloudflare Pages (staging)
- Run real A/B test (10% → 50% → 100%)
- Collect actual production metrics
```

---

## FINAL INSTRUCTIONS (LOCAL DEVELOPMENT)

**You are now ready to develop locally on your laptop.**

1. **Setup** your local environment (Section 2)
2. **Initialize** Cloudflare Pages project locally (Section 3)
3. **Download** and test fingerprint.js (Section 3)
4. **Benchmark** local vs production CloudFront (Section 3)
5. **Simulate** A/B testing logic (Section 3)
6. **Report** Phase 1 findings (Section 10)
7. **Wait** for Jay's approval
8. **Deploy** to Cloudflare Pages staging (Phase 2 - separate prompt)

You have full autonomy to make technical decisions within this local environment. Report findings honestly and wait for user approval before proceeding to Cloudflare staging/production deployment.

**Your goal is NOT to deploy immediately, but to validate the architecture locally first.**

Good luck. Report progress daily.

---

**Prompt Version**: 1.0
**Status**: Ready for local development
**Target Agent**: Claude Sonnet 4.5+ (or equivalent)
**Expected Duration**: 1 week (local development only)
**Environment**: Your macOS laptop with Node.js, npm, wrangler

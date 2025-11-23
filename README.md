# Securify Edge Fraud Detection

Privacy-first fraud detection at Cloudflare Edge. Zero surveillance, maximum performance.

**Status**: Phase 1 MVP (Local Development)
**Framework**: Cloudflare Pages + Workers (Edge Computing)
**Language**: JavaScript/TypeScript
**Privacy**: GDPR/CCPA Compliant (Data Residency at Edge)

---

## 🎯 Vision

Migrate Securify fraud detection from centralized AWS Lambda (350-730ms latency) to Cloudflare Edge (130-195ms latency) while maintaining privacy-first architecture.

**Edward Snowden Principle**: Never collect signals you can't protect. Client-side hashing. One-way cryptography. Ephemeral storage.

---

## 📋 Project Structure

```
securify-edge-fraud-detection/
├── docs/
│   ├── architecture.cloudflare-edge.fraud-detection.md       (1,304 lines)
│   ├── architecture.cloudflare-edge.local-dev-flow.ascii.md  (ASCII diagrams)
│   ├── report.session.cloudflare-edge-architecture.2025-11-20.md
│   └── QA-FIX-REPORT.critical-issues.2025-11-21.md
├── prompts/
│   ├── prompts.ai-agent.cloudflare-edge-poc.md               (Staging/Production)
│   └── prompts.ai-agent.cloudflare-edge-poc.LOCAL-DEV.md     (Local Development)
├── src/
│   ├── pages/                      # Phase 1: SDK on Pages
│   │   └── public/
│   │       └── index.html          # Test page
│   │       └── fingerprint.js      # Downloaded from production
│   └── workers/                    # Phase 2: Verdict Engine (Deferred)
│       ├── verdict.ts
│       ├── signals.ts
│       ├── scoring.ts
│       └── cache.ts
├── tests/
│   ├── benchmark.js                # Local vs Production latency
│   ├── fingerprint.test.js         # Functional validation
│   └── ab-test-simulator.js        # Traffic routing simulation
├── wrangler.toml                   # Cloudflare configuration
├── package.json
├── CLAUDE.md
└── README.md (this file)
```

---

## 🚀 Phase 1: SDK on Cloudflare Pages (1 Week MVP)

### Objective
Prove fingerprint.js SDK works correctly on Cloudflare Pages with:
- **<50ms latency** (vs 80-150ms CloudFront)
- **100% functional correctness** (SHA-256 hashing)
- **Zero Lambda dependency** (Pages-only MVP)

### Local Development
```bash
# 1. Setup
npm install
npm install -g wrangler

# 2. Start local dev server
wrangler pages dev src/pages/public --local
# Opens: http://localhost:3000

# 3. Download SDK
curl https://phplaravel-1289159-4675884.cloudwaysapps.com/securify.fingerprint.js > src/pages/public/fingerprint.js

# 4. Benchmark
node tests/benchmark.js

# 5. Test
npm test
```

### Daily Workflow (7 Days)
- **Day 1-2**: Setup + Download SDK
- **Day 2-3**: Functional Testing + Benchmarking
- **Day 3**: Performance Analysis (Local vs CloudFront)
- **Day 4-5**: A/B Test Simulation
- **Day 6-7**: Final Report + Recommendation

### Success Criteria
- ✅ Local server runs without errors
- ✅ fingerprint.js loads and functions correctly
- ✅ SHA-256 hashing works (no regression)
- ✅ Benchmark shows latency metrics
- ✅ A/B simulation demonstrates traffic routing
- ✅ All tests passing
- ✅ Completion report delivered

---

## 🔐 Phase 2: Workers Verdict Engine (Deferred)

**Status**: Awaiting Phase 1 completion + Jay approval

### Components
- **Workers**: Verdict computation (5-20ms latency)
- **KV Cache**: Device hash storage (2-11ms reads, 30-min TTL)
- **D1 Database**: Merchant configuration (edge-local SQL)
- **Durable Objects**: Bloom filters (stateful fraud detection)

### Timeline
- Phase 2 prompt: Separate AI agent execution (4 weeks)
- Requires: Phase 1 MVP success + explicit approval

---

## 📊 Architecture Comparison

| Metric | Current (AWS) | Edge (Target) | Improvement |
|--------|---------------|---------------|-------------|
| Latency | 350-730ms | 130-195ms | **65-75% faster** |
| Scalability | 5K RPS | 50K RPS | **10x capacity** |
| Cold Starts | Yes (100-300ms) | No | **Eliminated** |
| Data Residency | Centralized | At Edge | **GDPR Compliant** |
| Cost | $245/mo | $235/mo | **10% cheaper** |

---

## 🛡️ Privacy Red Lines (Never Break)

1. **Raw signals never cross browser boundary**
   - All hashing happens client-side
   - Server receives only device_hash (one-way)

2. **No device-to-user mapping stored**
   - KV contains: device_hash → verdict only
   - Never: device_hash → user_id

3. **30-minute auto-delete (GDPR compliance)**
   - KV entries expire automatically
   - No long-term device tracking

---

## 📚 Documentation

### For Understanding
- **architecture.cloudflare-edge.fraud-detection.md**: Complete technical spec (1,304 lines)
- **architecture.cloudflare-edge.local-dev-flow.ascii.md**: Execution flow diagrams
- **report.session.cloudflare-edge-architecture.2025-11-20.md**: Edward Snowden perspective + full session context

### For Execution
- **prompts.ai-agent.cloudflare-edge-poc.LOCAL-DEV.md**: Use this for local development
- **prompts.ai-agent.cloudflare-edge-poc.md**: Use this for Cloudflare staging/production (Phase 2+)
- **QA-FIX-REPORT.critical-issues.2025-11-21.md**: Verification that all blockers resolved

---

## 🎬 Getting Started

### Option 1: Local Development (Recommended for MVP)
```bash
git clone https://github.com/otpplus/securify-edge-fraud-detection.git
cd securify-edge-fraud-detection
cat prompts/prompts.ai-agent.cloudflare-edge-poc.LOCAL-DEV.md
# Follow the 7-day execution plan
```

### Option 2: Cloud Deployment (Phase 2+)
```bash
# After Phase 1 approval
cat prompts/prompts.ai-agent.cloudflare-edge-poc.md
# Requires: wrangler login, Cloudflare account
```

---

## 🔗 Related Projects

- **Securify App** (Main): https://github.com/otpplus/securify-app
- **Securify v1** (Legacy): https://github.com/otpplus/securify
- **Securify Edge** (Intelligence Layer): https://github.com/otpplus/securify-edge

---

## 📝 License

Proprietary - Etterno.io Inc (Partner ID: 2445771)

---

## 👤 Author

Jay (Founder, OTP Plus)
Project Lead: Jarvis (AI Code Agent)

---

**Last Updated**: November 21, 2025
**Status**: Phase 1 MVP Ready for Execution

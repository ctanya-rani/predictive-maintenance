# About TrainWatch

## Why This Project?

Predictive maintenance is a $10B+ industry problem: detecting equipment failures *before* they happen can save:
- **Downtime costs** (a single hour of train fleet downtime = $50K+)
- **Emergency repairs** (3-5x more expensive than planned maintenance)
- **Safety incidents** (brake failure, bearing collapse can be catastrophic)

This project demonstrates how statistical anomaly detection can solve this across an entire fleet in real-time.

---

## What TrainWatch Does

**Input:** Continuous sensor telemetry from multiple trains
- Axle bearing temperature (°C)
- Vibration amplitude (mm/s)
- Brake system pressure (bar)
- Traction motor current (A)

**Processing:** 4-layer detection pipeline
1. **Seasonal z-score** — Detect abnormal spikes (e.g., sudden temp spike = bearing friction)
2. **EWMA drift tracking** — Detect progressive wear (e.g., slow pressure drop = brake leak)
3. **Stuck-channel detection** — Detect sensor failure or critical jam (e.g., flat line = mechanical stuck)
4. **Engineering limits** — Hard thresholds (e.g., temp > 85°C = unsafe)

**Output:** Actionable maintenance alerts
- Maintenance recommendations ("Replace brake pads, check compressor duty cycle")
- Health scores (0-100 per train)
- Alert episodes (merged anomalies, not point spam)
- Fleet overview + drill-down per train

---

## Design Decisions & Why

### 1. **Synthetic Data** ✓
**Why:** Real sensor data requires partnerships, compliance, anonymization.

**Approach:** Deterministic simulation with:
- Realistic duty cycles (8am & 5:30pm peaks = commute patterns)
- Seeded faults (T-102 brake leak, T-103 bearing wear, T-105 vibration spikes, T-107 stuck motor)
- Gaussian noise (realistic measurement error)

**Tradeoff:** Can't claim "production system" but *can* prove the algorithm works at scale.

### 2. **In-Memory Caching** ✓
**Why:** Avoid database setup complexity for a demo.

**Approach:** Generate full 14-day simulation once on API startup, cache forever.

**Tradeoff:** Data is immutable. Real system would use PostgreSQL + live telemetry streams.

### 3. **Alert Episodes** ✓
**Why:** Raw anomaly points create noise (1000s of alerts per hour).

**Approach:** Merge consecutive anomalies within 1-hour gaps into single "episodes."
```
Raw:     [anomaly, anomaly, gap 2hrs, anomaly, anomaly]
Result:  [Episode 1 (2 points)]  [Episode 2 (2 points)]
```

**Result:** 1,943 anomalous points → 24 actionable alerts = 80x noise reduction.

### 4. **Health Scoring Formula** ✓
**Why:** Ops teams need a single number to prioritize trains.

```
Base: 100
- 45 points per active critical alert
- 12 points per resolved critical alert  
- 18 points per active warning
- 3 points per resolved warning
- Per-channel cap: -45 max (prevents single sensor from dropping health to 0)
- Repeat penalty: 0.25x multiplier for repeated alerts
```

**Result:** T-102 (3 active criticals) → ~10/100 | T-101 (healthy) → ~97/100

### 5. **REST over gRPC** ✓
**Why:** OpenAPI spec generation, browser-friendly, ops teams know HTTP.

**Tradeoff:** Slightly higher latency than gRPC, but negligible for batch queries.

### 6. **React Frontend** ✓
**Why:** Modern, responsive, real-time auto-refresh for ops dashboards.

**Components:**
- **Fleet Overview:** Health tiles + train sidebar (sorted worst-first)
- **Train Detail:** 4 sensor charts (Recharts) with anomaly markers
- **Alert Feed:** Top 12 sorted by severity + recommendations
- **Time Range:** 24h/3d/7d/14d filters for root-cause analysis

**Polish:** Dark ops theme, design tokens, semantic colors, auto-refresh respects prefers-reduced-motion.

---

## What I Learned

### 1. **Statistical Anomaly Detection Scales**
Z-score + EWMA + stuck-channel detection + engineering limits caught all 4 seeded faults without false positives. No fancy ML needed for many real problems.

### 2. **Alert Merging is Underrated**
Raw point-level alerts → unusable. Merging into episodes dropped noise 80x and made ops actually actionable.

### 3. **Full-Stack Matters**
The backend algorithms are great, but ops teams need:
- Clear API contracts (OpenAPI spec)
- Proper auth (even if demo-keyed)
- Deployment docs (Gunicorn, Docker, monitoring)
- Health checks + error handling

### 4. **Data Generation is Hard**
Synthetic data that *looks* realistic but *behaves* realistically is tricky. Had to tune duty cycles, noise levels, fault injection rates to avoid obvious patterns.

### 5. **Polish is 20% of the work**
Core algorithm: 2 hours. Making it production-grade (tests, docs, error handling, auth): 8 hours.

---

## How This Extends

### Short Term (v0.3)
- [ ] Real database (PostgreSQL) for durability
- [ ] Kafka integration for live telemetry streams
- [ ] Email/Slack notifications on critical alerts
- [ ] Multi-user auth (JWT tokens)

### Medium Term (v0.4)
- [ ] WebSocket for live updates (instead of polling)
- [ ] Advanced detectors (multivariate correlation, Isolation Forest)
- [ ] Mobile app (React Native)
- [ ] Predictive modeling (MTBF estimation)

### Long Term (v1.0+)
- [ ] Multi-site deployment (federated health scoring)
- [ ] Integration with maintenance scheduling systems
- [ ] Cost calculator (maintenance spend vs. downtime prevented)
- [ ] Supply chain: predict parts inventory needs

---

## Technical Highlights

### Code Cleanliness
- Type hints throughout (Python + TypeScript)
- Tests on every layer (backend: 21, API: 10)
- Design tokens (CSS variables, semantic colors)
- Clear separation: generate → detect → alert → score → visualize

### Documentation
- **ARCHITECTURE.md** — Design decisions, extension points
- **DEPLOYMENT.md** — Production checklist, scaling to 10k trains
- **CONTRIBUTING.md** — How to add detectors, sensors
- **OpenAPI 3.0** — Full API spec for integrations

### DevOps Maturity
- Docker Compose for local dev
- GitHub Actions CI (multi-version Python, frontend build)
- Production deployment guide (Gunicorn, caching, monitoring)

---

## If You Were Hiring Based on This...

**What This Signals:**
- ✅ Full-stack systems thinking (backend → API → frontend)
- ✅ Pragmatic ML (textbook techniques, well-implemented)
- ✅ Ops maturity (Docker, CI/CD, production readiness)
- ✅ Communication (docs that explain the why, not just the what)

**What This Doesn't Signal:**
- ❌ Cutting-edge ML research (standard techniques)
- ❌ Design excellence (functional, not beautiful)
- ❌ Scale at real production size (synthetic, 8 trains)

---

## Try It Yourself

```bash
# Local dev
python api.py &
cd frontend && npm run dev
# Open http://localhost:5173

# Docker
docker-compose up
# Backend: http://localhost:5000/api/fleet
# Frontend: http://localhost:5173

# Standalone demo (no UI)
PYTHONPATH=. python examples/demo.py
```

**Default API Key:** `demo-key-12345` (set `TRAINWATCH_API_KEY` to override)

---

## Final Thought

The hardest part of building a production system isn't the algorithm — it's the **infrastructure around it**. This project prioritizes that: proper auth, error handling, documentation, testing, and deployment patterns. That's what separates hobby projects from real systems.

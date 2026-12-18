# GaiaVolt: Proof of Planet

> *The planet doesn't need promises. It needs receipts.*

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![Status: Prototype](https://img.shields.io/badge/status-prototype-orange)
![Network: Polygon Amoy testnet](https://img.shields.io/badge/network-Polygon%20Amoy%20(testnet)-8247e5)

GaiaVolt is an open-source **prototype** that tries to make climate actions verifiable. A person submits a photo of a real action (for example, a planted tree). The system checks it with computer vision, location and fraud checks, and, if it passes, records a reward on a blockchain test network.

It was built by one developer, with no funding, starting in May 2026. The first version took 35 days; a second phase is in progress. This README says plainly what works, what is partial, and what is only planned.

---

## The problem

Climate credits and "green" claims are hard to trust:

- Claims are often not independently verified.
- Records are usually held by a single organisation.
- Individuals rarely receive any recognition for small actions.
- The underlying data is difficult for outsiders to audit.

## The approach

```
User action -> AI vision -> Fraud and location checks -> ZK proof -> Blockchain record -> GAIA reward
```

A submission is accepted only if **all** verification modules pass (a failed module rejects it).

---

## Status at a glance

| Status | Meaning |
|--------|---------|
| Working | Implemented and tested in this repo |
| Prototype | Implemented, but partial, simulated, or not yet integrated end to end |
| Planned | Designed, not built |

### Verification pipeline

| Component | Status | Notes |
|-----------|--------|-------|
| Image classifier (EfficientNet, TensorFlow) | Working | 12 eco-action classes; see Results below |
| Grad-CAM heatmaps | Working | Shows which image regions drove a prediction |
| Receipt / bill OCR (EasyOCR) | Working | Text reading for utility bills |
| Screen-photo ("moire") and blur detection | Working | Liveness check against photos of screens |
| SHA-256 + perceptual-hash duplicate detection | Working | Blocks re-submitting the same or near-identical image |
| GPS velocity check and 10 km geo-fence | Working | Rejects impossible travel; limits repeated use of one location |
| Challenge-code check | Working | Asks the user to show a code to prove freshness |
| Rate limiting (10 requests/minute per IP) | Working | |
| Active-learning loop | Prototype | Logging exists; retraining is manual |
| Deepfake / optical-flow video check | Prototype | `security_hardening.py`; limited testing |
| Zero-knowledge proofs (Circom, BN128) | Prototype | Circuit and proving code exist; not yet the default path in the API |
| Edge / offline inference (TFLite, ONNX) | Prototype | Conversion scripts and predictor included; the converted model file is not committed |

### Blockchain and infrastructure

| Component | Status | Notes |
|-----------|--------|-------|
| EcoCoin contract (Solidity) | Prototype | Deployed on **Polygon Amoy testnet** only |
| Quantum-Lock 2050 contract | Prototype | Time-locked fund concept (unlock date 1 Jan 2050); testnet only, not audited |
| Gasless transactions (ERC-4337 Paymaster) | Prototype | Contract and Python integration included |
| Oracle module | Prototype | Reads public data (carbon intensity, weather, CO2 signal) from three web APIs. It is **not** a Chainlink network integration yet |
| NASA data in impact scoring | Prototype | Used in the impact estimate |
| IPFS storage (via Pinata) | Working | Encrypted data and hashes stored on IPFS |
| Polygon mainnet | Planned | Not deployed |
| Third-party security audit | Planned | Not done |

### Activities

| Activity | Status | Verification method |
|----------|--------|---------------------|
| Plantation | Live (prototype) | AI + GPS + 24-hour cooldown |
| Recycling | Planned | AI bin detection + GPS |
| LED lighting | Planned | Smart-meter data |
| Cycling | Planned | GPS speed + distance |
| Solar panels | Planned | Energy-output verification |
| Ocean cleanup | Planned | Geo-tagged proof |

---

## Results (measured by me)

| Test | Result |
|------|--------|
| Classifier accuracy | 95.8% on my validation set (latest model, July 2026). Evaluation file is being updated to match |
| Simulated attacks (`attack_simulation_results.txt`) | **4 of 5 detected**: GPS teleportation, screenshot, duplicate image, replay |
| Known miss | A subtly tampered image passed. The error-level-analysis threshold needs tuning |

These are results on my own dataset and my own attack scripts. They are **not** independent evaluations, and real-world accuracy will be lower on photos unlike the training data.

---

## Architecture

**Backend:** Python, Flask, Gunicorn, TensorFlow 2.16, PyTorch, OpenCV, EasyOCR, Web3.py
**Frontend:** Next.js 16, React, Three.js (3D globe), Framer Motion, Tailwind CSS
**Blockchain:** Solidity, Hardhat, Polygon Amoy, ERC-4337 Paymaster
**Privacy and security:** Circom zk-SNARKs (BN128), AES-256 encryption, JWT authentication, SQLite (WAL mode)
**Storage:** IPFS via Pinata

### Verification layers

| Layer | Check | Method |
|-------|-------|--------|
| 1 | AI vision | EfficientNet prediction above a confidence threshold |
| 2 | Liveness | Blur variance + moire (screen) detection |
| 3 | Location | Velocity check + geo-fence |
| 4 | Duplicate | SHA-256 + perceptual-hash fingerprint |
| 5 | Privacy proof | Off-chain nullifier verification (prototype) |
| 6 | Decision | Every enabled check must pass |

### Resilience

- Maintenance mode through a `maintenance.json` switch
- Local queue if the blockchain is unavailable
- If the external NASA data call fails, rewards pause instead of using bad data
- Rate limiting per IP

---

## Limitations (please read)

- This is a **research prototype**, not a production system.
- Contracts run on a **test network** only and have **not been audited**. Do not use them with real funds.
- A single classifier can be fooled. GPS and timestamps can be spoofed; the checks raise the cost of cheating, they do not make it impossible.
- Only one activity (plantation) is wired end to end. The others are planned.
- Accuracy depends on the training data, which is small and collected by one person.
- The "deflationary token" and 2050 endowment fund are design ideas on a testnet. They have no real-world value and no claim of financial return.

---

## Quick start

```bash
git clone https://github.com/sadafmashorihyd-cmd/GaiaVolt.git
cd GaiaVolt

# Backend
python -m venv .venv
.venv\Scripts\activate        # Windows (use source .venv/bin/activate on Linux/macOS)
pip install -r requirements.txt

# Create a .env file in the project root (see below)

python app.py

# Frontend
cd frontend
npm install
npm run dev
```

### Environment variables (`.env`)

```env
RPC_URL=https://rpc-amoy.polygon.technology
CONTRACT_ADDRESS=your_contract_address
PINATA_JWT=your_pinata_jwt
GV_SECRET=your_secret_key
ADMIN_WALLET_ADDRESS=your_wallet
APP_HOST=0.0.0.0
APP_PORT=8000
DEBUG=False
```

Never commit real keys or private keys.

---

## Roadmap

- [ ] Re-run and publish the evaluation on a larger, more diverse validation set
- [ ] Fix the tampered-image detection miss
- [ ] Wire the zero-knowledge proof into the default API path
- [ ] Enable the remaining five activities
- [ ] Replace the oracle's web APIs with a real decentralised oracle
- [ ] Independent security audit before any mainnet use

---

## Contributing

Contributions and honest bug reports are welcome.

1. Fork the repo
2. Create a feature branch: `git checkout -b feature/YourFeature`
3. Commit: `git commit -m "Add YourFeature"`
4. Push and open a Pull Request

## License

MIT License. See [LICENSE](LICENSE).

## Author

**Sadaf**, from Sindh, Pakistan. GaiaVolt started from the 2022 floods and the question of who is accountable for what climate change takes from people.

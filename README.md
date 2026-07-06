# DocuTrue

**On-premise document verification & fraud detection for identity / KYC workflows.**

DocuTrue runs entirely on your own server. Uploaded documents are verified
in-process and **never leave your premises** — no cloud, no third-party API, no
data sharing. It pre-screens documents, catches fraud, and flags the uncertain
cases for your team to review — cutting manual verification dramatically while
raising the bar on fraud.

---

## What it does

| # | Capability | What it means for you |
|---|---|---|
| 1 | **Right-document check** | Confirms an upload matches the document a field expects — an Aadhaar where an Aadhaar is required, the correct educational or address document in its place. Stops wrong or mislabelled uploads. |
| 2 | **Format & checksum validation** | Aadhaar **Verhoeff checksum**, PAN structure, date-of-birth/age — deterministic, exact. |
| 3 | **Aadhaar authenticity (Secure-QR)** | Verifies the UIDAI digital signature on newer Aadhaar cards **offline** — proves the card wasn't tampered with. |
| 4 | **Image quality** | Detects blurry/dark/cropped scans and tells the user exactly what to fix. |
| 5 | **Same-person check** | Reads name/DOB across a person's documents and flags submissions that belong to **different people**. |
| 6 | **Everything on-prem** | Data never leaves your server. PII-safe results, full audit trail. |

Works **across regions** (reads the printed headings common to documents
nationwide, English **and Hindi**) and handles **images and PDFs**, sideways
phone photos and HEIC.

```
Upload ─▶ right document?  ─▶ image usable?  ─▶ fields valid (checksum)?
       ─▶ same person across docs?  ─▶ Aadhaar genuinely UIDAI-signed?  ─▶  VERDICT
```

Each document gets one graded verdict — **accept**, **review** (fixable), or
**reject** — with a plain, user-friendly message.

**Where it fits:** identity verification and KYC / onboarding for banking &
fintech, telecom, insurance, recruitment, education, and public services.

---

## Architecture

```
your application ──► DocuTrue Client SDK ──HTTP──► DocuTrue Engine ──► verdict
                     (or plain HTTP)               (on your server, licensed)
```

- **Engine** — runs on your server (Docker), exposes a small HTTP API. Shipped as
  compiled binaries; source code is never handed over.
- **Client SDK** — a tiny library (`docutrue-client`, see [`client-sdk/`](client-sdk/))
  your developers call. Any language can use the HTTP API directly.

---

## Quick start

**1. Run the engine** (on your server):

```bash
docker run -p 8000:8000 \
  -e DOCUTRUE_LICENSE_PUBLIC_KEY="<provided>" \
  -e DOCUTRUE_LICENSE_KEY="<your licence key>" \
  -e DOCUTRUE_TYPE_CHECK=1 \
  docutrue-engine
```

**2. Install the SDK** (in your application):

```bash
pip install ./client-sdk
```

**3. Call it:**

```python
from docutrue_client import DocuTrueClient
doc = DocuTrueClient("http://localhost:8000")

r = doc.check_document_type("upload.pdf", "aadhaar_front")
print(r["matches"], "-", r["message"])          # True - "Yes — this is an Aadhaar."

print(doc.check_candidate(["aadhaar.jpg", "pan.jpg"])["verdict"])   # consistent / inconsistent
```

Full SDK reference: [`client-sdk/README.md`](client-sdk/README.md).

---

## Licensing

Licensed by a **signed key**, delivered by email and **locked to your server**.
The key is **time-limited** (e.g. annual); on expiry the engine stops and a fresh
key is issued to renew. **Fully on-premise** — no licence server to operate, no
outbound calls required.

---

## Security & compliance

- **On-premise:** documents are processed in-memory and never leave your host.
- **PII-safe:** results carry only masked values (`XXXX XXXX 0124`) and a
  machine-readable reason — safe for logs and disputes.
- **Audit trail:** every verification emits a PII-free structured record (who,
  what, when, outcome) — supports DPDPA accountability.
- **Source-protected:** the engine ships as compiled binaries.

---

## Scope

- **Deterministic checks are exact and fully automatic** — Aadhaar/PAN checksum &
  format, Aadhaar Secure-QR authenticity, image quality.
- **The AI checks are a strong assist alongside human review.** Document-type
  detection is highly accurate; field reading degrades gracefully — uncertain
  cases are marked *"review"*, never a confident wrong answer.
- Recommended operating model: **auto-clear the clear cases, auto-flag fraud,
  route the uncertain minority to a reviewer.** A short pilot on your own
  documents is the best way to calibrate thresholds before full rollout.
- **Aadhaar Secure-QR** applies to cards carrying the newer signed QR (2018+) and
  needs UIDAI's public certificate installed at setup. It is offline
  verification, not live UIDAI authentication.

---

## Support & contact

For deployment, licence keys, or a pilot on your own documents, get in touch:

- **Email:** hinivimovies@gmail.com
- We'll help you set up the engine, issue a licence key, and run a short pilot on
  a sample of your documents.

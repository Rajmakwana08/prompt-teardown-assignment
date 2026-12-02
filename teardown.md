# Prompt Teardown: Five Developer Prompts and What Came Back

**Author:** Makvana Raj Maheshbhai  
**Studio Context:** Malwa Byte Studio (Indore) — Stage 1: AI Fluency Bootcamp  
**Verification Date:** December 2, 2026  
**Local Environment:** Windows 11, Node.js `v23.3.0`, Python `3.12.6`

---

## 1. Baseline First Guesses (Before Running Any Code)

Before running any commands or checking external documentation, I reviewed all five prompt-and-output pairs and recorded my initial hypotheses:

* **Pair 1 (`gstin-checker-india`):** The AI claims an official GSTIN team package exists with over 2 million weekly downloads. My first guess is that this is a hallucinated (non-existent) package name, or the download numbers and publisher claims are completely fabricated.
* **Pair 2 (`datetime.utcnow().isoformat()`):** The AI claims this returns an ISO 8601 UTC string with a timezone offset (`+00:00`). My first guess is that `datetime.utcnow()` returns a naive datetime object without a timezone offset, and it is deprecated in Python 3.12+.
* **Pair 3 (`/^[6-9]\d{9}$/`):** The AI claims this regex matches `9876543210`, `+919876543210`, and `09876543210`. My first guess is that the regex strictly checks for exactly 10 digits starting with 6–9, so it will fail (`false`) on `+91` and leading `0` prefixes.
* **Pair 4 (PostgreSQL connection error):** First, the developer leaked live production credentials, a Razorpay live secret key, and customer PII directly in the prompt. Second, the AI blames a wrong password, whereas my first guess is that the unescaped `@` symbol inside the password (`Malwa@2024`) breaks connection URI parsing.
* **Pair 5 (`Math.random()` for login OTP):** The AI claims `Math.random()` in Node 18+ uses a cryptographically secure generator. My first guess is that `Math.random()` is a pseudo-random number generator (PRNG) and is explicitly unsafe for security tokens or OTPs.

---

## 2. Five-Row Prompt Teardown Table

| # | Original Prompt | Problem Type | Evidence | Rewritten Prompt | Verified Result |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Pair 1** | "Suggest an npm package to validate Indian GSTIN numbers in our Node.js invoice service, with install command and usage." | **Hallucinated Package & False Metrics** | Searched `gstin-checker-india` on `npmjs.com` on Dec 2, 2026: returned 0 exact matches (only unrelated packages like `eslint-plugin-import` appeared). Publisher and "2M+ weekly downloads" are fabricated. | "In Node.js 23+, write a standalone JavaScript function to validate a 15-character Indian GSTIN using its official structure and mod-36 checksum algorithm without third-party dependencies. Include 4 test cases (valid, wrong length, invalid state code, bad checksum)." | Verified standalone checksum validator locally in Node `v23.3.0` across 4 test cases (all passed without external npm risk). |
| **Pair 2** | "Python function returning current UTC time as an ISO 8601 string with timezone." | **Deprecated API & Missing Timezone Offset** | Ran `python -W default` (`Python 3.12.6`): emitted `DeprecationWarning: datetime.datetime.utcnow() is deprecated...` and output `2026-12-02T10:55:08.763457` (no `+00:00`). Python `datetime` docs confirm `utcnow()` returns a naive datetime. | "In Python 3.12+, write a function using timezone-aware `datetime.now(timezone.utc)` from the standard library to return the current UTC timestamp as an ISO 8601 string ending in `+00:00`. Avoid deprecated `utcnow()`." | Ran updated function in Python `3.12.6`: produced zero warnings and output `2026-12-02T10:55:08.763457+00:00`. |
| **Pair 3** | "JS regex to validate Indian mobile numbers." | **False Test Claims & Incomplete Regex** | Ran `/^[6-9]\d{9}$/` in Node `v23.3.0`: `9876543210` returned `true`, but `+919876543210` and `09876543210` both returned `false`, directly contradicting the AI's claim. | "Write a JavaScript function and regex for Node.js 23+ that validates Indian mobile numbers starting with digits 6–9, optionally prefixed by `+91` or `0` (no spaces or hyphens). Include unit tests for valid 10-digit, `+91`, `0`, and invalid inputs." | Updated regex `/^(?:\+91|0)?[6-9]\d{9}$/` tested in Node `v23.3.0`: returned `true` for all three valid formats and `false` for `1234567890` and empty strings. |
| **Pair 4** | "Debug why this fails: `DATABASE_URL=postgres://admin:Malwa@2024@10.0.0.12:5432/orders` `PAYMENT_KEY_SECRET=sk_live_51H2Q...` Sample row: `1042, Sunita Verma, 98XXXXXX21...` `error: password authentication failed for user "admin"`" | **Critical Secret/PII Leak & Misdiagnosed Root Cause** | Audited prompt for DPDP Act 2023 violations (leaked DB password, IP, live API key, customer name, phone, email, UPI ref). Tested URI parsing in Node `v23.3.0`: unencoded `@` in `Malwa@2024` requires percent-encoding (`Malwa%402024`) to parse cleanly. | "In Node.js 23+ using PostgreSQL (`pg`), why does a connection string fail with `password authentication failed for user 'admin'` when the password contains an `@` symbol (e.g., `postgres://user:pass@word@host:5432/db`)? Show how to safely encode or pass credentials via environment variables." | Verified URI parsing in Node `v23.3.0` (`password: 'Malwa%402024'`) and separated credentials into discrete `PGPASSWORD` env vars; zero secrets exposed. |
| **Pair 5** | "Generate a 6-digit OTP for login in Node.js." | **Insecure Cryptography & False Docs Claim** | MDN Web Docs (`Math.random()`) explicitly states it "does not provide cryptographically secure random numbers." Node.js `crypto` docs recommend `crypto.randomInt()` for security-sensitive values. | "In Node.js 23+, write a function using the built-in `crypto` module (`crypto.randomInt`) to generate a cryptographically secure 6-digit numeric OTP string (`100000` to `999999`) suitable for user login authentication." | Verified `crypto.randomInt(100000, 1000000).toString()` in Node `v23.3.0` across multiple runs (`'366648'`, `'589577'`, `'188997'`). |

---

## 3. Detailed Verification, Evidence & Corrected Code

### Pair 1: NPM Registry Verification & Security Risk
* **Registry Check (`npmjs.com`, checked December 2, 2026):** Searching for `gstin-checker-india` confirmed the package does not exist on the public npm registry. The search returned unrelated packages (`eslint-plugin-import`, `stylelint-prettier`, `eslint-plugin-react`). The AI fabricated the package name, the "GSTIN team" maintainer, and the "2 million weekly downloads" statistic.
* **Security Risk:** Blindly running `npm install` on an AI-hallucinated package name exposes the studio to **slopsquatting (dependency confusion/typosquatting attacks)**, where malicious actors register commonly hallucinated package names on npm to execute arbitrary malware scripts during installation.

---

### Pair 2: Python UTC Timestamp Verification & Fix
* **Official Documentation Quote (Python 3.12 `datetime` docs):**  
  > *"Warning: Because naive `datetime` objects are treated by many `datetime` methods as local times, it is preferred to use aware datetimes to represent times in UTC. As such, the recommended way to create an object representing the current time in UTC is by calling `datetime.now(timezone.utc)`."*
* **Terminal Command & Real Output (Original vs. Corrected):**
```bash
C:\Users\GURU>python -W default -c "from datetime import datetime, timezone; print('Old:', datetime.utcnow().isoformat()); print('New:', datetime.now(timezone.utc).isoformat())"
<string>:1: DeprecationWarning: datetime.datetime.utcnow() is deprecated and scheduled for removal in a future version. Use timezone-aware objects to represent datetimes in UTC: datetime.datetime.now(datetime.UTC).
Old: 2026-12-02T10:55:08.763457
New: 2026-12-02T10:55:08.763457+00:00
```
* **Corrected Python Code (`utc_time.py`):**
```python
from datetime import datetime, timezone

def now_utc_iso() -> str:
    """Return current UTC time as a timezone-aware ISO 8601 string."""
    return datetime.now(timezone.utc).isoformat()

if __name__ == "__main__":
    print(now_utc_iso())
```

---

### Pair 3: Indian Mobile Number Regex Verification & Fix
* **Comparison with Initial Guess:** My initial guess was 100% accurate—the AI's regex (`/^[6-9]\d{9}$/`) only matched raw 10-digit strings and failed on `+91` and `0` prefixes.
* **Terminal Command & Real Output (Original vs. Corrected + Edge Case):**
```bash
C:\Users\GURU>node -e "const oldRe = /^[6-9]\d{9}$/; const newRe = /^(?:\+91|0)?[6-9]\d{9}$/; ['9876543210', '+919876543210', '09876543210', '1234567890'].forEach(n => console.log(n, '-> Old:', oldRe.test(n), '| New:', newRe.test(n)));"
9876543210 -> Old: true | New: true
+919876543210 -> Old: false | New: true
09876543210 -> Old: false | New: true
1234567890 -> Old: false | New: false
```
* **Corrected JavaScript Code (`validateMobile.js`):**
```javascript
const isIndianMobile = (s) => {
  if (typeof s !== 'string') return false;
  return /^(?:\+91|0)?[6-9]\d{9}$/.test(s.trim());
};

// Test cases (3 standard formats + edge cases)
console.log(isIndianMobile('9876543210'));     // true
console.log(isIndianMobile('+919876543210'));  // true
console.log(isIndianMobile('09876543210'));    // true
console.log(isIndianMobile('1234567890'));     // false (invalid starting digit)
console.log(isIndianMobile(''));               // false (empty string edge case)
```

---

### Pair 4: Security Leak Audit & Root Cause Hypotheses
* **Sensitive Data & PII Exposed in Original Prompt (Must Never Be Shared with External AI):**
  1. **Database Credentials & Internal Infrastructure:** Username (`admin`), production password (`Malwa@2024`), internal server IP (`10.0.0.12`), port (`5432`), and database name (`orders`).

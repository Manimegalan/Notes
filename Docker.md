# Docker in 2026: What Changed (And What You’re Still Doing Wrong).

### 1. Mistake #1: Poor Layer Order (Breaking Docker Layer Caching)
**Problem:** Placing frequently changing files (like your app code) **before** stable dependencies (like `requirements.txt`). Any code change invalidates the cache for all subsequent layers, forcing a full rebuild (e.g., re-running `pip install` every time).

**Bad Example (Common Anti-Pattern):**
```dockerfile
FROM python:3.12-slim

COPY . /app          # ← App code copied first (changes often)
WORKDIR /app
RUN pip install -r requirements.txt   # ← This layer gets rebuilt every time
CMD ["python", "app.py"]
```

**Good Example (Correct Layer Ordering):**
```dockerfile
FROM python:3.12-slim

WORKDIR /app

# Copy only dependencies first → maximizes cache hits
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code last
COPY . .

CMD ["python", "app.py"]
```

**Impact:** Dramatically slower builds in CI/CD, especially for Python projects with heavy dependencies.

### 2. Mistake #2: Running Containers as Root (Security Risk)
**Problem:** By default, Docker containers run as the **root** user. If your application (e.g., a Flask/FastAPI/Django app) has a vulnerability or is compromised, the attacker gets full root access inside the container.

**Bad Example:**
```dockerfile
FROM python:3.12-slim

WORKDIR /app
COPY . .
RUN pip install -r requirements.txt
CMD ["python", "app.py"]   # ← Runs as root by default
```

**Good Example (Drop Privileges):**
```dockerfile
FROM python:3.12-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

# Create a non-root user
RUN adduser --disabled-password --gecos "" appuser

# Switch to non-root user
USER appuser

CMD ["python", "app.py"]
```

**Best Practice Tip:** Many modern base images encourage this, but you must explicitly set it.

### 3. Mistake #3: Misleading / Ineffective Health Checks
**Problem:** Health checks that only check if the process is alive (e.g., `ps` or simple `curl` without real validation). The container may show as "healthy" while the app is broken (lost database connection, crashed worker, etc.).

**Bad Example:**
```dockerfile
# Too superficial
HEALTHCHECK CMD pgrep python || exit 1
```

**Good Example (Application-Level Check):**
```dockerfile
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD curl -f http://localhost:8000/health || exit 1
```


This ensures the orchestration system (Docker Compose, Kubernetes, etc.) can actually detect real failures.

### Bonus: Using Mutable Tags for Base Images (Supply Chain Risk)
**Problem:** Using floating tags like `python:3.12-slim` or `python:3.12`. The image behind the tag can change, potentially introducing compromised packages.

**Bad Example:**
```dockerfile
FROM python:3.12-slim
```

**Good Example (Pin by Digest):**
```dockerfile
FROM python@sha256:xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

This guarantees you always get the exact same base image, improving reproducibility and security.

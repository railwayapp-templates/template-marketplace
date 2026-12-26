# Deploy verification-core on Railway

Check 52 synthetic receipts under two policies. No payment keys needed.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/verification-core)

## About

verification-core checks whether evidence supports a tool's reported outcome. An AI agent might have a payment receipt even when the requested file never arrived. This MIT-licensed template runs 52 synthetic examples under two receipt policies, prints a comparison record and exits. It never initiates a payment.

Review the GitHub repository and choose a dedicated Railway project with no shared secrets. The template builds the root Dockerfile, a lightweight Node 22 replay stage. During the build, the test suite runs all 52 synthetic cases and both receipt policies from source. When the build succeeds, the final BusyBox image prints verification-core PASS with the deployed revision, a REPLAY_JSON line and a MATRIX_SHA256 digest. Record the revision from Railway and compare that line with a second checkout using the [reproduction guide](https://github.com/minikwave/verification-core/blob/main/docs/railway.md). The heavier multi-language maintainer check is Dockerfile.railway in the repository and is not built by this template. A successful exit is expected. Leave restarts disabled. This is a one-shot check with no web endpoint. Builds can incur usage charges.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| verification-core | [minikwave/verification-core](https://github.com/minikwave/verification-core) | Worker |

**Category:** Automation · **Languages:** JavaScript, Python, TypeScript, Shell, Ruby, Dockerfile

[View on Railway →](https://railway.com/deploy/verification-core)

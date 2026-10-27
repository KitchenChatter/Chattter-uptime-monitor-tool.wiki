# ☁️ Continuous Integration & Secure Credential Mocking

## 🛠️ Automated Cloud Pipeline Workflow (`ci.yml`)
Every code push to the master branch triggers an automatic build validation on GitHub's cloud platform servers. This ensures a breaking change or syntax error can never quietly creep into production.

```yaml
name: Chattter CI Build Pipeline

on:
  push:
    branches: [ main ]

jobs:
  build-and-test:
    runs-on: ubuntu-latest

    steps:
    - name: Checkout Repository Code
      uses: actions/checkout@v5

    - name: Test Docker Container Build
      run: |
        echo "=== Launching Automated Cloud Build ==="
        docker build -t cloud-uptime-monitor:latest .

    - name: Execute Container Integration Test with Credential Mocks
      env:
        AWS_ACCESS_KEY_ID: mock_test_key_id
        AWS_SECRET_ACCESS_KEY: mock_test_secret_key
        AWS_DEFAULT_REGION: us-west-1
      run: |
        echo "=== Booting Up Isolated Container Test ==="
        docker run --rm \
          -e AWS_ACCESS_KEY_ID=\$AWS_ACCESS_KEY_ID \
          -e AWS_SECRET_ACCESS_KEY=\$AWS_SECRET_ACCESS_KEY \
          -e AWS_DEFAULT_REGION=\$AWS_DEFAULT_REGION \
          cloud-uptime-monitor:latest
```

## 🧠 SRE Security Paradigm: Token Mocking
When our container execution script tries to verify the data log stream, it invokes the AWS CLI engine. Inside our automated cloud runner environment, true infrastructure connection keys do not exist. 

Instead of compromising security bounds by hardcoding production configurations into code repositories, our `ci.yml` pipeline injects **Mock Access Identifiers** (`mock_test_key_id`) on runtime init. This forces the local shell wrapper to complete its verification loop and pass structural integration testing safely without requiring a live cloud connection or threatening system exposure.
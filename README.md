## Monitored High-Risk API Events

The CloudWatch Subscription Filter streams real-time JSON events into Kinesis whenever any of the following occur:
* **Identity & Privilege Escalation:** `CreateUser`, `AttachUserPolicy`, `AttachRolePolicy`, `CreateAccessKey`, `UpdateAssumeRolePolicy`
* **Root Account Activity:** Any API call executed with `userIdentity.type == "Root"`
* **Network Perimeter Drift:** `AuthorizeSecurityGroupIngress` opening `0.0.0.0/0` on administrative ports (`22`, `3389`)
* **Logging Tampering:** `StopLogging` or `DeleteTrail` on CloudTrail

## Key Engineering Highlights

* **Decoupled Stream Ingestion (Kinesis Data Streams):** Chosen over direct CloudWatch-to-Lambda invocation to absorb burst API events during automated deployments without Lambda throttling, while providing a 24-hour replay buffer for forensic investigation.
* **Idempotent Python Triage Function (`lambda/incident_processor.py`):**
  * Decompresses base64/gzip-encoded CloudWatch log payloads from Kinesis shards.
  * Enriches raw CloudTrail JSON with source IP, IAM principal ARN, AWS Region, and severity classification (`P1-Critical`, `P2-High`).
  * Triggers optional automated remediation (e.g., attaching a `DenyAll` quarantine policy or deactivating newly created unauthorized access keys) before publishing a formatted incident summary to Amazon SNS.
* **ITIL V5 Incident Alignment:** Alert payloads output standardized fields (`Incident ID`, `Severity`, `Affected Resource`, `Root Cause Indicator`, `Recommended Runbook`) ready for direct ingestion into enterprise ITSM tools such as ManageEngine ServiceDesk Plus or Jira Service Management.

## Repository Structure

    ├── lambda/
    │   ├── incident_processor.py   # Kinesis stream consumer, parser & remediation logic
    │   └── requirements.txt        # boto3 dependencies
    ├── infrastructure/
    │   ├── main.tf                 # CloudTrail, Log Group, Kinesis Stream, Lambda, SNS
    │   └── iam_least_privilege.tf  # Scoped IAM execution roles for Lambda & CloudWatch
    ├── tests/
    │   └── sample_cloudtrail_event.json  # Mock IAM escalation event for local testing
    └── runbooks/
        └── p1-iam-escalation-sop.md      # Incident response & post-mortem checklist

## Deployment & Testing

    # 1. Deploy pipeline infrastructure
    cd infrastructure
    terraform init && terraform apply -auto-approve

    # 2. Simulate a high-risk IAM event (in a sandbox account)
    aws iam create-user --user-name test-audit-escalation

    # 3. Verify SNS notification delivery within < 10 seconds

## Related Credentials
* **AWS Microcredential:** Incident Response Demonstrated
* **AWS Microcredential:** Data Streaming Demonstrated
* **ITIL V5 Foundation:** Incident & Problem Management Governance
* 

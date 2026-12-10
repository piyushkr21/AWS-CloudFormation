# ☁️ AWS Cloud File Upload & Notification System

![AWS](https://img.shields.io/badge/Cloud-AWS-FF9900?logo=amazonwebservices&logoColor=white) ![IaC](https://img.shields.io/badge/IaC-CloudFormation-7952B3) ![Python](https://img.shields.io/badge/Python-Flask-3776AB?logo=python&logoColor=white) ![Status](https://img.shields.io/badge/End--to--end-Tested-198754) ![Drift](https://img.shields.io/badge/Drift-IN__SYNC-198754)

An event-driven AWS application that uploads files to private Amazon S3 storage and automatically sends human-readable email notifications. Infrastructure is provisioned using CloudFormation, then upgraded through a change set without replacing the existing bucket.

**Region:** `us-east-1` · **Stack:** `FileUploadStack` · **Deployment:** Infrastructure as Code

## Architecture

```mermaid
flowchart TD
    U[User / Browser] -->|HTTP upload| EC2
    subgraph AWS[AWS Cloud - us-east-1]
      CF[CloudFormation - YAML templates]
      subgraph VPC[Custom VPC]
        IGW[Internet Gateway]
        subgraph SUB[Public subnet]
          EC2[EC2 - Nginx / Gunicorn / Flask]
        end
        IGW --- EC2
      end
      S3[(Private S3 bucket)]
      L[Lambda - Python notification formatter]
      SNS[SNS Standard topic]
      IAM[IAM roles and permissions]
      EC2 -->|PutObject| S3
      S3 -->|ObjectCreated: uploads/| L
      L -->|Publish formatted message| SNS
      IAM -.-> EC2
      IAM -.-> L
      CF -.-> VPC
      CF -.-> S3
      CF -.-> L
      CF -.-> SNS
      CF -.-> IAM
    end
    SNS -->|Email subscription| M[Email inbox]
    classDef compute fill:#ffead0,stroke:#e58a20,color:#222;
    classDef storage fill:#e5f4d8,stroke:#629b35,color:#222;
    classDef notify fill:#fce3ef,stroke:#c43c79,color:#222;
    classDef infra fill:#eee5fc,stroke:#8056ba,color:#222;
    class EC2,L compute;
    class S3 storage;
    class SNS notify;
    class CF,IAM infra;
```

## Key features

- Automated provisioning of networking, compute, storage, IAM and notifications.
- Flask upload interface supporting TXT, PDF, PNG and JPG files up to 5 MiB.
- Private S3 bucket with public access blocked and SSE-S3 encryption.
- Event-driven Lambda processing and SNS email delivery.
- Restricted HTTP ingress using a public IPv4 `/32` CIDR.
- Scoped IAM permissions and temporary EC2 credentials.
- Infrastructure updates through CloudFormation change sets and drift detection.

## AWS services

| Service | Responsibility |
|---|---|
| CloudFormation | Provision and update infrastructure using YAML |
| VPC | Isolated network, public subnet, internet gateway and routing |
| EC2 | Amazon Linux 2023 application server |
| S3 | Private object storage |
| Lambda | Convert S3 event JSON into readable email text |
| SNS | Deliver notifications to confirmed email subscribers |
| IAM | Grant scoped permissions to EC2 and Lambda |
| CloudWatch Logs | Lambda execution logging |

## Project evolution

| Version | Notification workflow |
|---|---|
| V1 | S3 → SNS → Email (raw JSON event) |
| V2 | S3 → Lambda → SNS → Email (formatted message) |

The V2 change set adds a Lambda function, execution role and S3 invocation permission, and modifies the existing bucket notification configuration and SNS topic policy. The observed change set showed no replacement for the bucket or topic policy.

## Repository structure

```text
.
├── README.md
├── templates/
│   ├── file-upload-v1.yaml
│   └── file-upload-v2.yaml
└── screenshots/
    ├── 01-upload-success.png
    ├── 02-formatted-email.png
    ├── 03-change-set.png
    ├── 04-lambda.png
    ├── 05-drift-detection.png
    ├── 06-s3-bucket.png
    └── 07-original-json-email.png
```

Application and Lambda source code are embedded in the CloudFormation templates.

## Deployment guide

### 1. Create the initial stack

In CloudFormation (N. Virginia), choose **Create stack → Upload a template file** and select [`file-upload-v1.yaml`](templates/file-upload-v1.yaml).

| Parameter | Suggested value |
|---|---|
| Stack name | `FileUploadStack` |
| InstanceType | `t3.micro` |
| AmiId | Keep template default |
| VpcCIDR | `10.0.0.0/16` |
| SubnetCIDR | `10.0.1.0/24` |
| BucketName | Your globally unique bucket name |
| NotificationEmail | An email address you control |
| AllowedHttpCIDR | Your public IPv4 address followed by `/32` |
| Environment | `Development` |
| EnableVersioning | `false` initially |
| SnsDisplayName | `FileUpload` |
| OwnerTag | Optional |

Review the resources, acknowledge IAM creation if prompted, and submit. Wait for `CREATE_COMPLETE`. Confirm the SNS email subscription. Open `ApplicationURL` in the stack Outputs and upload a dummy file.

### 2. Upgrade with a change set

Open the existing stack, create a change set using [`file-upload-v2.yaml`](templates/file-upload-v2.yaml), and preserve the existing bucket name and email parameters. Optionally enable versioning and set OwnerTag to `DevOps` for the lab exercise. Review all changes, acknowledge IAM creation if prompted, and execute the change set. Wait for `UPDATE_COMPLETE`.

![Change set](screenshots/03-change-set.png)

### 3. Verify Lambda and test the application

Confirm that the notification formatter exists and has the S3 trigger. Upload a new dummy file through the application. Check the S3 bucket and email inbox. Delivery is asynchronous; check Lambda logs if an email does not arrive.

![Lambda function](screenshots/04-lambda.png)

## Project demonstration

### Successful file upload

![File upload application](screenshots/01-upload-success.png)

### Formatted email notification

The final email includes the file name, bucket, size, AWS region, UTC timestamp, object key and upload status.

![Formatted email](screenshots/02-formatted-email.png)

### Original notification (V1)

![Original SNS notification](screenshots/07-original-json-email.png)

### S3 bucket

![S3 bucket console](screenshots/06-s3-bucket.png)

## Infrastructure validation

CloudFormation → FileUploadStack → Stack actions → Detect drift → View drift results.

**Observed result:** `IN_SYNC`, with 14 supported resources listed on December 10, 2026. Drift detection does not validate every resource property or application behavior.

![Drift detection result](screenshots/05-drift-detection.png)

## Security and limitations

This is a training lab, not a production service. HTTP is restricted to the configured IP but is not encrypted; use dummy files only. S3 notifications can be delivered more than once, and the formatter does not implement deduplication. Production improvements include HTTPS, authentication, malware scanning and idempotent notification processing. Screenshots are cropped and redacted for public documentation.

## Cleanup and cost control

1. Back up any needed test data.
2. Empty only the project's S3 bucket, including object versions and delete markers if versioning is enabled.
3. Delete `FileUploadStack` in CloudFormation and wait for `DELETE_COMPLETE`.
4. Check for remaining project resources, including Lambda log groups, and remove them if no longer needed. Do not delete shared or unrelated resources.

AWS usage may incur charges, including EC2, public IPv4, S3, Lambda, SNS and logs.

## Learning outcomes

Infrastructure as Code · AWS networking · Linux application hosting · Event-driven architecture · IAM least privilege · CloudFormation change sets · Drift detection · End-to-end cloud testing

**Author:** Piyush Kumar

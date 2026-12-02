
# AI Image Visualizer & Intelligence Platform

An AWS-powered serverless AI application that analyzes images using **Amazon Rekognition** and **Amazon Bedrock**. The platform provides image recognition, content moderation, facial analysis, celebrity recognition, text extraction, AI-generated image descriptions, and visual question answering through a unified web interface.

The project demonstrates practical implementation of AWS AI services, serverless architecture, cloud security, infrastructure as code, and modern frontend development.

> **Project Status:** Planned / Under Development. Features described below represent the intended architecture and functionality. Update the implementation status as features are completed and tested.

---

## Table of Contents

1. Project Overview
2. Objectives
3. Key Features
4. AWS Architecture
5. Technology Stack
6. Project Structure
7. Application Workflow
8. AWS Services Used
9. Prerequisites
10. Local Setup
11. AWS Configuration
12. Environment Variables
13. Deployment
14. API Endpoints
15. Security Implementation
16. Cost Optimization
17. Testing
18. Monitoring and Logging
19. Cleanup
20. Development Roadmap
21. Future Enhancements
22. Learning Outcomes
23. Author
24. References

---

## 1. Project Overview

AI Image Visualizer is a cloud-based image intelligence platform built using AWS serverless services.

Users can upload images through a web application and select different AI-powered analysis operations. The backend processes the images using Amazon Rekognition and Amazon Bedrock and returns structured results.

Instead of building separate applications for different image-processing tasks, this project integrates multiple AI capabilities into one dashboard.

### Main Capabilities

- Detect objects, scenes, animals, and other visual elements.
- Analyze image quality and image properties.
- Detect potentially inappropriate image content.
- Analyze facial attributes supported by Amazon Rekognition.
- Compare faces across two images.
- Perform face-liveness verification through a live camera session.
- Recognize supported celebrities.
- Extract text from images using OCR.
- Generate AI-powered image descriptions.
- Ask questions about uploaded images using multimodal AI.

### Project Goals

- Demonstrate practical AWS AI service integration.
- Build a serverless application using AWS Lambda and API Gateway.
- Implement secure image storage using Amazon S3.
- Integrate computer vision using Amazon Rekognition.
- Explore multimodal generative AI using Amazon Bedrock.
- Apply IAM least-privilege security.
- Implement monitoring using Amazon CloudWatch.
- Demonstrate Infrastructure as Code using AWS SAM or Terraform.

---

## 2. Objectives

The primary objectives are:

1. Develop a centralized image analysis application.
2. Integrate multiple Amazon Rekognition APIs.
3. Use Amazon Bedrock for image descriptions and visual question answering.
4. Store uploaded images securely in Amazon S3.
5. Process requests using AWS Lambda.
6. Maintain analysis history using Amazon DynamoDB.
7. Implement authentication and authorization.
8. Monitor application activity and failures.
9. Deploy the infrastructure using Infrastructure as Code.
10. Keep the architecture scalable and cost-conscious.

---

## 3. Key Features

### 3.1 Image Intelligence

#### Label Detection

**AWS Service:** Amazon Rekognition  
**API:** `DetectLabels`

Identifies objects, scenes, activities, and other supported visual elements in an image.

Example:

- Input: Image of a dog in a garden.
- Output: Dog, Grass, Garden, Outdoor, Nature.

The API returns detected labels and associated confidence values.

#### Image Properties

**AWS Service:** Amazon Rekognition  
**API:** `DetectLabels` with image properties enabled.

Analyzes supported image properties, including:

- Dominant colors.
- Foreground and background colors.
- Image quality information.
- Brightness, sharpness, and contrast information where supported.

This feature helps understand the visual characteristics of uploaded images.

### 3.2 Content Safety

#### Image Moderation

**AWS Service:** Amazon Rekognition  
**API:** `DetectModerationLabels`

Detects potentially inappropriate or unsafe content in uploaded images.

The application can display:

- Moderation categories.
- Detected moderation labels.
- Confidence scores.
- Configurable review thresholds.

Moderation results should be treated as indicators for review rather than definitive decisions.

### 3.3 Face Studio

#### Facial Analysis

**AWS Service:** Amazon Rekognition  
**API:** `DetectFaces`

Detects faces and returns supported facial attributes.

Possible results include:

- Face bounding boxes.
- Age-range estimates.
- Facial landmarks.
- Face orientation.
- Supported facial expression attributes.
- Confidence scores.

#### Face Comparison

**AWS Service:** Amazon Rekognition  
**API:** `CompareFaces`

Compares faces between two uploaded images.

The application displays:

- Similarity scores.
- Matching face information.
- Face bounding boxes.
- Comparison results.

This feature is intended for voluntary, consent-based demonstrations and must not be treated as conclusive identity verification.

#### Face Liveness

**AWS Service:** Amazon Rekognition Face Liveness  
**APIs:**
- `CreateFaceLivenessSession`
- `GetFaceLivenessSessionResults`

Checks whether a face capture appears to come from a live person rather than a presentation attack.

Unlike ordinary image analysis, this feature requires a live camera session and a supported client-side experience, such as the AWS Amplify FaceLivenessDetector component.

**Note:** Face Liveness is a separate interactive workflow, not a standard static image-upload operation.

### 3.4 Celebrity Finder

**AWS Service:** Amazon Rekognition  
**API:** `RecognizeCelebrities`

Detects supported recognized celebrities in an image.

The application can display:

- Returned celebrity matches.
- Confidence values.
- Face bounding boxes.
- Additional information returned by the service.

Recognition results are limited to supported matches and should not be treated as conclusive identity verification.

### 3.5 OCR Studio – Text Detection

**AWS Service:** Amazon Rekognition  
**API:** `DetectText`

Extracts text from uploaded images.

Example use cases:

- Extracting text from signboards.
- Reading text from posters.
- Extracting words from screenshots.
- Reading text from product labels.

The application can display detected words, lines, and their confidence values.

### 3.6 AI Image Assistant

**AWS Service:** Amazon Bedrock

Provides generative AI capabilities for uploaded images.

#### AI Image Description

Generates a natural-language description of an uploaded image.

Example:

Input: An image containing a person riding a bicycle on a road.

Possible output:

"A person is riding a bicycle along an outdoor road surrounded by trees."

#### Visual Question Answering

Allows users to ask questions about an uploaded image.

Example questions:

- What objects are visible in this image?
- Describe the background.
- What is the main subject?
- Is there any text visible?
- Describe the scene in detail.

The backend sends the image and question to a compatible multimodal Bedrock model.

Model availability and image-input support must be checked for the selected AWS Region.

### 3.7 Optional Text Intelligence

**AWS Service:** Amazon Comprehend

Text extracted through OCR can optionally be sent to Amazon Comprehend for:

- Sentiment analysis.
- Entity detection.
- Key phrase extraction.
- Language detection.

Comprehend analyzes text, not raw images.

### 3.8 Optional Document Intelligence

**AWS Service:** Amazon Textract

Can be integrated later for document-specific processing, including:

- Form extraction.
- Table extraction.
- Document text extraction.

Textract is an optional extension rather than a required part of the core image visualizer.

---

## 4. AWS Architecture

### Architecture Diagram

```mermaid
flowchart TD
    A[User] --> B[React Web Application]
    B --> C[Amazon Cognito]
    B --> D[Amazon API Gateway]

    D --> E[Upload Lambda]
    E --> F[(Amazon S3)]

    B -->|Direct upload using presigned URL| F

    D --> G[Analysis Coordinator Lambda]
    G --> H[(Amazon DynamoDB)]
    G --> I[Amazon SQS]

    I --> J[Analysis Worker Lambda]

    J --> K[Amazon Rekognition]
    J --> L[Amazon Bedrock]
    J --> M[Amazon Comprehend]

    J --> H

    B --> D
    D --> N[Results Lambda]
    N --> H

    J --> O[Amazon CloudWatch]
    G --> O
    N --> O
```

### Architecture Explanation

1. The user accesses the React frontend.
2. Amazon Cognito authenticates the user.
3. API Gateway receives authenticated API requests.
4. The upload Lambda generates a short-lived S3 presigned URL.
5. The frontend uploads the image directly to Amazon S3.
6. The user selects the required image-analysis operations.
7. The analysis coordinator validates the request.
8. The job details are stored in DynamoDB.
9. SQS sends the analysis job to the worker Lambda.
10. The worker invokes the selected Rekognition and Bedrock services.
11. Analysis results are stored in DynamoDB.
12. The frontend retrieves and displays the results.
13. CloudWatch collects logs and monitoring metrics.

For the initial MVP, processing can begin with a simpler Lambda workflow. SQS can be added when asynchronous processing and retry handling are required.

### Face Liveness Architecture

Face Liveness uses a separate session-based workflow:

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant API
    participant Lambda
    participant Rekognition

    User->>Frontend: Start liveness verification
    Frontend->>API: Request session
    API->>Lambda: Create session
    Lambda->>Rekognition: CreateFaceLivenessSession
    Rekognition-->>Lambda: Session ID
    Lambda-->>Frontend: Return session information
    Frontend->>Rekognition: Live camera capture
    Frontend->>API: Request session result
    API->>Lambda: Retrieve result
    Lambda->>Rekognition: GetFaceLivenessSessionResults
    Rekognition-->>Lambda: Liveness result
    Lambda-->>Frontend: Display result
```

---

## 5. Technology Stack

| Category | Technology |
|---|---|
| Frontend | React.js |
| Build Tool | Vite |
| Styling | Tailwind CSS |
| Backend | Python |
| Cloud Platform | AWS |
| Compute | AWS Lambda |
| API | Amazon API Gateway |
| Storage | Amazon S3 |
| Computer Vision | Amazon Rekognition |
| Generative AI | Amazon Bedrock |
| Authentication | Amazon Cognito |
| Database | Amazon DynamoDB |
| Message Queue | Amazon SQS |
| Text Analysis | Amazon Comprehend |
| Monitoring | Amazon CloudWatch |
| Infrastructure as Code | AWS SAM / Terraform |
| Version Control | Git and GitHub |

---

## 6. Project Structure

```text
ai-image-visualizer/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── features/
│   │   │   ├── labels/
│   │   │   ├── image-properties/
│   │   │   ├── moderation/
│   │   │   ├── faces/
│   │   │   ├── celebrities/
│   │   │   ├── text-detection/
│   │   │   └── bedrock-assistant/
│   │   ├── services/
│   │   ├── hooks/
│   │   ├── types/
│   │   └── App.jsx
│   ├── package.json
│   └── vite.config.js
│
├── backend/
│   ├── functions/
│   │   ├── create_upload/
│   │   ├── start_analysis/
│   │   ├── analysis_worker/
│   │   ├── get_analysis/
│   │   ├── face_liveness/
│   │   └── common/
│   ├── tests/
│   └── requirements.txt
│
├── infrastructure/
│   ├── template.yaml
│   └── README.md
│
├── docs/
│   ├── architecture.md
│   ├── api.md
│   ├── security.md
│   └── screenshots/
│
├── scripts/
│   ├── deploy.sh
│   ├── test-aws.sh
│   └── cleanup.sh
│
├── .env.example
├── .gitignore
├── LICENSE
└── README.md
```

This is the proposed repository structure. Add folders and files as the corresponding functionality is implemented.

---

## 7. Application Workflow

### Image Upload Workflow

1. User signs in.
2. User selects an image.
3. Frontend validates the file type and size.
4. Frontend requests an upload URL.
5. Backend generates a presigned S3 URL.
6. Image is uploaded directly to S3.
7. User selects the required analysis features.
8. Backend creates an analysis job.
9. AWS AI services process the image.
10. Results are displayed in the dashboard.

### Analysis Workflow

```mermaid
flowchart TD
    A[Upload Image] --> B[Validate Image]
    B --> C[Store in S3]
    C --> D[Select AI Features]
    D --> E[Create Analysis Job]
    E --> F[Invoke AWS AI Services]
    F --> G[Store Results]
    G --> H[Display Results]
```

---

## 8. AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon S3 | Stores uploaded images |
| AWS Lambda | Executes backend processing |
| Amazon API Gateway | Exposes secure API endpoints |
| Amazon Rekognition | Performs image analysis |
| Amazon Bedrock | Generates image descriptions and answers questions |
| Amazon Cognito | Handles user authentication |
| Amazon DynamoDB | Stores analysis metadata and history |
| Amazon SQS | Supports asynchronous processing |
| Amazon CloudWatch | Logs and monitors application activity |
| AWS IAM | Controls access to AWS resources |
| Amazon Comprehend | Optional text sentiment and entity analysis |
| Amazon Textract | Optional document extraction |

---

## 9. Prerequisites

Install the following tools:

- AWS Account.
- AWS CLI v2.
- Python 3.12 or another supported Lambda runtime.
- Node.js LTS.
- npm.
- Git.
- AWS SAM CLI or Terraform.
- Docker (if required for local Lambda builds).

Verify AWS configuration:

```bash
aws --version
aws sts get-caller-identity
aws configure get region
```

Configure AWS credentials using:

```bash
aws configure
```

Use an appropriately scoped IAM identity. Never commit AWS access keys or secret credentials to GitHub.

---

## 10. Local Setup

### Clone Repository

```bash
git clone https://github.com/7dipali8/ai-image-visualizer.git
cd ai-image-visualizer
```

### Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

### Backend Setup

From the project root:

```bash
cd backend
python -m venv .venv
```

Activate the virtual environment in Git Bash:

```bash
source .venv/Scripts/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## 11. AWS Configuration

### Amazon S3

Create a dedicated private bucket for uploaded images.

```bash
aws s3 mb s3://YOUR-UNIQUE-BUCKET-NAME --region YOUR_REGION
```

Recommended configuration:

- Block public access.
- Enable default encryption.
- Use private object storage.
- Generate short-lived presigned URLs.
- Configure lifecycle expiration for temporary uploads.
- Restrict access using IAM policies.

### Amazon Rekognition

Enable and test the required Rekognition APIs:

- DetectLabels
- DetectModerationLabels
- DetectFaces
- CompareFaces
- RecognizeCelebrities
- DetectText
- Face Liveness session APIs

### Amazon Bedrock

1. Open the Amazon Bedrock console.
2. Select the deployment Region.
3. Review available foundation models.
4. Select a model that supports image input.
5. Review model access requirements.
6. Configure the Lambda execution role.
7. Test image description and visual question answering.

Verify current model availability and pricing before selecting a model.

### IAM

Create separate IAM execution roles for Lambda functions.

Grant only the required permissions, such as:

- S3 upload and read access.
- Rekognition API permissions.
- Bedrock model invocation permissions.
- DynamoDB read/write access.
- SQS send/receive access.
- CloudWatch logging permissions.

Avoid using unrestricted administrator permissions for application Lambda functions.

---

## 12. Environment Variables

Create a `.env` file from `.env.example`.

Example:

```env
APP_ENV=development
AWS_REGION=YOUR_REGION

VITE_API_BASE_URL=YOUR_API_ENDPOINT

IMAGE_BUCKET_NAME=YOUR_BUCKET_NAME
ANALYSIS_TABLE_NAME=YOUR_TABLE_NAME
ANALYSIS_QUEUE_URL=YOUR_QUEUE_URL

BEDROCK_MODEL_ID=YOUR_MODEL_ID

MAX_UPLOAD_SIZE_MB=10
ALLOWED_IMAGE_TYPES=image/jpeg,image/png
```

These are placeholders. Replace them with values generated by your infrastructure deployment.

**Security:** Never place AWS secret keys or private credentials in frontend environment variables. Vite exposes `VITE_` variables to browser code.

---

## 13. Deployment

The recommended deployment method is AWS SAM.

Validate the infrastructure template:

```bash
sam validate --lint
```

Build the application:

```bash
sam build
```

Deploy the application:

```bash
sam deploy --guided
```

Review the resources and permissions before confirming deployment.

For subsequent deployments:

```bash
sam deploy
```

### Deployment Verification

Verify the CloudFormation stack:

```bash
aws cloudformation describe-stacks \
  --stack-name ai-image-visualizer \
  --region YOUR_REGION
```

Verify:

- Frontend accessibility.
- Authentication.
- Image upload.
- Rekognition responses.
- Bedrock invocation.
- DynamoDB result storage.
- CloudWatch logs.
- Unauthorized access rejection.

Do not publish a deployment URL until the application is actually deployed and verified.

---

## 14. API Endpoints

Proposed API design:

| Method | Endpoint | Description |
|---|---|---|
| POST | `/uploads/presign` | Generate S3 upload URL |
| POST | `/analyses` | Start image analysis |
| GET | `/analyses` | List analysis history |
| GET | `/analyses/{id}` | Get analysis results |
| DELETE | `/analyses/{id}` | Delete analysis |
| POST | `/face-liveness/sessions` | Create liveness session |
| GET | `/face-liveness/sessions/{id}` | Retrieve liveness results |
| POST | `/face-comparisons` | Compare two images |
| POST | `/bedrock/image-questions` | Ask questions about an image |

### Example Request

```json
{
  "imageId": "example-image-id",
  "features": [
    "LABELS",
    "IMAGE_PROPERTIES",
    "TEXT",
    "MODERATION"
  ]
}
```

The backend must validate the feature list against an allow-list and verify that the authenticated user owns the referenced image.

---

## 15. Security Implementation

Security is an important part of this project.

### Authentication

- Use Amazon Cognito.
- Validate JWT tokens in the backend.
- Protect private API endpoints.
- Associate analysis records with authenticated users.

### Storage Security

- Keep S3 buckets private.
- Use presigned URLs with short expiry times.
- Enable encryption.
- Restrict object access using IAM.
- Validate file formats and upload size.

### IAM Security

- Follow least-privilege access.
- Use separate roles for separate Lambda functions.
- Avoid hardcoded AWS credentials.
- Never commit secrets to GitHub.

### Face Data Privacy

- Make face-related features opt-in.
- Obtain informed user consent.
- Explain the purpose of processing.
- Limit access and retention of face-related data.
- Provide deletion controls.
- Do not infer sensitive attributes or use results for high-impact decisions.

---

## 16. Cost Optimization

This project uses serverless services to reduce the need for continuously running infrastructure.

Cost optimization practices:

1. Avoid always-on EC2 instances.
2. Avoid EKS for this application.
3. Avoid NAT Gateways unless genuinely required.
4. Use small test images.
5. Invoke only the selected Rekognition operations.
6. Limit Bedrock model requests.
7. Configure S3 lifecycle policies.
8. Set CloudWatch log retention.
9. Monitor AWS Billing and Cost Explorer.
10. Delete unused resources after testing.

### AWS Pricing References

- [Amazon Rekognition Pricing](https://aws.amazon.com/rekognition/pricing/)
- [Amazon Bedrock Pricing](https://aws.amazon.com/bedrock/pricing/)
- [AWS Lambda Pricing](https://aws.amazon.com/lambda/pricing/)
- [Amazon S3 Pricing](https://aws.amazon.com/s3/pricing/)
- [Amazon API Gateway Pricing](https://aws.amazon.com/api-gateway/pricing/)
- [AWS Pricing Calculator](https://calculator.aws/)

Actual costs depend on Region, API usage, model selection, storage, and data transfer. AWS Budgets and billing alerts notify you about spending but do not automatically cap it.

---

## 17. Testing

### Functional Testing

- Image upload.
- Label detection.
- Image properties.
- Content moderation.
- Facial analysis.
- Face comparison.
- Face liveness.
- Celebrity recognition.
- Text detection.
- Bedrock image description.
- Visual question answering.

### Security Testing

- Invalid file upload.
- Oversized image upload.
- Unauthorized API requests.
- Invalid authentication tokens.
- Access to another user's image.
- Expired presigned URLs.
- Invalid feature names.

### Integration Testing

Verify that:

- S3 stores images successfully.
- Lambda invokes the required AWS services.
- DynamoDB stores job status and results.
- API Gateway returns expected responses.
- CloudWatch records application errors.

Use synthetic, public-domain, or explicitly consented test images.

---

## 18. Monitoring and Logging

**AWS Service:** Amazon CloudWatch

CloudWatch can monitor:

- Lambda invocation count.
- Lambda execution duration.
- Lambda errors and throttles.
- API Gateway errors.
- SQS queue depth.
- DynamoDB request metrics.
- Application processing failures.

Use structured logs containing request IDs, analysis IDs, processing duration, and sanitized error information.

Do not log raw images, credentials, access tokens, or unnecessary personal information.

---

## 19. Cleanup

Delete project resources after testing to avoid unnecessary AWS charges.

If deployed through CloudFormation, inspect the stack first:

```bash
aws cloudformation describe-stacks \
  --stack-name ai-image-visualizer \
  --region YOUR_REGION
```

List its resources:

```bash
aws cloudformation list-stack-resources \
  --stack-name ai-image-visualizer \
  --region YOUR_REGION
```

Delete the stack after reviewing its contents:

```bash
aws cloudformation delete-stack \
  --stack-name ai-image-visualizer \
  --region YOUR_REGION
```

Wait for deletion:

```bash
aws cloudformation wait stack-delete-complete \
  --stack-name ai-image-visualizer \
  --region YOUR_REGION
```

### S3 Cleanup

Only use these commands after confirming the bucket is dedicated to this project and contains no data you need:

```bash
aws s3 rm s3://YOUR-UNIQUE-BUCKET-NAME --recursive
```

Then delete the bucket:

```bash
aws s3api delete-bucket \
  --bucket YOUR-UNIQUE-BUCKET-NAME \
  --region YOUR_REGION
```

If bucket versioning is enabled, delete object versions and delete markers as well.

Finally, audit remaining Lambda functions, API Gateway APIs, DynamoDB tables, SQS queues, CloudWatch log groups, Cognito pools, IAM roles, and any resources created outside CloudFormation.

Never delete shared or unrelated AWS resources.

---

## 20. Development Roadmap

| Phase | Implementation |
|---|---|
| Phase 1 | GitHub repository and architecture design |
| Phase 2 | S3 bucket and secure image upload |
| Phase 3 | Lambda backend and API Gateway |
| Phase 4 | Rekognition label detection and image properties |
| Phase 5 | Image moderation and facial analysis |
| Phase 6 | Face comparison and celebrity recognition |
| Phase 7 | OCR and text detection |
| Phase 8 | Face Liveness integration |
| Phase 9 | Bedrock image description and visual Q&A |
| Phase 10 | Cognito authentication and DynamoDB history |
| Phase 11 | SQS processing and CloudWatch monitoring |
| Phase 12 | Testing, security review, deployment, and cleanup |

**Estimated development time:** Approximately 12–15 focused working days for a tested portfolio version. Actual time depends on service availability, implementation complexity, and troubleshooting.

---

## 21. Future Enhancements

Potential improvements include:

- Amazon Textract document processing.
- Amazon Comprehend sentiment analysis.
- Rekognition Custom Labels.
- AWS Step Functions orchestration.
- SNS notifications.
- Downloadable analysis reports.
- Image annotation overlays.
- User-specific analysis history.
- GitHub Actions CI/CD.
- Terraform-based infrastructure deployment.
- Separate development and production environments.

---

## 22. Learning Outcomes

This project demonstrates hands-on experience with:

- AWS serverless architecture.
- Amazon S3.
- AWS Lambda.
- Amazon API Gateway.
- Amazon Rekognition.
- Amazon Bedrock.
- Amazon Cognito.
- Amazon DynamoDB.
- Amazon SQS.
- AWS IAM.
- Amazon CloudWatch.
- Python and Boto3.
- React and Vite.
- Infrastructure as Code.
- Cloud security and cost optimization.

---

## 23. Author

**Dipali Dehankar**

GitHub: [7dipali8](https://github.com/7dipali8)

Project: **AI Image Visualizer & Intelligence Platform**

---

## 24. References

- [Amazon Rekognition Documentation](https://docs.aws.amazon.com/rekognition/latest/dg/what-is.html)
- [Amazon Rekognition API Reference](https://docs.aws.amazon.com/rekognition/latest/APIReference/Welcome.html)
- [Amazon Rekognition Face Liveness](https://docs.aws.amazon.com/rekognition/latest/dg/face-liveness.html)
- [Amazon Bedrock Documentation](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html)
- [AWS Lambda Documentation](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)
- [Amazon S3 Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [AWS SAM Documentation](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html)
- [Amazon Cognito Documentation](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-identity-pools.html)

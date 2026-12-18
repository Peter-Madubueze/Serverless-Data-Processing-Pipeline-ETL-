# Serverless ETL Pipeline with AWS Lambda

This repository contains a serverless ETL pipeline prototype that uses AWS Lambda, Amazon S3, and Amazon DynamoDB. The intended flow is:

- **Extract** data from an S3 bucket
- **Transform** the data (convert text to uppercase)
- **Load** the transformed data into a DynamoDB table

## Prototype Scope

This is a prototype of the extract, transform, and load flow. The Lambda handlers and CloudFormation template lay out the pipeline; the next steps below prepare it for deployment.

Current limitations:

- `cloudformation/etl-pipeline.yaml` still contains placeholder values (`your-account-id`, `your-lambda-role`, `your-code-bucket`) and sets the Lambda runtime to Python 3.8.
- `lambda/load.py` currently writes a static record ID (`'1'`).

Replace those placeholders and review the Lambda handlers before attempting any deployment.

## Repository Layout

- `lambda/extract.py` — Reads an object from S3 using the incoming S3 event and returns the file contents.
- `lambda/transform.py` — Converts the extracted text to uppercase.
- `lambda/load.py` — Writes the transformed payload to the `ETLProcessedData` DynamoDB table with a static `id` of `'1'`.
- `cloudformation/etl-pipeline.yaml` — CloudFormation template for the three Lambda functions and the DynamoDB table.
- `doc/setup.md` — Setup notes for the pipeline components.

## Prerequisites

- AWS account with IAM permissions to manage Lambda, S3, and DynamoDB.
- AWS CLI and AWS SAM/CloudFormation for deploying resources.

## Getting Started

1. **Clone the repository**:
   ```bash
   git clone https://github.com/Peter-Madubueze/Serverless-Data-Processing-Pipeline-ETL-.git
   cd Serverless-Data-Processing-Pipeline-ETL-
   ```

2. Review `doc/setup.md` for component setup notes.
3. Review `cloudformation/etl-pipeline.yaml` and replace the placeholder account ID, IAM role, and code bucket before any deployment.
4. Review the Lambda handlers in `lambda/` and confirm they match the intended extract, transform, and load behavior.

## Roadmap

- Parameterize the CloudFormation template so account ID, IAM role, and code bucket are supplied as parameters instead of hardcoded placeholders.
- Upgrade the Lambda runtime from Python 3.8 to Python 3.12 or later.
- Generate unique record IDs in `lambda/load.py` instead of writing the static ID `'1'`.
- Add unit tests for the extract, transform, and load handlers.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).

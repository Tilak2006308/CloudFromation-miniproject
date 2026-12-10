# Cloud File Upload with AWS CloudFormation

A web application that uploads files to Amazon S3 and sends an email notification for each upload. The infrastructure is deployed with AWS CloudFormation in `ap-southeast-2` (Sydney).

## Features

- Web upload page hosted on Amazon EC2
- Accepts TXT, PDF, PNG and JPG files up to 5 MiB
- Stores files in S3 under `uploads/`, with a unique prefix on each file name
- Emails a readable upload summary through Amazon SNS

## Architecture

```mermaid
flowchart LR
    U[User browser] -->|HTTP| E[EC2 web server]
    E -->|IAM role| S[S3 bucket]
    S -->|Object created| L[Lambda formatter]
    L --> N[SNS topic]
    N --> M[Email]
    CF[CloudFormation] -.provisions.-> E & S & L & N
```

| Service | Role in the project |
|---|---|
| CloudFormation | Creates and updates the stack `cfn-file-upload-project` |
| VPC, subnet, internet route | Network for the web server |
| Security group | Limits HTTP access to the `AllowedHttpCIDR` range |
| EC2 | Runs the upload application |
| IAM | Role and instance profile for the web server |
| S3 | Stores uploaded files |
| Lambda | Turns the S3 event into a readable message |
| SNS | Delivers the email |

## Project walkthrough

### 1. Create the stack

CloudFormation provisions the IAM role, instance profile, networking and other resources.

![Stack creation events](screenshots/01-stack-creation.png)

### 2. Upload a file

The web page confirms that S3 accepted the file. Email delivery happens asynchronously.

![Successful upload](screenshots/02-upload-success.png)

### 3. First notification: raw JSON

At first, S3 published its event to SNS as it was, so the email contained raw JSON that was hard to read.

![Raw S3 event email](screenshots/03-raw-s3-notification.png)

### 4. Update the stack

A change set was executed on 10 December 2026 at 15:07 IST to update the deployment.

![Executed change set](screenshots/04-stack-update.png)

### 5. Improved notification

After the update, the email shows the file name, bucket, size, Region, upload time, object key and status.

![Formatted upload email](screenshots/05-formatted-email.png)

### 6. Stack outputs

The outputs list the application URL and the identifiers of the main resources.

![Stack outputs](screenshots/06-stack-outputs.png)

## Deployment

1. In the CloudFormation console, choose **Create stack** and upload the project template.
2. Fill in the parameters. Set `AllowedHttpCIDR` to your public IPv4 address, for example `203.0.113.10/32`.
3. Acknowledge IAM resource creation and submit.
4. Confirm the SNS subscription from the email AWS sends you.
5. When the stack is complete, open `ApplicationURL` from the **Outputs** tab.
6. Upload a test file and check your inbox.

## Notes and limitations

- The application uses plain HTTP, so upload dummy files only.
- The public IP can change if the instance is stopped and started. Use the current `ApplicationURL` output. An Elastic IP would keep the address fixed.

## Cleanup

Empty the S3 bucket (including old versions, if versioning is on), then delete the stack to avoid further charges.

## Possible improvements

- Add HTTPS
- Add user authentication
- Assign an Elastic IP

## Author

Tilak Dhuli

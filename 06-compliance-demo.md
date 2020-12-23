# AWS Audit Manager

## Use the Console
1. From your [Cloud9](https://console.aws.amazon.com/cloud9/) terminal and type: `aws s3 mb s3://csoa-6-$(aws sts get-caller-identity --output text --query 'Account')`.
1. Go to the [AWS Audit Manager console](https://console.aws.amazon.com/auditmanager/home).
1. Click the **Launch AWS Audit Manager** button.
1. Click the **Create assessment** button.
1. Enter a name in the **Assessment name** field (e.g. `csoa-6`).
1. Select the **csoa-6-ACCOUNTID** S3 bucket you created from the AWS CLI.
1. Leave the Cost-saving setting at the *After 30-minute (default)*.


## Provision AWS Audit Manager with CloudFormation
* [Audit Manager Assessment](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-auditmanager-assessment.html)

# Other Resources

[Standardized Architecture for PCI DSS Compliance on AWS](https://aws.amazon.com/quickstart/architecture/compliance-pci/)

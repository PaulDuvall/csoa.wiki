# AWS Audit Manager

### Update AWS version in CloudShell
1. From [AWS CloudShell](https://console.aws.amazon.com/cloudshell/home?region=us-east-1), run the following commands: 
```
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install --bin-dir /usr/local/bin --install-dir /usr/local/aws-cli --update
```
Type the following to ensure that **aws-cli/2.1x** is installed. 
```
aws --version
```


## Create an Assessment with the Console
1. From your [Cloud9](https://console.aws.amazon.com/cloud9/) terminal and type: `aws s3 mb s3://csoa-6-$(aws sts get-caller-identity --output text --query 'Account')`.
1. Go to the [AWS Audit Manager console](https://console.aws.amazon.com/auditmanager/home).
1. Click the **Launch AWS Audit Manager** button.
1. Click the **Create assessment** button.
1. Enter a name in the **Assessment name** field (e.g. `csoa-6-console`).
1. Select the **csoa-6-ACCOUNTID** S3 bucket you created from the AWS CLI.
1. In the **Framework** section, enter `AWS Audit Manager Sample Framework`.
1. Click the **Next** button.
1. From the **AWS accounts** pane, choose your current AWS account and click **Next**.
1. From the **AWS services** pane, select the top checkbox that chooses all AWS services and click **Next**.
1. From the **Audit owners** pane, select your user and click **Next**.
1. From the **Review and create** pane, review your selections and click the **Create assessment** button.

The Audit Manager assessment begins. You will need to wait up to 24 hours to view collected evidence.

1. Review the various components in the AWS Audit Manager console. 

## Provision AWS Audit Manager with CloudFormation

* [Audit Manager Assessment](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-auditmanager-assessment.html)


Create an empty JSON file:

```
mkdir ~/environment/csoa-6
cd ~/environment/csoa-6
touch audit-manager-policy.json
```
1. Create an S3 bucket from the command line: `aws s3 mb s3://csoa-6-$(aws sts get-caller-identity --output text --query 'Account')`.
1. Copy the contents from **[audit-manager-policy.json](https://raw.githubusercontent.com/PaulDuvall/csoa/master/lesson6-compliance/audit-manager-policy.json?token=AAMLKO32S5ORPQAJFWOQ3XC77RZDK)** to your local **audit-manager-policy.json** file in Cloud9 and save it. 
1. Run the following command to create an IAM Role. 

```
aws iam create-role --role-name csoa-6-audit-role --assume-role-policy-document file://audit-manager-policy.json
```

Create an empty YAML file.

```
cd ~/environment/csoa-6
touch audit.yml
```
1. Copy the contents from **[audit.yml](https://raw.githubusercontent.com/PaulDuvall/csoa/master/lesson6-compliance/audit.yml?token=AAMLKO7HHUEMM2WG7C6DN4S76XKAY)** to your local **audit.yml** file in Cloud9 and save it. 
1. Run the command below to launch a CloudFormation stack that generates an Audit Manager assessment. 

```
aws cloudformation create-stack --stack-name csoa-6-auditmanager --capabilities CAPABILITY_IAM CAPABILITY_AUTO_EXPAND --disable-rollback --template-body file://audit.yml
```

It takes less than 1 minute to launch the stack and the Audit Manager assessment begins. You will need to wait up to 24 hours to view collected evidence. You can visit the [Audit Manager](https://console.aws.amazon.com/auditmanager) console to see the assessment configuration.

# Delete all Resources

Run the command below to delete the resources provisioned in this demo. 

```
aws s3api list-buckets --query 'Buckets[?starts_with(Name, `csoa-6-`) == `true`].[Name]' --output text | xargs -I {} aws s3 rb s3://{} --force

aws iam delete-role --role-name csoa-6-audit-role
aws iam list-instance-profiles-for-role --role-name csoa-cloud9-instance-role
aws iam remove-role-from-instance-profile --instance-profile-name instance-profile-name --role-name csoa-cloud9-instance-role
aws iam delete-role --role-name csoa-cloud9-instance-role
aws auditmanager list-assessments
aws auditmanager delete-assessment --assessment-id ASSESSMENT-ID
aws cloudformation delete-stack --stack-name csoa-6-auditmanager
```

1. Go to the [Cloud9](https://console.aws.amazon.com/cloud9/home?region=us-east-1) console and *select* the environment you created in Lesson 1 (e.g. `#csoa-` *yourinitials*).
2. Click the **Delete** button.
3. Type `Delete` in the text box and click the **Delete** button. Your environment will be terminated. 

# Other Resources

## CLI

Create an empty JSON file:

```
touch audit-manager-policy.json
```

1. Copy the contents from **[auditmanager.json](https://raw.githubusercontent.com/PaulDuvall/csoa/master/lesson6-compliance/audit-manager-policy.json?token=AAMLKO4KTVC744R7HI5LHNS76R64I)** to your local **auditmanager.json** file in Cloud9 and save it. 
1. Modify all references to `123456789012` with your AWS account id in the **auditmanager.json** file. You can get your AWS account id by typing `aws sts get-caller-identity --output text --query 'Account'` from the CLI.
1. Run the command below to create an AWS Audit Manager assessment. 

```
aws auditmanager create-assessment --cli-input-json file://auditmanager.json
```

1. Go to the [AWS Audit Manager console](https://console.aws.amazon.com/auditmanager/home) to see the new assessment.

# Resources
* [AWS Audit Manager Simplifies Audit Preparation](https://aws.amazon.com/blogs/aws/aws-audit-manager-simplifies-audit-preparation/)
* [Standardized Architecture for PCI DSS Compliance on AWS](https://aws.amazon.com/quickstart/architecture/compliance-pci/)
* [DevSecOps for auto healing PCI DSS 3.2.1 violations in AWS using custom AWS Config conformance packs, AWS Systems Manager and AWS CodePipeline](https://aws.amazon.com/blogs/mt/devsecops-auto-healing-pci-dss-3-2-1-violations-aws-using-custom-aws-config-conformance-packs-aws-systems-manager-aws-codepipeline/)
* [Automate FedRAMP controls in your AWS environment using AWS Config conformance packs](https://aws.amazon.com/blogs/mt/automate-fedramp-controls-aws-environment-using-aws-config-conformance-packs/)
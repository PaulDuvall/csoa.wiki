# Security Hub Workshop

The code in this demo is from the [AWS Security Hub Workshop](https://security-hub-workshop.awssecworkshops.com/) authored by AWS. 

## Launch a CloudFormation Stack

* From your [Cloud9](https://console.aws.amazon.com/cloud9/) terminal, run the following commands to get the latest code from the AWS Security Hub Workshop.

```
mkdir ~/environment/csoa-3
cd ~/environment/csoa-3
git clone https://github.com/aws-samples/aws-security-hub-workshop.git
cd ~/environment/csoa-3/aws-security-hub-workshop/templates
```

* Launch the CloudFormation stack by running the command below.

```
aws cloudformation create-stack --stack-name csoa-3-securityhub --capabilities CAPABILITY_IAM CAPABILITY_AUTO_EXPAND --disable-rollback --template-body file://sechub-workshop-setup-template.json --parameters ParameterKey=EnableGuardDuty,ParameterValue="No-GuardDuty is already enabled" ParameterKey=EnableSecurityHub,ParameterValue="No-Security Hub is already enabled" ParameterKey=EnableConfig,ParameterValue="Yes-Enable Config"
```

It takes about 4 minutes to launch AWS Security Hub and related stack resources in your AWS account. 

## Access Consoles

After the CloudFormation stacks (main and nested stacks) are complete, go to the web consoles for Security Hub, Config, GuardDuty, Inspector, and Secrets Manager to see the resources that were created when launching the stack. See the links below. 

* Go to the [AWS CloudFormation Console](https://console.aws.amazon.com/cloudformation/) (search for the stacks beginning with `csoa-3-`). There is one main stack and five nested stacks. These nested stacks provision the Security Hub, Config, GuardDuty, Inspector, and Secrets Manager resources.
* Go to the [AWS Security Hub Console](https://console.aws.amazon.com/securityhub/) and click on the **Summary**, **Security standards**, **Insights**, **Findings**, and **Integrations** links.
* Go to the [AWS Config Console](https://console.aws.amazon.com/config/) and click on the Conformance packs, Rules, Resources, Aggregators, Rules, Resources, Authorizations, Advanced queries, and Settings links.
* Go to the [Amazon GuardDuty Console](https://console.aws.amazon.com/guardduty/).
* Go to the [Amazon Inspector Console](https://console.aws.amazon.com/inspector/).
* Go to the [AWS Secrets Manager Console](https://console.aws.amazon.com/secretsmanager/).

# View the Source Files
* In your [Cloud9](https://console.aws.amazon.com/cloud9/) environment, go to the **csoa-3/aws-security-hub-workshop/templates** directory and open each of the files to review the contents. 

# Delete CloudFormation Stacks

* Once you've completed the demo, delete the CloudFormation stacks with the commands below.

```
aws s3api list-buckets --query 'Buckets[?starts_with(Name, `csoa-3-`) == `true`].[Name]' --output text | xargs -I {} aws s3 rb s3://{} --force

aws cloudformation delete-stack --stack-name csoa-3-securityhub
```

# Resources
* [Automated Response and Remediation with AWS Security Hub](https://aws.amazon.com/blogs/security/automated-response-and-remediation-with-aws-security-hub/)
* [Continuous compliance monitoring with Chef InSpec and AWS Security Hub](https://aws.amazon.com/blogs/security/continuous-compliance-monitoring-with-chef-inspec-and-aws-security-hub/)
* [Nine AWS Security Hub best practices](https://aws.amazon.com/blogs/security/nine-aws-security-hub-best-practices/)


# Security Hub Workshop

* Get the latest code from AWS Samples by running the command below. 

```
mkdir security-hub
cd security-hub
git clone https://github.com/aws-samples/aws-security-hub-workshop.git
cd aws-security-hub-workshop/templates
```

* Launch a CloudFormation stack by running the command below. 


```
aws cloudformation create-stack --stack-name csoa-3-securityhub --capabilities CAPABILITY_IAM CAPABILITY_AUTO_EXPAND --disable-rollback --template-body file://sechub-workshop-setup-template.json --parameters ParameterKey=EnableGuardDuty,ParameterValue="No-GuardDuty is already enabled" ParameterKey=EnableSecurityHub,ParameterValue="No-Security Hub is already enabled" ParameterKey=EnableConfig,ParameterValue="Yes-Enable Config"
```

## Access Consoles

After the CloudFormation stacks (main and nested stacks) are complete, go to the web consoles for Securty Hub, Config, GuardDuty, Inspector, and Secrets Manager to see the resources that were created when launching the stack. See the links below. 

* [AWS Security Hub Console](https://console.aws.amazon.com/securityhub/)
* [AWS Config Console](https://console.aws.amazon.com/config/)
* [AWS GuardDuty Console](https://console.aws.amazon.com/guardduty/)
* [AWS Inspector Console](https://console.aws.amazon.com/inspector/)
* [AWS Secrets Manager Console](https://console.aws.amazon.com/secretsmanager/)


# Integrating AWS CloudFormation security tests with AWS Security Hub and AWS CodeBuild reports

[Integrating AWS CloudFormation security tests with AWS Security Hub and AWS CodeBuild reports](https://aws.amazon.com/blogs/security/integrating-aws-cloudformation-security-tests-with-aws-security-hub-and-aws-codebuild-reports/)



**NOTE: Getting a CodeBuild failure on the _Integrating AWS CloudFormation security tests with AWS Security Hub and AWS CodeBuild reports_ example and the _Automated Response and Remediation with AWS Security Hub_ seems too superficial for what I'm seeking

```
aws cloudformation create-stack --stack-name securityhub-detection --template-body file:///home/ec2-user/environment/tmp/cfn-security-scan-integration/main.yaml --parameters ParameterKey=CodeCommitUrl,ParameterValue=TBD ParameterKey=CodeCommitBranch,ParameterValue=TBD ParameterKey=CodeCommitBranch,ParameterValue=TBD  --capabilities CAPABILITY_NAMED_IAM CAPABILITY_AUTO_EXPAND --disable-rollback
```
==========

```
git clone https://github.com/PaulDuvall/cfn_nag_examples.git
cd cfn_nag_examples
```

```
aws codecommit create-repository --repository-name cfn_nag_examples --repository-description "CFN Nag Example Templates"
```

```
git init && git remote add AWSCodeCommit https://git-codecommit.us-east-1.amazonaws.com/v1/repos/cfn_nag_examples
```

```
git add *
git commit -am "Initialize the Sample CFN-NAG EXAMPLES repository"
git push AWSCodeCommit master
```
NOTE: `https://git-codecommit.us-east-1.amazonaws.com/v1/repos/cfn_nag_examples`

```
aws s3 mb s3://csoa-lesson3

aws iam create-instance-profile --instance-profile-name cfn-security-scan-profile
aws iam add-role-to-instance-profile --role-name S3Access --instance-profile-name cfn-security-scan-profile

./deploy.sh csoa-lesson3 my-demo-cloud9-instance-profile us-east-1

git clone https://github.com/aws-samples/cfn-security-scan-integration.git
```

# Resources

* [https://github.com/PaulDuvall/cfn_nag_examples](https://github.com/PaulDuvall/cfn_nag_examples)
* [https://github.com/aws-samples/aws-security-hub-workshop/blob/master/templates/sechub-workshop-setup-template.json](https://github.com/aws-samples/aws-security-hub-workshop/blob/master/templates/sechub-workshop-setup-template.json)
* [https://github.com/aws-samples/cfn-security-scan-integration](https://github.com/aws-samples/cfn-security-scan-integration)
* [Automated Response and Remediation with AWS Security Hub](https://aws.amazon.com/blogs/security/automated-response-and-remediation-with-aws-security-hub/)


```
git clone https://github.com/aws-samples/cfn-security-scan-integration.git
```




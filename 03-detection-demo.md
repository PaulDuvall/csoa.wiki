# Security Hub Workshop

* Get the latest code from AWS Samples by running the command below. 

```
mkdir ~/environment/csoa-3
cd ~/environment/csoa-3
git clone https://github.com/aws-samples/aws-security-hub-workshop.git
cd ~/environment/csoa-3/aws-security-hub-workshop/templates
```

* Launch a CloudFormation stack by running the command below. 


```
aws cloudformation create-stack --stack-name csoa-3-securityhub --capabilities CAPABILITY_IAM CAPABILITY_AUTO_EXPAND --disable-rollback --template-body file://sechub-workshop-setup-template.json --parameters ParameterKey=EnableGuardDuty,ParameterValue="No-GuardDuty is already enabled" ParameterKey=EnableSecurityHub,ParameterValue="No-Security Hub is already enabled" ParameterKey=EnableConfig,ParameterValue="Yes-Enable Config"
```

## Access Consoles

After the CloudFormation stacks (main and nested stacks) are complete, go to the web consoles for Securty Hub, Config, GuardDuty, Inspector, and Secrets Manager to see the resources that were created when launching the stack. See the links below. 

* [AWS Security Hub Console](https://console.aws.amazon.com/securityhub/)
* [AWS Config Console](https://console.aws.amazon.com/config/)
* [Amazon GuardDuty Console](https://console.aws.amazon.com/guardduty/)
* [Amazon Inspector Console](https://console.aws.amazon.com/inspector/)
* [AWS Secrets Manager Console](https://console.aws.amazon.com/secretsmanager/)



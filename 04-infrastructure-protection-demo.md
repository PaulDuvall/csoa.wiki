[Amazon VPC Quick Start Reference Deployment](https://github.com/aws-quickstart/quickstart-aws-vpc)

# Amazon VPC QuickStart

```
git clone https://github.com/aws-quickstart/quickstart-aws-vpc.git
cd quickstart-aws-vpc/templates
```

```
aws cloudformation create-stack --stack-name csoa-4-vpc --capabilities CAPABILITY_IAM CAPABILITY_AUTO_EXPAND --disable-rollback --template-url https://s3.amazonaws.com/csoa/aws-vpc.template.yaml --parameters ParameterKey=AvailabilityZones,ParameterValue=us-east-1d\\,us-east-1e
```



## Resources
* [https://aws-quickstart.github.io/quickstart-aws-vpc/templates/aws-vpc.template.yaml](https://aws-quickstart.github.io/quickstart-aws-vpc/templates/aws-vpc.template.yaml)

# AWS Firewall Manager


[Automate AWS Firewall Manager onboarding using AWS Centralized WAF and VPC Security Group Management solution](https://aws.amazon.com/blogs/security/automate-aws-firewall-manager-onboarding-using-aws-centralized-waf-and-vpc-security-group-management-solution/)


[aws-waf-security-automations](https://docs.aws.amazon.com/solutions/latest/aws-waf-security-automations/template.html)

```
touch csoa-4-waf.yml
```

Open the **csoa-4-waf.yml** file and insert the contents from [csoa-4-waf.yml](https://raw.githubusercontent.com/PaulDuvall/csoa/master/lesson4-infra-protection/csoa-4-waf.yml?token=AAMLKO5ONWV7CO6NMK45OV274S63G).

* Launch a CloudFormation stack by running the command below. 


```
aws cloudformation create-stack --stack-name csoa-4-waf \
   --template-body file://csoa-4-waf.yml \
   --capabilities CAPABILITY_IAM
```


[Automate AWS Firewall Manager onboarding using AWS Centralized WAF and VPC Security Group Management solution](https://aws.amazon.com/blogs/security/automate-aws-firewall-manager-onboarding-using-aws-centralized-waf-and-vpc-security-group-management-solution/)


[aws-waf-security-automations](https://docs.aws.amazon.com/solutions/latest/aws-waf-security-automations/template.html)

```
touch csoa-4-waf.yml
```

Open the **csoa-4-waf.yml** file and insert the contents from [csoa-4-waf.yml](https://raw.githubusercontent.com/PaulDuvall/csoa/master/lesson5-data-protection/csoa-5-cloudfront.yml?token=AAMLKOYTML25F6FD2KT3G6272POQO).

* Launch a CloudFormation stack by running the command below. 


```
aws cloudformation create-stack --stack-name csoa-4-waf \
   --template-body file://csoa-4-waf.yml \
   --capabilities CAPABILITY_IAM
```


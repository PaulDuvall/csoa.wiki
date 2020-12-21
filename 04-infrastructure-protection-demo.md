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


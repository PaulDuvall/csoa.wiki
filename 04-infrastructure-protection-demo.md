# Amazon VPC QuickStart

The code in this demo is from the [Amazon VPC Quick Start Reference Deployment](https://github.com/aws-quickstart/quickstart-aws-vpc) authored by AWS.

* Run the following commands to get the latest code from the Amazon VPC QuickStart.

```
mkdir ~/environment/csoa-4
cd ~/environment/csoa-4
git clone https://github.com/aws-quickstart/quickstart-aws-vpc.git
cd quickstart-aws-vpc/templates
```
* Launch the CloudFormation stack by running the command below.

```
aws cloudformation create-stack --stack-name csoa-4-vpc --capabilities CAPABILITY_IAM CAPABILITY_AUTO_EXPAND --disable-rollback --template-url https://s3.amazonaws.com/csoa/aws-vpc.template.yaml --parameters ParameterKey=AvailabilityZones,ParameterValue=us-east-1d\\,us-east-1e
```

## Resources
* [https://aws-quickstart.github.io/quickstart-aws-vpc/templates/aws-vpc.template.yaml](https://aws-quickstart.github.io/quickstart-aws-vpc/templates/aws-vpc.template.yaml)


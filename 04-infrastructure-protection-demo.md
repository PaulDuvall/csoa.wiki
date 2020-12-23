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
It takes about 4 minutes to launch the VPC resources in your AWS account. 

* Ensure the CloudFormation stack is complete by going to the [AWS CloudFormation Console](https://console.aws.amazon.com/cloudformation/).
* Go to the [Amazon VPC Console](https://console.aws.amazon.com/vpc/) to see the resources that were provisioned including **Subnets**, **Route Tables**, **Internet Gateways**, **Endpoints**, **Network ACLs**, and **Security Groups**.
* Once your review is complete, delete the CloudFormation stack with the command below. 

```
aws cloudformation delete-stack --stack-name csoa-4-vpc
```

## Resources
* [https://aws-quickstart.github.io/quickstart-aws-vpc/templates/aws-vpc.template.yaml](https://aws-quickstart.github.io/quickstart-aws-vpc/templates/aws-vpc.template.yaml)


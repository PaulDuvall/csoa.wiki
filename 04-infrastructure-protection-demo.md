# Amazon VPC QuickStart

The code in this demo is from the [Amazon VPC Quick Start Reference Deployment](https://github.com/aws-quickstart/quickstart-aws-vpc) authored by AWS.

* From your [Cloud9](https://console.aws.amazon.com/cloud9/) terminal, launch the CloudFormation stack by running the command below.

```
aws cloudformation create-stack --stack-name csoa-4-vpc --capabilities CAPABILITY_IAM CAPABILITY_AUTO_EXPAND --disable-rollback --template-url https://public-pmd.s3.amazonaws.com/aws-vpc.template.yaml --parameters ParameterKey=AvailabilityZones,ParameterValue=us-east-1d\\,us-east-1e
```
It takes about 4 minutes to launch the VPC resources in your AWS account. 

* Ensure the CloudFormation stack is complete by going to the [AWS CloudFormation Console](https://console.aws.amazon.com/cloudformation/).
* Go to the [Amazon VPC Console](https://console.aws.amazon.com/vpc/) to see the resources that were provisioned including **Subnets**, **Route Tables**, **Internet Gateways**, **Endpoints**, **Network ACLs**, and **Security Groups**.

# View the Source Files
* In your [Cloud9](https://console.aws.amazon.com/cloud9/) terminal, run the following command to get the **aws-vpc.template.yaml** downloaded to your environment.

```
mkdir ~/environment/csoa-4
cd ~/environment/csoa-4
aws s3 cp s3://public-pmd.s3.amazonaws.com/aws-vpc.template.yaml aws-vpc.template.yaml
```

* Go to the **csoa-4** directory and open the **aws-vpc.template.yaml** file and review its contents. 

# Delete CloudFormation Stack
* Once your review is complete, delete the CloudFormation stack with the command below. 

```
aws cloudformation delete-stack --stack-name csoa-4-vpc
```

## Resources
* [https://aws-quickstart.github.io/quickstart-aws-vpc/templates/aws-vpc.template.yaml](https://aws-quickstart.github.io/quickstart-aws-vpc/templates/aws-vpc.template.yaml)
* [Use AWS Firewall Manager to deploy protection at scale in AWS Organizations](https://aws.amazon.com/blogs/security/use-aws-firewall-manager-to-deploy-protection-at-scale-in-aws-organizations/)
* [Set up centralized monitoring for DDoS events and auto-remediate noncompliant resources](https://aws.amazon.com/blogs/security/set-up-centralized-monitoring-for-ddos-events-and-auto-remediate-noncompliant-resources/)


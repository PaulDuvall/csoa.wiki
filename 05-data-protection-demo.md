# Amazon Macie

The code in this demo is from the [Amazon Macie Demo](https://github.com/aws-samples/amazon-macie-demo-with-sample-data) authored by AWS. It demonstrates using AWS CloudFormation to launch Amazon Macie with sample data that gets analyzed by Macie to classify its sensitivity.

* From your [Cloud9](https://console.aws.amazon.com/cloud9/) terminal, get the latest code from AWS Samples by running the command below. 

```
mkdir ~/environment/csoa-5
cd ~/environment/csoa-5
git clone https://github.com/aws-samples/amazon-macie-demo-with-sample-data.git
cd amazon-macie-demo-with-sample-data
```

* Launch a CloudFormation stack by running the command below. 

```
aws cloudformation create-stack --stack-name csoa-5-macie \
   --template-body file://macie.yaml \
   --capabilities CAPABILITY_IAM
```

It takes about 2 minutes to launch the Macie resources in your AWS account. 

* Ensure the CloudFormation stack is complete by going to the [AWS CloudFormation Console](https://console.aws.amazon.com/cloudformation/).
* Then, go to the [Amazon Macie Console](https://console.aws.amazon.com/macie/) and click on **Findings** to see the sensitive data found by Macie. 
* Once you've completed the demo, delete the CloudFormation stack with the command below.

# View the Source Files
* In your [Cloud9](https://console.aws.amazon.com/cloud9/) environment, go to the **csoa-5** directory and open the **macie.yaml** file and review its contents. 

# Delete CloudFormation Stack
* Once your review is complete, delete the CloudFormation stack with the command below.

```
aws cloudformation delete-stack --stack-name csoa-5-macie
```

# Resources
* [Use Macie to discover sensitive data as part of automated data pipelines](https://aws.amazon.com/blogs/security/use-macie-to-discover-sensitive-data-as-part-of-automated-data-pipelines/)
* [Amazon Macie Demo with Sample Data](https://github.com/aws-samples/amazon-macie-demo-with-sample-data)
* [How to use AWS Certificate Manager with AWS CloudFormation](https://aws.amazon.com/blogs/security/how-to-use-aws-certificate-manager-with-aws-cloudformation/)
[Amazon Macie Demo](https://github.com/aws-samples/amazon-macie-demo-with-sample-data)


* Get the latest code from AWS Samples by running the command below. 

```
git clone https://github.com/aws-samples/amazon-macie-demo-with-sample-data.git
cd amazon-macie-demo-with-sample-data
```

* Launch a CloudFormation stack by running the command below. 


```
aws cloudformation create-stack --stack-name csoa-5-macie-demo \
   --template-body file://macie.yaml \
   --capabilities CAPABILITY_IAM
```

* Ensure the CloudFormation stack is complete by going to the [AWS CloudFormation Console](https://console.aws.amazon.com/cloudformation/)
* Then, go to the [Amazon Macie Console](https://console.aws.amazon.com/macie/) and click on **Findings** to see the sensitive data found by Macie. 

```
aws cloudformation delete-stack --stack-name csoa-5-macie-demo
```


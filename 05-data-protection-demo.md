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

# Deploy a CloudFront distribution pointing to an S3 bucket with SSE-KMS enabled

[Serving SSE-KMS encrypted content from S3 using CloudFront](https://aws.amazon.com/blogs/networking-and-content-delivery/serving-sse-kms-encrypted-content-from-s3-using-cloudfront/)


```
touch csoa-5-cloudfront.yml
```

Open the **csoa-5-cloudfront.yml** file and insert the contents from [csoa-5-cloudfront.yml](https://raw.githubusercontent.com/PaulDuvall/csoa/master/lesson5-data-protection/csoa-5-cloudfront.yml?token=AAMLKOYTML25F6FD2KT3G6272POQO).

```
aws cloudformation create-stack --stack-name csoa-5-data-protection --capabilities CAPABILITY_NAMED_IAM --disable-rollback --template-body file://csoa-5-cloudfront.yml
```

# Add an object to the S3 bucket

```
touch index.html
```

Open the **index.html** file and insert the contents from [index.html](https://raw.githubusercontent.com/PaulDuvall/csoa/master/lesson5-data-protection/index.html?token=AAMLKOYBQAL6KSSSHXYOJOS72POYU
).

# Create the Lambda@Edge function

1. Go to the [AWS Lambda console](https://console.aws.amazon.com/lambda/) in the **us-east-1** region and create a new function with the *Node.js 12 runtime*.
2. Choose **create a new execution role**, and select the **Basic Lambda@Edge permissions policy** template, then create the function.
3. Copy the following [code](https://raw.githubusercontent.com/PaulDuvall/csoa/master/lesson5-data-protection/s3.js?token=AAMLKO2RXCZJI3YGP5YP4QC72POZ2) and paste it in the function using the embedded IDE in the Lambda console UI.
4. Finally, deploy this function to the CloudFront distribution for origin request events by clicking on the **Actions** menu, then the **Deploy to Lambda@Edge** option. Make sure that you use the distribution created by the CloudFormation stack. The origin request event is triggered every time CloudFront makes a request upstream to the origin, in this case S3.

# Test the solution

Wait for a couple of minutes until the distribution is deployed, and then test the object URL again. It should work now!
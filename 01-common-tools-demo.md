# AWS Cloud9

## Launch a Cloud9 Environment
1. Go to the [AWS Cloud9 console](https://console.aws.amazon.com/cloud9/) and select **Create environment**.
1. Enter a **Name** and **Description** (such as `#csoa-` and your intitials).
1. Select **Next step**.
1. Select **Create a new instance for environment (EC2)**.
1. Select **t2.micro**.
1. Leave the Cost-saving setting at the *After 30-minute (default)*.
1. Select **Next step**.
1. Review best practices and select **Create environment**.
1. Once your Cloud environment has been launched, open a new terminal in Cloud9.

## Configure Cloud9 to Disable Temporary managed credentials
1. From your [Cloud9](https://console.aws.amazon.com/cloud9/) environment, go to Preferences (the gear icon).
1. Scroll and choose **AWS Settings**.
1. Deselect the toggle for **AWS Managed temporary credentials**.
1. Sign in to the [IAM console](https://console.aws.amazon.com/iam).
1. In the navigation bar, choose **Roles**.
1. Choose **Create role**.
1. On the *Select type of trusted entity* page, with AWS service already chosen, for Choose the service that will use this role, choose **EC2**.
1. For Select your use case, choose **EC2**.
1. Choose **Next: Permissions**.
1. On the *Attach permissions policies* page, in the list of policies, select the box next to **AdministratorAccess**, and then choose **Next: Review**.
1. On the *Review* page, for Role Name, *type a name for the role* (for example `csoa-cloud9-instance-role`).
1. Choose **Create Role**.
1. Sign in to the [Amazon EC2 console](https://console.aws.amazon.com/ec2).
1. In the navigation bar, be sure the region selector displays the AWS Region that matches the one for your environment.
1. Choose the **Running Instances** link or, in the navigation pane, expand **Instances**, and then choose **Instances**.
1. In the list of instances, choose the instance with the Name that includes your environment name.
1. Choose **Actions**, **Security**, **Modify IAM Role**.
1. On the **Modify IAM Role** page, for IAM role, choose the name of the role you identified or that you created in the previous procedure, and then choose **Save**.

## Update your AWS CLI

### Cloud9
1. Open a new *terminal* tab in your [Cloud9](https://console.aws.amazon.com/cloud9/home?region=us-east-1) environment.
1. Run the following commands: 
```
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
```
Type the following to ensure that **aws-cli/2.1x** is installed. 
```
aws --version
```

For more information, see [Installing, updating, and uninstalling the AWS CLI version 2 on Linux](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2-linux.html#cliv2-linux-install).

# Provision Deployment Pipeline for Preventative Checks

## Sync the files with your S3 bucket
From your AWS Cloud9 terminal, type the following to setup your directory structure:
```
mkdir ~/environment/csoa-1
aws s3 mb s3://csoa-1-$(aws sts get-caller-identity --output text --query 'Account')
cd ~/environment/csoa-1
```
Create empty source files:
```
touch buildspec.yml
touch csoa-1-cfn-nag-pipeline.yml
touch volume-encrypted.yml
touch volume.yml
```
1. Copy the contents from **[buildspec.yml](https://raw.githubusercontent.com/PaulDuvall/aws-compliance-workshop/master/lesson2-preventive/buildspec.yml)** to your local **buildspec.yml** file in Cloud9 and save it. 
1. Copy the contents from **[volume.yml](https://raw.githubusercontent.com/PaulDuvall/aws-compliance-workshop/master/lesson2-preventive/volume.yml)** to your local **volume.yml** file in Cloud9 and save it. 
1. Copy the contents from **[volume-encrypted.yml](https://raw.githubusercontent.com/PaulDuvall/aws-compliance-workshop/master/lesson2-preventive/volume-encrypted.yml)** to your local **volume-encrypted.yml** file in Cloud9 and save it. 
1. Copy the source contents from the **[csoa-1-cfn-nag-pipeline.yml](https://raw.githubusercontent.com/PaulDuvall/aws-compliance-workshop/master/lesson2-preventive/ccoa-2-cfn-nag-pipeline.yml)** file and save it to your local file in your Cloud9 environment called **csoa-1-cfn-nag-pipeline.yml**. This CloudFormation template provisions a deployment pipeline that runs preventive checks via cfn_nag.

## Launch the CloudFormation stack from the CLI
```
cd ~/environment/csoa-1
zip csoa-1-examples.zip *.*
aws s3 sync ~/environment/csoa-1 s3://csoa-1-$(aws sts get-caller-identity --output text --query 'Account')
```
From your Cloud9 terminal, type the following (replacing `you@example.com`):
```
aws cloudformation create-stack --stack-name csoa-1-cfn-nag-pipeline --template-body file:///home/ec2-user/environment/csoa-1/csoa-1-cfn-nag-pipeline.yml --parameters ParameterKey=EmailAddress,ParameterValue=you@example.com ParameterKey=CodeCommitS3Bucket,ParameterValue=csoa-1-$(aws sts get-caller-identity --output text --query 'Account') ParameterKey=CodeCommitS3Key,ParameterValue=csoa-1-examples.zip --capabilities CAPABILITY_NAMED_IAM --disable-rollback
```

It takes about 2 minutes to launch the pipeline and related resources in your AWS account. 

## Check the status

From your Cloud9 terminal, type the following:
```aws cloudformation describe-stacks --stack-name csoa-1-cfn-nag-pipeline```
View the [CodeCommit repo](https://us-east-1.console.aws.amazon.com/codesuite/codecommit/repositories/csoa-1-cfn-nag-pipeline/browse?region=us-east-1)

## Launch Pipeline
1. Go to the [CloudFormation console](https://console.aws.amazon.com/cloudformation/home?region=us-east-1#/stacks) to see the stack being launched.
1. Once the CloudFormation stack is successful, select the checkbox next to the stack and click the **Outputs** tab. 
1. From **Outputs**, click on the **PipelineUrl** output to open the pipeline in AWS CodePipeline
# Fix the build 
1. Go to the [CodeCommit repo](https://us-east-1.console.aws.amazon.com/codesuite/codecommit/repositories/cfn-nag-pipeline/browse?region=us-east-1).
2. Open `buildspec.yml` and change from `volume.yml` to `volume-encrypted.yml` and commit the changes.
3. Go back to the [pipeline](https://console.aws.amazon.com/codesuite/codepipeline/pipelines?region=us-east-1) you created and watch the change.

# View the Source Files
* In your [Cloud9](https://console.aws.amazon.com/cloud9/) environment, go to the **csoa-1** directory and open each of the files to review the contents. 

# Delete CloudFormation Stack
* Once finished reviewing, delete the CloudFormation stack with the command below. 

```
aws cloudformation delete-stack --stack-name csoa-1-cfn-nag-pipeline
```

# Resources
* [Orchestrating a security incident response with AWS Step Functions](https://aws.amazon.com/blogs/compute/orchestrating-a-security-incident-response-with-aws-step-functions/)
* [Integrating AWS CloudFormation Guard into CI/CD pipelines](https://aws.amazon.com/blogs/devops/integrating-aws-cloudformation-guard/)
* [Write preventive compliance rules for AWS CloudFormation templates the cfn-guard way](https://aws.amazon.com/blogs/mt/write-preventive-compliance-rules-for-aws-cloudformation-templates-the-cfn-guard-way/)
* [Discovering sensitive data in AWS CodeCommit with AWS Lambda](https://aws.amazon.com/blogs/compute/discovering-sensitive-data-in-aws-codecommit-with-aws-lambda-2/)
* [AWS CodePipeline supports deployments with CloudFormation StackSets](https://aws.amazon.com/about-aws/whats-new/2020/12/aws-codepipeline-supports-deployments-with-cloudformation-stacksets/)
* [Incorporating security in code-reviews using Amazon CodeGuru Reviewer](https://aws.amazon.com/blogs/devops/incorporating-security-in-code-reviews-using-amazon-codeguru-reviewer/)
# Setup AWS Cloud9

1. Go to the [AWS Cloud9 console](https://us-east-1.console.aws.amazon.com/cloud9/) and select **Create environment**.
1. Enter a **Name** and **Description**.
1. Select **Next step**.
1. Select **Create a new instance for environment (EC2)**.
1. Select **t2.micro**.
1. Leave the Cost-saving setting at the *After 30-minute (default)*.
1. Select **Next step**.
1. Review best practices and select **Create environment**.
1. Once your Cloud environment has been launched, open a new terminal in Cloud9.

## Review Files

* **[buildspec.yml](https://raw.githubusercontent.com/PaulDuvall/aws-compliance-workshop/master/lesson2-preventive/buildspec.yml)** - Build specification that runs from an AWS CodeBuild action in AWS CodePipeline.
* **[csoa-cfn-nag-pipeline.yml](https://raw.githubusercontent.com/PaulDuvall/aws-compliance-workshop/master/lesson2-preventive/ccoa-2-cfn-nag-pipeline.yml)** - CloudFormation template that provisions AWS CodePipeline and associated resources to run the cfn_nag security static analysis tool as part of the deployment pipeline.
* **[volume-encrypted.yml](https://raw.githubusercontent.com/PaulDuvall/aws-compliance-workshop/master/lesson2-preventive/volume-encrypted.yml)** - CloudFormation template that provisions an _encrypted_ EBS Volume.
* **[volume.yml](https://raw.githubusercontent.com/PaulDuvall/aws-compliance-workshop/master/lesson2-preventive/volume.yml)** - CloudFormation template that provisions an _unencrypted_ EBS Volume.

## Sync the files with your S3 bucket


From your AWS Cloud9 terminal, type the following to setup your directory structure:

```
mkdir ~/environment/csoa-lesson1
aws s3 mb s3://csoa-1-$(aws sts get-caller-identity --output text --query 'Account')
cd ~/environment/csoa-lesson1
```

Create empty source files:

```
touch buildspec.yml
touch csoa-cfn-nag-pipeline.yml
touch volume-encrypted.yml
touch volume.yml
```
Save the files.

1. Copy the contents from **[buildspec.yml](https://raw.githubusercontent.com/PaulDuvall/aws-compliance-workshop/master/lesson2-preventive/buildspec.yml)** to your local **buildspec.yml** file in Cloud9 and save it. 
1. Copy the contents from **[volume.yml](https://raw.githubusercontent.com/PaulDuvall/aws-compliance-workshop/master/lesson2-preventive/volume.yml)** to your local **volume.yml** file in Cloud9 and save it. 
1. Copy the contents from **[volume-encrypted.yml](https://raw.githubusercontent.com/PaulDuvall/aws-compliance-workshop/master/lesson2-preventive/volume-encrypted.yml)** to your local **volume-encrypted.yml** file in Cloud9 and save it. 
1. Copy the source contents from the [csoa-cfn-nag-pipeline.yml](https://raw.githubusercontent.com/PaulDuvall/aws-compliance-workshop/master/lesson2-preventive/csoa-cfn-nag-pipeline.yml) file and save it to your local file in your Cloud9 environment called **csoa-cfn-nag-pipeline.yml**. This CloudFormation template provisions a deployment pipeline that runs preventive checks via cfn_nag.

## Launch the CloudFormation stack from the CLI

```
cd ~/environment/csoa-lesson1
zip csoa-lesson1-examples.zip *.*
aws s3 sync ~/environment/csoa-lesson1 s3://csoa-1-$(aws sts get-caller-identity --output text --query 'Account')
```

From your Cloud9 terminal, type the following (replacing `you@example.com`):

```
aws cloudformation create-stack --stack-name csoa-cfn-nag-pipeline --template-body file:///home/ec2-user/environment/csoa-lesson1/csoa-cfn-nag-pipeline.yml --parameters ParameterKey=EmailAddress,ParameterValue=you@example.com ParameterKey=CodeCommitS3Bucket,ParameterValue=csoa-1-$(aws sts get-caller-identity --output text --query 'Account') ParameterKey=CodeCommitS3Key,ParameterValue=csoa-lesson1-examples.zip --capabilities CAPABILITY_NAMED_IAM --disable-rollback
```

## Check the status

From your Cloud9 terminal, type the following:

```aws cloudformation describe-stacks --stack-name csoa-cfn-nag-pipeline```

View the [CodeCommit repo](https://us-east-1.console.aws.amazon.com/codesuite/codecommit/repositories/csoa-cfn-nag-pipeline/browse?region=us-east-1)

## Launch Pipeline

1. Go to the [CloudFormation console](https://console.aws.amazon.com/cloudformation/home?region=us-east-1#/stacks) to see the stack being launched.
1. Once the CloudFormation stack is successful, select the checkbox next to the stack and click the **Outputs** tab. 
1. From **Outputs**, click on the **PipelineUrl** output to open the pipeline in AWS CodePipeline

# Fix the build 

1. Go to the [CodeCommit repo](https://us-east-1.console.aws.amazon.com/codesuite/codecommit/repositories/cfn-nag-pipeline/browse?region=us-east-1).
2. Open `buildspec.yml` and change from `volume.yml` to `volume-encrypted.yml` and commit the changes.
3. Go back to the [pipeline](https://console.aws.amazon.com/codesuite/codepipeline/pipelines?region=us-east-1) you created and watch the change.

## Resources
[Integrating AWS CloudFormation Guard into CI/CD pipelines](https://aws.amazon.com/blogs/devops/integrating-aws-cloudformation-guard/)
[Write preventive compliance rules for AWS CloudFormation templates the cfn-guard way](https://aws.amazon.com/blogs/mt/write-preventive-compliance-rules-for-aws-cloudformation-templates-the-cfn-guard-way/)

# CloudFormation Guard

## Creating your CodeCommit repository

1. Type the following from your AWS Cloud9 terminal:

```
aws codecommit create-repository --repository-name csoa-cfn-guard-demo --repository-description "CloudFormation Guard Demo"
```


```
git clone https://git-codecommit.us-east-1.amazonaws.com/v1/repos/csoa-cfn-guard-demo
cd cfn-guard-demo
```


## Populating the CodeCommit repository


Create `buildpsec.yml` file:

```
touch buildspec.yml
```

Open the **buildspec.yml** file and insert the contents from [buildspec.yml](https://raw.githubusercontent.com/PaulDuvall/csoa/master/lesson1-devtools/buildspec.yml?token=AAMLKOZO26NCARNQQGLNBTC7ZAALS
).

Save the file.

Create `cfn_guard_ruleset_example` file:

```
touch cfn_guard_ruleset_example
```

Open the **cfn_guard_ruleset_example** file and insert the contents from [cfn_guard_ruleset_example](https://raw.githubusercontent.com/PaulDuvall/csoa/master/lesson1-devtools/cfn_guard_ruleset_example?token=AAMLKOZLXW65QDUOULNYKVC7ZAA2O).

Save the file.


Create `cfn_template_file_example.yaml` file:

```
touch cfn_template_file_example.yaml
```

Open the **cfn_template_file_example.yaml** file and insert the contents from [cfn_template_file_example.yaml](https://raw.githubusercontent.com/PaulDuvall/csoa/master/lesson1-devtools/cfn_template_file_example.yaml?token=AAMLKO2GSZFO2G6JJ53NCKS7ZABBK).

Save the file.

## Push files to CodeCommit

Add and commit files to CodeCommit

```
git add .
git commit -am "csoa cfn-guard demo files" && git push
```


# Creating a CodeBuild project

1. On the [CodeBuild Console](https://console.aws.amazon.com/codebuild), choose **Build projects**.
1. Choose **Create build projects**.
1. For **Project name**, enter your project name.
1. For **Description**, enter a description.
1. For **Source provider**, choose **AWS CodeCommit**.
1. For **Repository**, choose the CodeCommit repository you created in the previous step.


To setup CodeBuild environment we will use managed image based on Ubuntu 18.04

1. For **Environment Image**, select **Managed image**.
1. For **Operating system**, choose **Ubuntu**.
1. For **Service role**¸ select **New service role**.
1. For **Role name**, enter your service role name.
1. Leave the default settings for additional configuration, buildspec, batch configuration, artifacts, and logs.

Create `CodePipelineServiceRolePolicy_example.json` file:

```
touch CodePipelineServiceRolePolicy_example.json
```

Save the file.

To create your policy for CodePipeline, run the following CLI command:

```
aws iam create-policy --policy-name csoa-CodePipeline-Cfn-Guard-Demo --policy-document file://CodePipelineServiceRolePolicy_example.json
```

Create `CloudFormationRolePolicy_example.json` file:

```
touch CloudFormationRolePolicy_example.json
```

Save the file.

To create your policy for CloudFormation, run the following CLI command:

```
aws iam create-policy --policy-name csoa-CloudFormation-Cfn-Guard-Demo --policy-document file://CloudFormationRolePolicy_example.json
```

Create `RoleTrustPolicy_CodePipeline.json` file:

```
touch RoleTrustPolicy_CodePipeline.json
```

Save the file.

Create your role for CodePipeline with the following CLI command:

```
aws iam create-role --role-name csoa-CodePipeline-Cfn-Guard-Demo-Role --assume-role-policy-document file://RoleTrustPolicy_CodePipeline.json
```


Create `RoleTrustPolicy_CloudFormation.jsonn` file:

```
touch RoleTrustPolicy_CloudFormation.json
```

Save the file.

Create your role for AWS CloudFormation with the following CLI command:

```
aws iam create-role --role-name csoa-CF-Cfn-Guard-Demo-Role --assume-role-policy-document file://RoleTrustPolicy_CloudFormation.json
```

Finally, attach the permissions policies created in the previous step to the IAM roles you created (replacing `<AWS Account Id >` with your AWS Account Id:

```
aws iam attach-role-policy --role-name CodePipeline-Cfn-Guard-Demo-Role  --policy-arn "arn:aws:iam::<AWS Account Id >:policy/CodePipeline-Cfn-Guard-Demo"
```

```
aws iam attach-role-policy --role-name csoa-CF-Cfn-Guard-Demo-Role  --policy-arn "arn:aws:iam::<AWS Account Id>:policy/CloudFormation-Cfn-Guard-Demo"
```

# Creating a pipeline

1. On the [CodePipeline Console](https://console.aws.amazon.com/codepipeline), choose **Pipelines**.
1. Choose **Create new pipeline**.
1. For **Pipeline name**, enter a name beginning with `csoa-`.
1. For **Service role**, select **Existing service role**.
1. For **Role ARN**, choose the service role you created in the previous step.
1. Choose **Next**.
1. In the **Source** section, for **Source provider**, choose **AWS CodeCommit**.
1. For **Repository name**¸ enter your repository name.
1. For **Branch name**, choose **master**.
1. For **Change detection options**, select **Amazon CloudWatch Events**.
1. Choose **Next**.
1. In the **Build** section, for **Build provider**, choose **AWS CodeBuild**.
1. For **Project name**, choose the CodeBuild project you created.
1. For **Build type**, select **Single build**.
1. Choose **Next**.

Now we will create a deploy stage in our CodePipeline to deploy CloudFormation templates that passed the CloudFormation Guard inspection in the CI stage.

1. In the **Deploy** section, for **Deploy provider**, choose **AWS CloudFormation**.
1. For **Action mode**¸ choose **Create or update stack**.
1. For **Stack name**, choose any stack name.
1. For **Artifact name**, choose **BuildArtifact**.
1. For **File name**, enter the CloudFormation template name in your CodeCommit repository (In case of our demo it is cfn_template_file_example.yaml).
1. For **Role name**, choose the role you created earlier for CloudFormation.
1. In the next step review your selections for the pipeline to be created. The stages and action providers in each stage are shown in the order that they will be created. Click Create pipeline. Our CodePipeline is ready.


[Integrating AWS CloudFormation Guard into CI/CD pipelines](https://aws.amazon.com/blogs/devops/integrating-aws-cloudformation-guard/)


# Creating your CodeCommit repository

1. Type the following from your AWS Cloud9 terminal:
```
aws codecommit create-repository --repository-name cfn-guard-demo --repository-description "CloudFormation Guard Demo"
```

## Populating the CodeCommit repository

Create `buildpsec.yml` file:

```
touch buildspec.yml
```

Save the file.


# Creating a CodeBuild project

1. On the [CodeBuild Console](https://console.aws.amazon.com/codebuild), choose **Build projects**.
1. Choose **Create build projects**.
1. For **Project name**, enter your project name.
1. For **Description**, enter a description.


# Notes
For more information, see 
[Install Python, pip on Cloud9](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/eb-cli3-install-linux.html) and [sample Python install](https://docs.aws.amazon.com/cloud9/latest/user-guide/sample-python.html#sample-python-install)

# Deploying Container Security Checks in a Pipeline

This demo is based on [Container DevSecOps with AWS CodePipeline using Hadolint and Anchore Engine](https://aws.amazon.com/blogs/containers/container-devsecops-with-aws-codepipeline-using-hadolint-and-anchore-engine/) published by AWS. [Hadolint](https://github.com/hadolint/hadolint) is an open source Dockerfile linter that helps you adhere to best practices when writing Docker files. [Anchore Engine](https://github.com/anchore/anchore-engine) is an open source tool that performs automated container image validation and certification.

* Go to the [AWS Console](https://console.aws.amazon.com/console/home) and choose `us-east-2` in the Region selector. The demo only works in **us-east-2**.
* Go to the [AWS CloudShell Console](https://console.aws.amazon.com/cloudshell/home?region=us-east-2#) and enter the following commands:

```
mkdir ~/csoa-7
cd ~/csoa-7
git clone https://github.com/PaulDuvall/aws-container-devsecops-workshop.git
cd aws-container-devsecops-workshop
```

Now, run the commands to launch the CloudFormation stack.

```
aws cloudformation create-stack --stack-name csoa-7-docker --capabilities CAPABILITY_IAM CAPABILITY_AUTO_EXPAND CAPABILITY_NAMED_IAM --disable-rollback --template-body file://container-devsecops-workshop.yml --region us-east-1
```

It takes about 15 minutes to launch the container security pipeline and related resources in your AWS account. 


* Go to the [AWS CloudFormation console](https://us-east-2.console.aws.amazon.com/cloudformation/home) in the **us-east-2** region. The main stack (`csoa-7-docker` creates several nested stacks (`csoa-7-docker-AnchoreVpcStack-GENERATEDID`, `csoa-7-docker-AnchoreStack-GENERATEDID`, `aws-cloud9-container-devsecops-wksp-ide-GENERATEDID`, and `csoa-7-docker-InitialPipeline-GENERATEDID`). It takes about 10 minutes to launch all of the stacks. 
* Once the CloudFormation stacks are complete, go to [AWS CodePipeline](https://us-east-2.console.aws.amazon.com/codesuite/codepipeline/pipelines?region=us-east-2) and choose the `container-devsecops-wksp-pipeline` pipeline. Note that the `Validation` CodeBuild action in the `StaticAnalysis-DockerfileConfiguration` stage has failed. This is because there's no populated buildspec file.  
* Next, go to [AWS CodeCommit](https://us-east-2.console.aws.amazon.com/codesuite/codecommit/repositories?region=us-east-2) and choose the `container-devsecops-wksp-config` repository.
* Double click on the `buildspec_dockerfile.yml` file and add the following code and commit the changes:
```
version: 0.2

phases:
    pre_build:
        commands:
        - echo "Copying hadolint.yml to the application directory"
        - cp hadolint.yml $CODEBUILD_SRC_DIR_AppSource/hadolint.yml
        - echo "Switching to the application directory"
        - cd $CODEBUILD_SRC_DIR_AppSource
        - echo "Pulling the hadolint docker image"
        - docker pull hadolint/hadolint:v1.16.2
    build:
        commands:
        - echo "Build started on $(date)"
        - echo "Scanning with Hadolint..."        
        - result=`docker run --rm -i -v ${PWD}/hadolint.yml:/.hadolint.yaml hadolint/hadolint:v1.16.2 hadolint -f json - < Dockerfile`
    post_build:
        commands:
        - echo "Lint Results:"
        - echo $result | jq . 
        - aws ssm put-parameter --name "codebuild-dockerfile-results" --type "String" --value "$result" --overwrite
        - echo Build completed on `date`
```

* Go back to [AWS CodePipeline](https://us-east-2.console.aws.amazon.com/codesuite/codepipeline/pipelines?region=us-east-2) and choose the `container-devsecops-wksp-pipeline` pipeline and click the **Release Change** button.
* You should receive an error in CodeBuild that looks something like this: 
```
It should contain one of the keys 'ignored' or 'trustedRegistries'. For example:

ignored:
    - DL3000
    - SC1099


The key 'trustedRegistries' should contain the names of the allowed docker registries:

allowedRegistries:
    - docker.io
    - my-company.com

Error in $: expected record (:*:), encountered Null
```

* Go back to [AWS CodeCommit](https://us-east-2.console.aws.amazon.com/codesuite/codecommit/repositories?region=us-east-2) and choose the `container-devsecops-wksp-config` repository again.
* Open `hadolint.yml` and replace it with the following code snippet and commit the changes.
```
ignored: 
  - DL3000 
  - DL3025 
  - DL3002
  - DL3007
```


While you're doing this, modify the `buildspec_secrets.yml` file with the code snippet below and commit your changes to CodeCommit.

```
version: 0.2

phases:
  pre_build:
    commands:
    - echo "Setting CodeCommit Credentials"
    - git config --global credential.helper '!aws codecommit credential-helper $@'
    - git config --global credential.UseHttpPath true
    - echo "Copying secrets_config.json to the application directory"
    - cp secrets_config.json $CODEBUILD_SRC_DIR_AppSource/secrets_config.json
    - echo "Switching to the application directory"
    - echo "Installing truffleHog"
    - which pip3 && pip3 --version
    - which python3 && python3 --version
    - pip3 install 'truffleHog>=2.1.0,<3.0'
  build:
    commands:
    - echo "Build started on $(date)"
    - echo "Scanning with truffleHog..."
    - trufflehog --regex --rules secrets_config.json --entropy=False "$APP_REPO_URL"
  post_build:
    commands:
    - echo "Build completed on $(date)"
```


Add the code snippet below to the `secrets_config.json` file and commit the file. 

```
{
    "Slack Token": "(xox[p|b|o|a]-[0-9]{12}-[0-9]{12}-[0-9]{12}-[a-z0-9]{32})",
    "RSA private key": "-----BEGIN RSA PRIVATE KEY-----",
    "SSH (OPENSSH) private key": "-----BEGIN OPENSSH PRIVATE KEY-----",
    "SSH (DSA) private key": "-----BEGIN DSA PRIVATE KEY-----",
    "SSH (EC) private key": "-----BEGIN EC PRIVATE KEY-----",
    "PGP private key block": "-----BEGIN PGP PRIVATE KEY BLOCK-----",
    "Facebook Oauth": "[f|F][a|A][c|C][e|E][b|B][o|O][o|O][k|K].*['|\"][0-9a-f]{32}['|\"]",
    "Twitter Oauth": "[t|T][w|W][i|I][t|T][t|T][e|E][r|R].*['|\"][0-9a-zA-Z]{35,44}['|\"]",
    "GitHub": "[g|G][i|I][t|T][h|H][u|U][b|B].*['|\"][0-9a-zA-Z]{35,40}['|\"]",
    "Google Oauth": "(\"client_secret\":\"[a-zA-Z0-9-_]{24}\")",
    "AWS API Key": "AKIA[0-9A-Z]{16}",
    "Heroku API Key": "[h|H][e|E][r|R][o|O][k|K][u|U].*[0-9A-F]{8}-[0-9A-F]{4}-[0-9A-F]{4}-[0-9A-F]{4}-[0-9A-F]{12}",
    "Generic Secret": "[s|S][e|E][c|C][r|R][e|E][t|T].*['|\"][0-9a-zA-Z]{32,45}['|\"]",
    "Generic API Key": "[a|A][p|P][i|I][_]?[k|K][e|E][y|Y].*['|\"][0-9a-zA-Z]{32,45}['|\"]",
    "Slack Webhook": "https://hooks.slack.com/services/T[a-zA-Z0-9_]{8}/B[a-zA-Z0-9_]{8}/[a-zA-Z0-9_]{24}",
    "Google (GCP) Service-account": "\"type\": \"service_account\"",
    "Twilio API Key": "SK[a-z0-9]{32}",
    "Password in URL": "[a-zA-Z]{3,10}://[^/\\s:@]{3,20}:[^/\\s:@]{3,20}@.{1,100}[\"'\\s]"
}
```
* Go back to [AWS CodePipeline](https://us-east-2.console.aws.amazon.com/codesuite/codepipeline/pipelines?region=us-east-2) and choose the `container-devsecops-wksp-pipeline` pipeline and click the **Release Change** button. It will fail the `StaticAnalysis-Secrets` stage.
* Go back to [AWS CodeCommit](https://us-east-2.console.aws.amazon.com/codesuite/codecommit/repositories?region=us-east-2) but choose the `container-devsecops-wksp-app` repository. Edit the `index.py` and remove the `access key` line and commit the changes. 
* Go back to [AWS CodePipeline](https://us-east-2.console.aws.amazon.com/codesuite/codepipeline/pipelines?region=us-east-2) and choose the `container-devsecops-wksp-pipeline` pipeline and click the **Release Change** button.

As it goes through the actions in the pipeline, it will perform static analysis via Hadolint, check for any secrets that have been commited to the source code repository using trufflehog, look for any vulnerabilities via Anchore Engine, and publish the container image to ECR.

# View the Source Files
* Go to [AWS CodeCommit](https://us-east-2.console.aws.amazon.com/codesuite/codecommit/repositories?region=us-east-2) and review all of the source files in each of the repositories.

# Delete all Resources

* Go back to [AWS CloudShell](https://us-east-2.console.aws.amazon.com/cloudshell/home?region=us-east-2#) in the **us-east-2** region and run the command below to delete the resources provisioned in this demo. It takes over 10 minutes for all resources to be deleted from your account.

```
aws s3api list-buckets --query 'Buckets[?starts_with(Name, `csoa-`) == `true`].[Name]' --output text | xargs -I {} aws s3 rb s3://{} --force
aws s3api list-buckets --query 'Buckets[?starts_with(Name, `container-devsecops-wksp`) == `true`].[Name]' --output text | xargs -I {} aws s3 rb s3://{} --force

# Wait until the S3 buckets have been terminated

aws ecr delete-repository --repository-name container-devsecops-wksp-anchore --force --region us-east-1

aws cloudformation delete-stack --stack-name csoa-7-docker --region us-east-1
```

You can verify the stacks have been terminated by going to the [CloudFormation Console](https://us-east-2.console.aws.amazon.com/cloudformation/home?region=us-east-2#/stacks) in the **us-east-2** region.  

# Resources

* [aws-container-devsecops-workshop](https://container-devsecops.awssecworkshops.com/)
* [aws-container-devsecops-workshop on GitHub](https://github.com/aws-samples/aws-container-devsecops-workshop)
* [integrating-security-testing-into-your-container-build-pipeline-sdd308-aws-reinforce-2019](https://www.slideshare.net/AmazonWebServices/integrating-security-testing-into-your-container-build-pipeline-sdd308-aws-reinforce-2019)
* [https://container-devsecops.awssecworkshops.com/01-linting/](https://container-devsecops.awssecworkshops.com/01-linting/)
* [OWASP Serverless Top 10](https://owasp.org/www-project-serverless-top-10/)
* [Zero Trust architectures: An AWS perspective](https://aws.amazon.com/blogs/security/zero-trust-architectures-an-aws-perspective/)
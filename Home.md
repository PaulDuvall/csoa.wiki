Welcome to the Continuous Security on AWS Workshop. 
# Demos

A list of the demos for the Continuous Security on AWS LiveLessons course.

Category | Services | Example | Status
---------- | ------------ | ------------ | ------------
**Lesson 1: Common Tools** | Amazon CloudWatch, AWS CodePipeline, AWS Cloud9, AWS CloudFormation, Amazon EventBridge, AWS Step Functions, AWS Systems Manager, AWS Lambda | [Integrating AWS CloudFormation Guard into CI/CD pipelines](./01-common-tools-demo)| Documented. Execution Failed.
**Lesson 2: Identity and Access Management** | AWS IAM, AWS SSO, Amazon Cognito, AWS Directory Service, AWS Resource Access Manager, AWS Organizations | [Unit testing IAM policies across multiple accounts](./02-iam-demo)| Testing org-formation tool
**Lesson 3: Detection & Incident Response** | AWS Security Hub, Amazon GuardDuty, Amazon Inspector, AWS Config, Amazon Detective, CloudEndure Disaster Recovery, AWS IoT Device Defender, AWS CloudTrail| [Integrating AWS CloudFormation security tests with AWS Security Hub and AWS CodeBuild reports](./03-detection-demo)| SUCCESS. Tested and Documented.
**Lesson 4: Infrastructure Protection** | AWS Shield, AWS WAF, AWS Firewall Manager, Amazon VPC | [AWS WAF Security Automations](./04-infrastructure-protection-demo)| Attempted. Failed. Too Complex.
**Lesson 5: Data Protection** | Amazon Macie, AWS KMS, AWS CloudHSM, AWS Certificate Manager, AWS Secrets Manager | [Amazon Macie Demo](./05-data-protection-demo)| SUCCESS. Tested and Documented.
**Lesson 6: Compliance** | AWS Artifact, AWS Audit Manager | [Standardized Architecture for PCI DSS Compliance on AWS](./06-compliance-demo)| SUCCESS. Run AWS Audit Manager from Console
**Lesson 7: Container Security** | Hadolint, Anchore Engine | [Container DevSecOps with AWS CodePipeline using Hadolint and Anchore Engine](./07-container-demo)| SUCCESS. Tested and Documented.

# Additional Resources

A list of the demos for the Continuous Security on AWS LiveLessons course.

## AWS Documentation

### Introduction 

Document | Description
---------- | ------------
[AWS Solutions](https://aws.amazon.com/solutions/) | AWS-vetted solutions launched via CloudFormation
[AWS Labs](https://github.com/awslabs) | AWS Labs solutions on GitHub
[AWS Samples](https://github.com/aws-samples) | Sample code often associated with AWS blog posts
[AWS Quick Start](https://aws.amazon.com/quickstart/) | Quick Start Solutions on AWS launched via CloudFormation
[AWS Security Documentation](https://docs.aws.amazon.com/security/) | Security Documentation for each AWS Service
[AWS Serverless Application Repository](https://serverlessrepo.aws.amazon.com/applications) | Access Serverless Applications published by AWS and Community
[AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/) | AWS Well-Architected Framework Documentation
[Security Pillar](https://wa.aws.amazon.com/wat.pillar.security.en.html) | The Security Pillar of the AWS Well-Architected Framework

## Tools

Tool | Description
---------- | ------------
[git-secrets](http://github.com/awslabs/git-secrets) | Prevents you from committing secrets and credentials into git repositories
[ecs-secrets](https://github.com/awslabs/ecs-secrets) | Runtime secrets management solution for ECS using Task IAM Roles

## Videos

* [Amazon Detective Overview and Demonstration](https://www.youtube.com/watch?v=fmm4PXhg8BY)
* [The New Amazon Macie - Demonstration](https://www.youtube.com/watch?v=8piwEQJJXdo)
* [Introduction to Amazon GuardDuty](https://www.youtube.com/watch?v=ocZjGirQT9A)
* [Introducing Amazon Inspector](https://www.youtube.com/watch?v=xxvrmBPbNPs)
* [The AWS Web Application Firewall (WAF)](https://www.youtube.com/watch?v=SmF_wQuZ7z4)
* [Introduction to AWS Step Functions](https://www.youtube.com/watch?v=Dh7h3lkpeP4)
* [Intro to Amazon EventBridge](https://www.youtube.com/watch?v=TXh5oU_yo9M)
* [Deploy CloudFormation using AWS CodePipeline](https://www.youtube.com/watch?v=LHz04uN-wI0)
* [Streamline Your Software Release Process Using AWS CodePipeline](https://www.youtube.com/watch?v=zMa5gTLrzmQ)




## Blog Posts and Articles

### Common Tools

* [Continuous Compliance on AWS Workflow](https://stelligent.com/2019/08/29/continuous-compliance-on-aws-workflow/)

### Identity and Access Management

* [Unit testing IAM policies across multiple accounts](https://aws.amazon.com/blogs/devops/unit-testing-iam-policies-across-multiple-accounts/)
* [Automate account creation, and resource provisioning using AWS Service Catalog, AWS Organizations, and AWS Lambda](https://aws.amazon.com/blogs/mt/automate-account-creation-and-resource-provisioning-using-aws-service-catalog-aws-organizations-and-aws-lambda/)
* [Managing AWS Organizations using the open source org-formation tool — Part 3](https://aws.amazon.com/blogs/opensource/managing-aws-organizations-using-the-open-source-org-formation-tool-part-3/)

### Detection & Incident Response

* [Automated Response and Remediation with AWS Security Hub](https://aws.amazon.com/blogs/security/automated-response-and-remediation-with-aws-security-hub/)
* [How to deploy the AWS Solution for Security Hub Automated Response and Remediation](https://aws.amazon.com/blogs/security/how-to-deploy-the-aws-solution-for-security-hub-automated-response-and-remediation/)
* [Enabling AWS Security Hub integration with AWS Chatbot](https://aws.amazon.com/blogs/security/enabling-aws-security-hub-integration-with-aws-chatbot/)
* [Orchestrating a security incident response with AWS Step Functions](https://aws.amazon.com/blogs/compute/orchestrating-a-security-incident-response-with-aws-step-functions/)

### Infrastructure Protection

* [Automate AWS Firewall Manager onboarding using AWS Centralized WAF and VPC Security Group Management solution](https://aws.amazon.com/blogs/security/automate-aws-firewall-manager-onboarding-using-aws-centralized-waf-and-vpc-security-group-management-solution/)
* [Defense in depth using AWS Managed Rules for AWS WAF (part 1)](https://aws.amazon.com/blogs/security/defense-in-depth-using-aws-managed-rules-for-aws-waf-part-1/), [Defense in depth using AWS Managed Rules for AWS WAF (part 2)](https://aws.amazon.com/blogs/security/deploying-defense-in-depth-using-aws-managed-rules-for-aws-waf-part-2/)
* [How to use AWS Certificate Manager with AWS CloudFormation](https://aws.amazon.com/blogs/security/how-to-use-aws-certificate-manager-with-aws-cloudformation/)
* [Solution: AWS WAF Security Automations](https://aws.amazon.com/solutions/implementations/aws-waf-security-automations/)

### Data Protection

* [Serving SSE-KMS encrypted content from S3 using CloudFront](https://aws.amazon.com/blogs/networking-and-content-delivery/serving-sse-kms-encrypted-content-from-s3-using-cloudfront/)
* [Continuous Encryption on AWS](https://github.com/PaulDuvall/aws-encryption-workshop/wiki)

### Compliance

* [Standardized Architecture for PCI DSS Compliance on AWS](https://aws.amazon.com/quickstart/architecture/compliance-pci/)
* [Reference Architecture for HITRUST on AWS](https://aws.amazon.com/quickstart/architecture/compliance-hitrust/)

### Continuous Security Solutions

* [Automate OS Image Build Pipelines with EC2 Image Builder](https://aws.amazon.com/blogs/aws/automate-os-image-build-pipelines-with-ec2-image-builder/)
* [Snyk Serverless CI/CD for the Enterprise on AWS](https://aws.amazon.com/quickstart/architecture/snyk-serverless/)
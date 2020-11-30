[Unit testing IAM policies across multiple accounts](https://aws.amazon.com/blogs/devops/unit-testing-iam-policies-across-multiple-accounts/)

```
git clone https://github.com/aws-samples/iam-policy-tester-pipeline

cd iam-policy-tester-pipeline

aws codecommit create-repository --repository-name sample-lambda --repository-description "Sample Lambda Function"

```

```
git init && git remote add AWSCodeCommit https://git-codecommit.us-east-1.amazonaws.com/v1/repos/sample-lambda
```


```
git add *

git commit -am "Initialize the Sample Lambda repository"

git push AWSCodeCommit master
```

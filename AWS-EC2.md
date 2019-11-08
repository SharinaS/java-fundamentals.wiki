Services from AWS:- There are lots of ways to build a web application - EC2 instances + RDS database, Containers + RDS database, Lambda functions + DynamoDB ("serverless")API routes does CRUD (create read update delete) on AWS, which is how we work with AWS.

We can create a "computer on the internet" by creating an EC2 Instance. 
* See [Stephanie Lingwood's Partner PowerHour at Code Fellows on Nov 8](https://frontrowviews.com/Home/Event/Play/5dc5af764a72784c10192f91)

Infrastructure as Code
```
Resources:
  MyEc2Instance:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: ami-2349238729827as3
      etc
```

```
aws cloudformation deploy -- template-file createInstance.yaml -- stack-name etc
```

## How to Govern Who Has Access to AWS
IAM - Identify Access and Management
You have to figure out which API calls mean "delete database" and you won't allow any permissions for this. 

Never ever put AWS keys in code... ever. 

Get certified:
* acloud.guru has certificate prep courses. Start with "Cloud Practitioner"
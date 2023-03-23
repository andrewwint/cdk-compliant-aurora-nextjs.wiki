## Getting Started


1. **AWS Account**: To start this project, you'll need to set up an AWS account. You can create one here if you don't already have an account; you can create one [here](https://aws.amazon.com/free/).

2. **Understand AWS Organization**: Before you begin, it's important to understand the AWS Organizations and Accounts structure. You can read more about this in the [official AWS documentation](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_getting-started_concepts.html).

3. Create a new AWS Account within AWS Organizations: Follow this [official guide](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_accounts_create.html) to create a new AWS account within your AWS Organization.

4. How to Manage Multiple AWS Accounts: Using AWS Organizations with multiple accounts is recommended to create and manage your AWS resources in a structured way. You can read more about this in [this blog post](https://towardsthecloud.com/aws-organizations) by Danny Steenman. 

5. Set up AWS CLI Access: Install the [AWS CLI](https://aws.amazon.com/cli/) and configure it by following the [official AWS guide](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html).

6. **Getting Started with AWS CDK**: Once you have set up your AWS account and are familiar with the AWS Organizations and Accounts structure, you can deploy the infrastructure using AWS CDK. You can read more about AWS CDK in the [official AWS documentation](https://docs.aws.amazon.com/cdk/latest/guide/home.html).

7. **Guide to Setting AWS CDK Environments**: To set up your AWS CDK development environment, follow the steps in this [blog post](https://towardsthecloud.com/install-aws-cdk) by Danny Steenman.

8. Create GitHub CodeStar Connection: Follow the [official AWS guide](https://docs.aws.amazon.com/dtconsole/latest/userguide/connections-create.html) to create a new CodeStar Connection for your GitHub repository.

9. **AWS Resources Used in this Project**: Next, you'll need to set up the necessary AWS resources, such as the RDS Aurora MySQL database and the Next.js app. You can follow the steps in the respective [official AWS documentation](https://aws.amazon.com/documentation/rds/) and [official Next.js documentation](https://nextjs.org/docs/getting-started).

10. **Key Compliance Resouces**: Finally, you can configure the necessary AWS Config and CloudWatch monitoring and alerts for SOC 2, GDPR, and HIPAA compliance. You can read more about this in the respective [official AWS documentation](https://aws.amazon.com/compliance/soc-faqs/), [official AWS documentation](https://aws.amazon.com/compliance/hipaa-compliance/), and [official AWS documentation](https://aws.amazon.com/compliance/gdpr-center/).

11. Here you can find the steps on how to deploy stacks to multiple accounts using CDK pipelines: https://github.com/andrewwint/cdk-compliant-aurora-nextjs/blob/main/src/lib/pipeline/README.md

With these steps, you should now have a compliant infrastructure in place on AWS for your Next.js app.
# Amazon SageMaker: platform and setup

## Which SageMaker component does what?

The next generation of **Amazon SageMaker** brings together data, analytics, and AI. **SageMaker Unified Studio** is an integrated environment for those workflows. **Amazon SageMaker AI** supplies tools to build, train, deploy, and manage ML models; its capabilities are available through SageMaker AI Studio and, in part, Unified Studio.

Unified Studio also exposes Amazon Bedrock capabilities. That does not make a Bedrock model invocation the same operation as deploying a SageMaker AI endpoint. This section focuses on hosting a model for inference. See [What is Amazon SageMaker?](https://docs.aws.amazon.com/pt_br/next-generation-sagemaker/latest/userguide/what-is-sagemaker.html).

## Unified Studio setup

The [setup guide used in the presentation](https://docs.aws.amazon.com/pt_br/next-generation-sagemaker/latest/userguide/setting-up.html) follows this sequence:

1. Select an AWS Region and create a SageMaker unified domain.
2. Review the Quick setup capabilities, VPC, and identity configuration.
3. Configure the IAM Identity Center user who will access Unified Studio.
4. Open Unified Studio and create a project.
5. Choose a project profile, review its resources and parameters, and create the project.

A project groups collaborators, tools, and resources for a use case. The profile determines what is provisioned.

Quick setup can create billable resources, including VPC resources. AWS explicitly states that the supplied VPC template is not intended for production use without adaptation. Review it before treating a classroom environment as a production architecture.

These are **Unified Studio** setup steps. They are not prerequisites for every SageMaker API call. The [supplementary exercise](../practice/01-jumpstart-endpoint.md) uses the separate SageMaker AI Studio experience and assumes access to that environment is already configured.

## Preparation record

Before a deployment exercise, record the account and Region, selected model and license, available instance capacity, execution role, and the resources to remove afterwards. Keep the choices with the exercise so another student can explain why the deployment works in that environment.

**Next:** [Deployment and operations](02-deployment-and-operations.md).

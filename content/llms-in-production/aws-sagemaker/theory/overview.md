# LLMs in production with Amazon SageMaker

**Presenter:** Douglas Chalegre · **Group:** LLMs in Production.

This part covers deploying and operating an LLM on AWS with Amazon SageMaker. It complements [Waldsson's local LLM section](../../local-llms/theory/overview.md): after running a model locally, the next questions are how an application reaches it, who can invoke it, and how the deployment is operated.

## Roadmap

| Page | Question |
|---|---|
| [Platform and setup](01-platform-and-setup.md) | What are SageMaker, Unified Studio, and SageMaker AI, and what must be configured? |
| [Deployment and operations](02-deployment-and-operations.md) | How do custom models and JumpStart models reach an endpoint? |
| [Endpoint walkthrough](../practice/01-jumpstart-endpoint.md) | How can a managed endpoint be deployed, tested, monitored, and removed? |

The theory is a written summary based on the AWS documentation used as references for the presentation. The walkthrough is supplementary study material; it does not report a measured deployment or reproduce presentation slides.

## From local inference to a service

A production deployment needs an explicit request contract, access control, capacity planning, monitoring, and a resource lifecycle. For a first exercise, define a small task, a fixed input, and an expected response shape before provisioning compute.

For example: summarize a fictional meeting in three bullets. Check whether all decisions appear in the answer, then record latency and failures under the intended workload. A successful response is one observation; repeatable evaluation is what makes the result useful.

## Presentation references

1. [What is Amazon SageMaker?](https://docs.aws.amazon.com/pt_br/next-generation-sagemaker/latest/userguide/what-is-sagemaker.html)
2. [Setting up Amazon SageMaker](https://docs.aws.amazon.com/pt_br/next-generation-sagemaker/latest/userguide/setting-up.html)
3. [Deploy a custom model](https://docs.aws.amazon.com/sagemaker/latest/dg/deploy-trained-model.html)
4. [Deploy a JumpStart model](https://docs.aws.amazon.com/sagemaker/latest/dg/deploy-jumpstart-model.html)

The deployment pages above currently describe **SageMaker HyperPod** workflows. The [deployment page](02-deployment-and-operations.md) explains that scope; the supplementary walkthrough instead uses a managed endpoint through SageMaker AI Studio.

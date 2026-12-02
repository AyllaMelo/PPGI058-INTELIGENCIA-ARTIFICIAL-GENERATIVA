# Deployment and operations

## Two model sources

| Source | What you supply | Reference |
|---|---|---|
| Custom model | Your artifacts, inference container, and configuration | [Deploy a custom model](https://docs.aws.amazon.com/sagemaker/latest/dg/deploy-trained-model.html) |
| JumpStart | A catalog model ID and supported deployment settings | [Deploy a JumpStart model](https://docs.aws.amazon.com/sagemaker/latest/dg/deploy-jumpstart-model.html) |

The custom-model reference uses artifacts in Amazon S3, a container image, environment variables, and compute requirements. Its example creates a custom endpoint, invokes it, inspects logs, and deletes it. Training and hosting are separate steps: model artifacts alone do not expose an inference service.

The JumpStart reference starts from a pretrained model ID. It illustrates endpoint configuration, invocation, listing, log inspection, and cleanup. A catalog model reduces preparation work; the deployment still needs an appropriate environment and resources.

## Scope of the presentation's deployment links

Both linked pages currently belong to **SageMaker HyperPod** examples: they use the `hyp` CLI and classes under `sagemaker.hyperpod.inference`. Their commands assume a configured HyperPod environment. They should be followed with the surrounding HyperPod prerequisites, rather than pasted into a fresh Unified Studio project.

A separate option is [JumpStart in SageMaker AI Studio](https://docs.aws.amazon.com/sagemaker/latest/dg/jumpstart-foundation-models-use-studio-updated.html). Studio exposes model cards and model-dependent actions such as deployment, fine-tuning, and evaluation. The [walkthrough](../practice/01-jumpstart-endpoint.md) follows this option.

## The application contract

The managed SageMaker Runtime API uses AWS Signature Version 4 authentication. `InvokeEndpoint` sends a request body to a named endpoint; the model container determines the input and output formats. See the [InvokeEndpoint API reference](https://docs.aws.amazon.com/sagemaker/latest/APIReference/API_runtime_InvokeEndpoint.html).

Consequently, migrating the LM Studio example requires checking authentication and payload format as well as the destination. An OpenAI-compatible local client is not automatically compatible with SageMaker Runtime.

## Operating the deployment

Use [CloudWatch metrics](https://docs.aws.amazon.com/sagemaker/latest/dg/monitoring-cloudwatch.html) to inspect invocation volume, latency, errors, and resource utilization. Select the endpoint and variant dimensions when comparing runs. These measurements describe service behavior; evaluate answer quality separately using representative inputs.

Suggested exercise record:

- Model and deployment configuration.
- Prompt and generation settings.
- Expected response format and quality criteria.
- Observed latency, failures, and workload.
- Cleanup confirmation.

Delete the endpoint when the exercise ends. Endpoint deletion does not also delete the endpoint configuration or model entry; model artifacts and other resources may remain. Follow [Delete endpoints and resources](https://docs.aws.amazon.com/sagemaker/latest/dg/realtime-endpoints-delete-resources.html).

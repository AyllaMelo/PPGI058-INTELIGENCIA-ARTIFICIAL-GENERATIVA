# Walkthrough: a JumpStart managed endpoint

**Goal:** deploy a catalog LLM through SageMaker AI Studio, invoke it, inspect the service, and remove the exercise resources.

This is a study procedure based on AWS documentation, not a report of an executed AWS experiment. It uses **SageMaker AI Studio managed hosting**, rather than the HyperPod commands in the presentation's two deployment references.

## 1 · Prepare

Use an AWS account with SageMaker AI Studio access already configured, permissions to deploy and invoke the model, and sufficient quota for a supported instance in the selected Region. Confirm the model's license and deployment cost before provisioning. Use fictional inputs.

## 2 · Select and deploy

1. Open **JumpStart** from SageMaker AI Studio's Home page or side panel.
2. Search for a text-generation model and open its detail card.
3. Review the model instructions, supported instance types, request example, and license requirements.
4. Choose **Deploy** and review the endpoint settings. Some supported models offer optimizations for cost, throughput, or latency.
5. Deploy, wait until the endpoint is ready, and record its name and Region.

Model availability and settings vary. Follow [Use foundation models in Studio](https://docs.aws.amazon.com/sagemaker/latest/dg/jumpstart-foundation-models-use-studio-updated.html) and [Deploy a model in Studio](https://docs.aws.amazon.com/sagemaker/latest/dg/jumpstart-foundation-models-use-studio-updated-deploy.html) for the selected model.

## 3 · Invoke

First use the request example supplied for that model. The following Python example demonstrates the Runtime call only. It assumes a model whose documented JSON schema accepts `inputs`; adapt the payload and content type to the deployed container.

Install `boto3` in the exercise environment and configure AWS credentials through its normal credential provider chain. Do not put credentials in the script.

```python
import json
import boto3

runtime = boto3.client("sagemaker-runtime", region_name="YOUR_REGION")
payload = {"inputs": "Explain model deployment in two sentences."}

response = runtime.invoke_endpoint(
    EndpointName="YOUR_ENDPOINT_NAME",
    ContentType="application/json",
    Accept="application/json",
    Body=json.dumps(payload).encode("utf-8"),
)
print(response["Body"].read().decode("utf-8"))
```

The SDK signs the request. The response is printed as raw text because its structure depends on the model. See [InvokeEndpoint](https://docs.aws.amazon.com/sagemaker/latest/APIReference/API_runtime_InvokeEndpoint.html).

## 4 · Observe

Repeat a fixed input, then vary prompt length and request concurrency in a controlled exercise. Record the workload with each result. Inspect the endpoint's CloudWatch metrics and logs when troubleshooting; do not interpret one response as a benchmark. See [SageMaker AI metrics in CloudWatch](https://docs.aws.amazon.com/sagemaker/latest/dg/monitoring-cloudwatch.html).

| Symptom | What to check |
|---|---|
| Deployment does not complete | Model prerequisites, instance quota, capacity, and deployment failure details |
| Invocation is denied | Caller permissions, credentials, account, and Region |
| Request is rejected | Model input schema and content type |
| Response is slow or fails | Endpoint metrics, logs, prompt size, and concurrent load |

## 5 · Clean up

In SageMaker AI's **Inference → Endpoints**, select only the endpoint created for this exercise and delete it. Confirm its removal. Review any associated endpoint configuration and model entry, and remove them only if unused. Check separately for remaining artifacts, notebooks, storage, and network resources created for the exercise.

Deleting an endpoint releases its deployed resources but does not remove all associated objects. See [Delete endpoints and resources](https://docs.aws.amazon.com/sagemaker/latest/dg/realtime-endpoints-delete-resources.html).

**Return to:** [Overview](../theory/overview.md).

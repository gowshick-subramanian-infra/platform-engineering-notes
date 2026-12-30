# Computing architectures for AI and GPU deployments

`Infrastructure basics` · `Concept` · `Beginner`

A short overview of x86, Arm, NVIDIA GPUs and other architectures, and how they work together for AI, ML and LLM workloads.

## Key architectures

![Diagram: CPU types x86_64, Arm, IBM POWER and RISC-V with their Kubernetes names, and accelerators from NVIDIA and others with their memory](../images/cpu-and-accelerators.svg)

**x86_64 (Intel, AMD)**

- Most widely used in data centres and cloud
- Broad software, driver and GPU support
- Many server and instance types

**ARM64 (AWS Graviton, Ampere, NVIDIA Grace, Apple Silicon)**

- Energy-efficient, and often cheaper for the same work
- Growing support for containers and AI
- Good for cloud-native apps that scale out

**NVIDIA GPU (Hopper, Blackwell, Rubin)**

- Thousands of cores for parallel computing
- Used for AI training, LLMs, inference and HPC
- Works **together with** a CPU, never alone

**Other**

- **IBM POWER:** enterprise systems that need high reliability
- **RISC-V:** open and customisable, growing in edge and IoT

## Comparison at a glance

| Aspect | x86_64 | ARM64 | NVIDIA GPU |
|---|---|---|---|
| **Primary use** | General purpose | Cloud-native, scale-out | AI training, LLMs, HPC |
| **Compute strength** | High for general work | Efficient per watt | Massively parallel |
| **Cost** | Medium | Often lower | High |
| **Power efficiency** | Moderate | High | High for parallel work |
| **Tools** | Linux, Kubernetes, CUDA | Linux, Kubernetes, CUDA | CUDA, TensorRT, Triton, vLLM |
| **Best for** | Enterprise apps, GPU servers | Microservices, light inference | Training, LLMs, real-time inference |

## NVIDIA in the AI stack

![Diagram: the layers of a GPU Pod. The model, model server and CUDA libraries come with the image. The device plugin, container toolkit and driver are installed by the GPU Operator](../images/gpu-software-stack.svg)

| Part | What it does |
|---|---|
| **GPUs:** H100, H200, L40S, B200, B300 | Run AI training and inference |
| **CUDA and cuDNN** | Libraries for GPU computing and AI models |
| **Triton** (now Dynamo-Triton) | Serves models to apps |
| **GPU Operator** | Installs the driver, container toolkit and device plugin on Kubernetes and OpenShift |

vLLM is also widely used to serve LLMs. It's open source, not an NVIDIA product.

## Typical AI deployment

![Animated: a question goes from the user through the Ingress to an API Pod on a CPU node, then to a model server on a GPU node. The CPU turns text into tokens, the GPU calculates, and the answer goes back](../images/ai-request-path-animated.svg)

```text
User  →  Ingress / load balancer  →  API Pod (CPU node)  →  Model server Pod (GPU node)
```

Kubernetes or OpenShift decides which node each Pod runs on.

## Key takeaways

- **x86:** mature and widely compatible
- **ARM:** cost-efficient and energy-efficient
- **NVIDIA GPU:** the most common choice for large AI models
- **POWER and RISC-V:** special and emerging use cases
- **GPU Operator:** makes GPUs easier to run on Kubernetes and OpenShift
- An image must be built for the node's CPU type: `amd64` for x86, `arm64` for Arm

## The flow in one view

The same steps as plain text, so you can copy them into your own notes.

```text
================================================================================
                    AI DEPLOYMENT ON KUBERNETES OR OPENSHIFT
================================================================================

[ 1. FROM USER TO MODEL ]
=========================
Purpose: See which part does what.

  A USER ASKS A QUESTION
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Ingress or Load Balancer                                                  │
│    - Receives the HTTPS request.                                             │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. API Pod (CPU Node: x86 or Arm)                                            │
│    - Checks the user, and prepares the question.                             │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Model Server Pod (GPU Node)                                               │
│    - CPU: turns the text into tokens, and back.                              │
│    - GPU: calculates the answer.                                             │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 4. Answer                                                                    │
│    - Goes back to the user the same way.                                     │
└──────────────────────────────────────────────────────────────────────────────┘

================================================================================
```

## Example: run a small LLM on a GPU node

You need a cluster with one free NVIDIA GPU and the GPU Operator.

**1. Check the CPU type and the GPUs**

```bash
kubectl get nodes -L kubernetes.io/arch
kubectl describe nodes | grep nvidia.com/gpu
```

**2. Save this as `llm.yaml`**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: llm
spec:
  replicas: 1
  selector:
    matchLabels:
      app: llm
  template:
    metadata:
      labels:
        app: llm
    spec:
      nodeSelector:
        kubernetes.io/arch: amd64     # CPU type of the GPU node
      tolerations:
        - key: nvidia.com/gpu         # needed if the GPU node has a taint
          operator: Exists
      containers:
        - name: vllm
          image: vllm/vllm-openai:v0.36.0
          args: ["--model=Qwen/Qwen3-0.6B"]
          ports:
            - containerPort: 8000
          resources:
            limits:
              nvidia.com/gpu: 1       # one whole GPU
          readinessProbe:
            httpGet:
              path: /health
              port: 8000
          volumeMounts:
            - name: shm
              mountPath: /dev/shm
      volumes:
        - name: shm                   # shared memory for the model server
          emptyDir:
            medium: Memory
```

**3. Deploy it, and check the GPU**

```bash
kubectl apply -f llm.yaml
kubectl rollout status deployment/llm --timeout=15m
kubectl exec deployment/llm -- nvidia-smi
```

**4. Ask it a question**

```bash
kubectl port-forward deployment/llm 8000:8000      # leave it running
```

In a second terminal:

```bash
curl -s http://localhost:8000/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model": "Qwen/Qwen3-0.6B", "messages": [{"role": "user", "content": "What is a GPU?"}]}'
```

**5. Clean up**

```bash
kubectl delete -f llm.yaml
```

`Pending` with `Insufficient nvidia.com/gpu` means that no GPU is free.

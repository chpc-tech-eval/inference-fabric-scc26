# Inference Fabric: CPU-first open LLM inference

**Team G3m1Kn!9ht$** · CHPC Student Cluster Competition 2026 (SCC26)

## Meet the team

We are the **G3m1Kn!9ht$**, four students from UCT competing at the CHPC SCC26 Nationals.

| Name | Nationals role | Project role |
|---|---|---|
| **Roarke Bailey** | Team Captain, WRF, SPECFEM3D | Cloud automation |
| **Valencia Phiri** | MATHWORKS, ExaHyPe 2 | CI/CD & security |
| **Faraaz Parker** | Llama.cpp, ECsim | Frontend & project |
| **Gavin Sumeruk** | System administration, Synthetic Benchmarks + IO500 | Infrastructure & Ansible |


Our mentor is Nyameko Lisa.

## The project

We built a five-VM Kubernetes cluster on CHPC's Sebowa OpenStack cloud, managed through Git, and used it to test how well ordinary CPUs can serve open large language models. We also got an AI agent running on one of those CPU models.

The original plan was to compare CPUs with A100/H200 GPUs. GPU access never came through, so we focused on CPUs. We think this is the more useful question anyway, because many schools, universities and small organisations only have CPUs.

| | |
|---|---|
| Technical paper | [`paper/inference-fabric-paper.pdf`](paper/inference-fabric-paper.pdf) (LaTeX source in [`paper/`](paper/)) |
| Poster | [`poster/Poster_final_v2.png`](poster/Poster_final_v2.png) |
| Video | https://youtu.be/8b2w9SUBBxQ?si=pAr1EhXAz6tJGX4o |
| Example output | [`examples/physics-worksheet.jpeg`](examples/physics-worksheet.jpeg) |
| Raw results | [`evidence/week5/results.md`](evidence/week5/results.md) and [`evidence/week5/runs/`](evidence/week5/runs/) |

## Who did what on the project

| Name | Project role | What they mainly worked on |
|---|---|---|
| Gavin Sumeruk | Infrastructure & Ansible | Terraform, Ansible, the edge node (VPN, DNS, Wazuh, Suricata), Hermes CPU fix, the paper |
| Faraaz Parker | Frontend & project | Student Platform, benchmark runs and results, the paper |
| Roarke Bailey | Cloud automation | Argo CD apps, the benchmark Job and storage, the poster |
| Valencia Phiri | CI/CD & security | Image build workflows, network policies, sealed secrets, security checklist, failure test, the poster |

## Results

We ran 34 benchmark runs (604 requests, all successful). Each inference server got 6 of the 8 virtual CPU cores on a worker (Intel Xeon Cascade Lake, no GPU) and served 4-bit Qwen2.5 models.

![Throughput against the number of simultaneous users](docs/images/concurrency.png)

What we found:

- llama.cpp and Ollama were equally fast. Ollama uses llama.cpp underneath, so the real differences are practical ones: llama.cpp supports an API key and loads the model at start-up, while Ollama is easier for switching models.
- More users mostly split the same CPU between them. Going from one to four users only raised total throughput by about 1.65×, and each user's speed dropped from about 26 to 10–11 tokens/s.
- The wait for the first word depended on prompt length (about 0.2 s, 1.8 s and 3.2 s for short, medium and long prompts), not on which runtime we used.
- The smaller 0.5B model was about twice as fast as the 1.5B model and used under 1 GiB of memory. With four users at once it still produced text faster than people read.
- The AI agent didn't work at first, and the CPU wasn't the problem. It tried to install a Python package from the internet, which our network rules block, and it refused any model with less than a 64,000-token context. After we patched both in our own image, a diagnostic that used to time out at 300 s finished in 14 s.

| Model | Users | Time to first token | Tokens/s per user | Total tokens/s | Memory |
|---|---:|---:|---:|---:|---:|
| Qwen2.5-1.5B | 1 | 1.76 s | 25.3 | 18.8 | 2.6 GiB |
| Qwen2.5-1.5B | 4 | 1.97 s | 10.7 | 31.2 | 4.2 GiB |
| Qwen2.5-0.5B | 1 | 0.90 s | 48.4 | 37.0 | 0.5 GiB |
| Qwen2.5-0.5B | 4 | 0.99 s | 16.6 | 56.9 | 0.8 GiB |

These are llama.cpp numbers, averaged over three runs of 20 requests. The full tables, with Ollama, are in [`evidence/week5/results.md`](evidence/week5/results.md).

### Why we think this matters

In 2022, only 67% of South African public schools reported having internet access (dropping to 40% in KwaZulu-Natal). A model that runs on a school's own computer only needs the internet once, to get the model file (or a usb stick with the model). Our results suggest a few CPU cores are enough for a small group of learners to share one machine, however we haven't tested ordinary desktop CPUs or measured answer quality properly yet.

### Example: a physics worksheet

To see if the output would actually be usable in a classroom, we asked the model on our cluster to write a Grade 12 study guide on 1D kinematics with theory, two worked examples and three homework questions with an answer key: [`examples/physics-worksheet.jpeg`](examples/physics-worksheet.jpeg).

It wrote 1,176 tokens in 48 s (about 24 tokens/s, using Qwen2.5-1.5B). We checked the working and the answer key by hand and all of it was correct. The word problems are fairly plain rather than "story-based" as we asked, but the worksheet would be usable as-is. This was a quick check, and not a proper evaluation.

## Architecture

![System architecture](docs/images/architecture.png)

| VM | What runs on it |
|---|---|
| `edge-01` | WireGuard VPN, Pi-hole DNS, Wazuh manager, Suricata |
| `api-lb-01` | HAProxy for the Kubernetes API and web traffic |
| `k8s-cp-01` | Kubernetes control plane |
| `k8s-worker-01` | The inference servers (`llm-cpu` = llama.cpp, `ollama-cpu` = Ollama), one at a time |
| `k8s-worker-02` | The benchmark harness and other platform workloads |

The VMs are created with Terraform and configured with Ansible. Kubernetes (v1.36.4) uses Cilium for networking, Cinder CSI for storage, and Traefik and cert-manager for web access. Argo CD deploys everything from this repo, and Kubernetes secrets are only committed as Sealed Secrets. Prometheus, Grafana and Wazuh handle monitoring and security.

The AI agent path is: Student Platform → Agent Control Plane (ACP) → Hermes worker → CPU model. Network policies fence the agent: it has no Kubernetes token, no public route, and can only reach its database, Prometheus and the model.

## What's where

| Folder | Contents |
|---|---|
| [`infrastructure/terraform/`](infrastructure/terraform/) | OpenStack VMs, networks and security groups |
| [`infrastructure/ansible/`](infrastructure/ansible/) | Playbooks for each VM |
| [`gitops/`](gitops/) | Argo CD applications and Kubernetes manifests |
| [`bench/`](bench/) | Benchmark harness, the fixed prompts, Job template and tests |
| [`images/acp-hermes/`](images/acp-hermes/) | Our patched Hermes image (the CPU fix) |
| [`platform/`](platform/) | Student Platform web app |
| [`tools/`](tools/) | Script that writes the provenance manifest for each run |
| [`evidence/`](evidence/) | Evidence for each week: captures, screenshots, results and run manifests |
| [`examples/`](examples/) | Example output from the CPU model |
| [`paper/`](paper/), [`poster/`](poster/) | Technical paper and poster |
| [`docs/`](docs/) | Where commands run, secret handling, provenance, server settings |
| `week1/` to `week7/` | The programme's weekly guides. The programme overview is in [`docs/PROGRAMME.md`](docs/PROGRAMME.md) |

## Reproducing it

Private values (tfvars, inventories, keys) are not in the repo. [`docs/SECRETS-AND-LOCAL-FILES.md`](docs/SECRETS-AND-LOCAL-FILES.md) explains where they go, and [`docs/COMMAND-LOCATIONS.md`](docs/COMMAND-LOCATIONS.md) says which machine each command runs on.

1. Create the VMs (on your workstation):
   ```bash
   cd infrastructure/terraform/environment
   cp terraform.tfvars.example terraform.tfvars   # fill in your own values, don't commit it
   terraform init && terraform plan && terraform apply
   ```

2. Configure the hosts (on your workstation, with your own inventory):
   ```bash
   cd infrastructure/ansible
   for p in bootstrap edge api-lb wazuh-agents kubernetes-prereqs kubernetes argocd; do
     ansible-playbook -i <your-private-inventory> playbooks/$p.yml
   done
   ```

3. Argo CD then syncs [`gitops/bootstrap/root-application.yaml`](gitops/bootstrap/root-application.yaml), which deploys the platform, monitoring, inference servers, agent and benchmark apps.

4. To run a benchmark, turn on one inference server through Git, check the node is quiet with [`bench/quiet-node.sh`](bench/quiet-node.sh), and start a Job from [`bench/job-template.yaml`](bench/job-template.yaml) with a new `RUN_ID`. See [`bench/README.md`](bench/README.md).

5. Each run folder in [`evidence/week5/runs/`](evidence/week5/runs/) has a `manifest.yaml` with the Git commit, image digests, model hashes and a SHA-256 of every result file, so you can check a result against what produced it. All 103 recorded hashes verify.

The step-by-step guides we followed are in `week1/` to `week5/`.

## How we worked

We made a branch for each task and merged it into `dev` through a pull request. Terraform state, tfvars, private inventories and plain secrets never go into Git. Every benchmark run records its image digests, model hashes and result-file hashes. We kept failed and discarded runs in the evidence and run logs instead of deleting them.

## Limitations

We have no GPU results to compare against, and our CPUs are server-grade virtual cores, so a normal school computer will be slower. Each setting was run three times with 20 requests, so the 95th-percentile figures are rough. We didn't measure answer quality beyond the worksheet check, so comments on the quality of the responses cannot be made. Section V of the paper has the full list.

## Thanks

We thank CHPC for the Sebowa cloud resources, and Nyameko Lisa for the reference platform, the Agent Control Plane and all the help along the way.

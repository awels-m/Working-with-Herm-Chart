# Working-with-Herm-Chart
here i will be submitting my project on the above subject


TITLE: WORKING WITH HERM CHART


Shipping a Web Application to Kubernetes with Helm: Full Setup, Tailored Configuration, Deployment, Validation, Troubleshooting, and Reflections

## EXECUTIVE SUMMARY
I prepared Helm on my MacBook, generated a fresh chart, tailored its values and templates, rendered and inspected the manifests locally, and then rolled the app out to a local Kubernetes cluster. I validated the rollout and reached the app through port-forwarding. Along the way I hit several real issues and resolved each one: I initially downloaded an Intel/AMD Helm binary on an Apple Silicon machine and solved it by enabling Rosetta 2; I saw the “Kubernetes cluster unreachable at [http://localhost:8080”](http://localhost:8080”) error and fixed it by selecting Docker Desktop’s Kubernetes context and clearing stale environment variables; I ran into a “path ./webapp not found” message which I corrected by running Helm from the right directory; and I triggered “unknown field requests/limits in Container,” which I addressed by placing the resources block under the container properly (or by restoring the original templating line). I also explained the difference between pod-level and service-level port-forwarding, followed the project’s exact steps, and noted why forwarding to the Service is usually easier to live with. The lab cemented my understanding of charts, values, and templates and gave me a reliable, repeatable workflow. I’m genuinely grateful to Darey.io for a structure that encouraged me to go past the bare minimum.

## OBJECTIVES

1. Get Helm installed and prove it can communicate with my cluster.
2. Scaffold a brand-new chart for a simple web service.
3. Learn and adapt Chart.yaml, values.yaml, and the templates directory.
4. Use linting and local rendering to catch mistakes before applying anything.
5. Install the chart, confirm the release, and open the application.
6. Document each failure I encountered and the precise remedy.
7. Reconcile what the project expected with the alternative method I used.

## ENVIRONMENT AND PREREQUISITES
Hardware: Apple Silicon MacBook (ARM64).
Editor: Visual Studio Code using the built-in terminal.
Runtime: Docker Desktop for Mac with Kubernetes enabled.
CLI tools: kubectl from Homebrew; Helm installed manually per the lab.
Version control: Git initialized from the start to track every change.

## WHY I USED HELM
Kubernetes thrives on YAML, but hand-maintaining multiple sets for different environments quickly becomes unwieldy. Helm packages those manifests as a chart and lets me pipe configuration through values so one template set can serve dev, test, and prod. It also gives me a clean release lifecycle — install, upgrade, rollback, and uninstall — which improves safety and consistency.

## CHARTS, VALUES, AND TEMPLATES IN PLAIN LANGUAGE
Chart.yaml is the identification card for the chart: its name, chart version, and the application’s version. It’s metadata only — no resources are created from it directly.
values.yaml holds the defaults that templates consume: image coordinates, replica counts, service style and ports, resource requests/limits, and so on. I override these per environment without touching the templates.
templates/ is the set of blueprints. They’re Kubernetes manifests with placeholders that Helm fills using values. Helpers in the \_helpers file keep names and labels uniform so Services always match Pods reliably.

## STEP 1: INSTALLING HELM ON APPLE SILICON
What I did and why: I followed the lab’s download-extract-move-verify flow to understand precisely where the binary lives and how PATH is used.

## Problem I hit: I grabbed a darwin-amd64 (Intel/AMD) Helm artifact on an ARM Mac, so the binary wouldn’t run natively.
### Cause: architecture mismatch.
### Remedy: I enabled Rosetta 2 so macOS could run the x86\_64 Helm. After that, Helm printed its version and I continued.
### Alternative note: A native ARM64 Helm via a package manager would be cleaner, but Rosetta 2 was the fastest path that kept me aligned with the lab links.

### Verification: I confirmed Helm reported a client version and, after fixing my context (next section), that kubectl could talk to the cluster.

## STEP 2: GENERATING THE CHART
I created a fresh project folder and used Helm to scaffold a chart named webapp. The scaffold provided Chart.yaml, values.yaml, a templates folder with a Deployment and Service, a helpers file for standardized names and labels, NOTES for post-install hints, and a tests directory. I committed the initial state to Git to keep a crisp history.

## STEP 3: TUNING VALUES AND TEMPLATES
Image and scaling: In values.yaml I set the image repository to nginx with a stable tag and chose an appropriate replica count for local runs. I kept the pull policy conservative to avoid needless pulls.

Resource settings in the right place: The lab guided me to define CPU and memory requests/limits. The crucial detail is placement: the resources block must live under the container, and the requests and limits must live under resources. To keep this foolproof, I either restored the original templating line that injects .Values.resources with proper indentation or hand-nested the YAML with careful spacing. I configured the actual requests and limits in values.yaml so overrides remain easy.

Labels and readiness: I verified that labels on the Deployment matched the Service selectors through the shared helpers, preventing the classic “no endpoints” issue.

Exposure choice: For local browsing, I elected to port-forward to the Service on port 80 and open a high local port like 8081 rather than change the Service type or add an Ingress for the lab.

## STEP 4: VALIDATING LOCALLY
I ran Helm’s linter to catch structural mistakes and rendered the templates to plain YAML for inspection. Reading the generated Deployment and Service allowed me to spot issues without touching the cluster.

## Specific error I fixed here: “unknown field requests/limits in Container.”
Cause: the resources stanza wasn’t nested under the container; indentation caused Kubernetes to interpret those keys as top-level container fields.
Fix: restore the templating line under the container or correctly nest the static YAML under resources with the correct spaces. After that, lint and render were clean.

## STEP 5: FIRST CONTACT WITH THE CLUSTER AND CONNECTIVITY FIX
Symptom: “Kubernetes cluster unreachable: [http://localhost:8080](http://localhost:8080) … connection refused.”
Reason: my tools were pointing at the legacy insecure localhost endpoint instead of Docker Desktop’s Kubernetes context over HTTPS. This often stems from the wrong kube context or old environment variables that override kubeconfig.

## What I did:
I made sure Kubernetes in Docker Desktop was enabled and fully started.
I switched the context to Docker Desktop.
I cleared any stray variables that force localhost and ensured the standard kubeconfig path was used.
I confirmed success by asking the cluster for info over HTTPS and checking that the node was Ready.

## Result: kubectl worked cleanly, and Helm immediately followed suit.

STEP 6: FIXING THE PATH ISSUE DURING INSTALL
Message seen: “path ./webapp not found.”
Why: I was invoking Helm from a folder that didn’t contain the chart directory.
Fix: I either ran the command from the parent directory that actually contains webapp or changed into webapp and installed the chart in place. After that, Helm located Chart.yaml and proceeded.

## STEP 7: DEPLOYMENT, CHECKS, AND ACCESS
I installed the chart as the my-webapp release and verified it appeared in Helm’s release list. I checked the Deployment, ReplicaSet, and Pod, and I inspected the Service to ensure its selectors and ports were correct.

How I reached the app: expected path vs. practical path
The lab’s route was pod-level forwarding: retrieve the Pod name via labels, read the container’s port from the Pod spec, then forward my machine’s 8081 to that port and open the loopback address. This is precise but brittle if the Pod name changes during restarts.
My first approach was service-level forwarding: forward localhost:8081 to the Service’s port (commonly 80). Because the Service is stable across restarts and scaling, this is easier for beginners and more resilient. I then also repeated the lab’s exact pod-level sequence to match their instructions and confirm I understood both techniques.

## ANTICIPATED PITFALLS AND HOW I WOULD HANDLE THEM
No endpoints on the Service: This happens when labels don’t match. I kept labels centralized in helpers, verified them, and checked endpoints to ensure the Service saw the Pods.
Image pull failures: Wrong name or tag, private registries, or architecture mismatches can block startup. I used a multi-arch nginx image, and for private registries I’d add an image pull secret and reference it in values.yaml.
Immutable updates: Some fields (like switching a Service type) can’t be changed in place. For those, I would recreate the resource or plan a one-time migration.
Indentation mistakes: YAML requires consistent spacing. The linter plus local rendering helped me catch indentation issues before the API server did.
Namespace confusion: I confirmed the release namespace from Helm and consistently passed the namespace when listing or describing resources.

## OBSERVABILITY AND HEALTH CHECKS I RAN
I watched the Deployment’s rollout until it reported success and Pods transitioned to Ready. I tailed application logs to ensure HTTP traffic was being served. I described the Service to verify ports and inspected endpoints to confirm proper wiring. For quick local tests, I preferred port-forwarding to the Service on 8081 and loaded the page in a browser.

## CLEANUP AND REPEATABILITY
I uninstalled the release to ensure Helm cleaned up everything it owned. I also packaged the chart to see the distributable artifact and rehearsed rolling updates by changing replica counts and upgrading the release, observing a new ReplicaSet take over.

## FAILURES I TURNED INTO SUCCESSES
Wrong Helm architecture on Apple Silicon: I recognized the mismatch, enabled Rosetta 2, and moved forward. Lesson: prefer native ARM64 binaries, but Rosetta is a practical bridge when links default to x86\_64.
Cluster aiming at [http://localhost:8080](http://localhost:8080): I learned to check context first. Switching to Docker Desktop’s context and unsetting stale variables fixed it instantly. Lesson: always run cluster-info and list nodes before deploying — if those fail, fix connectivity first.
Chart path not found: I issued the install from the correct directory. Lesson: verify that the path you give Helm contains Chart.yaml.
Requests/limits error: I corrected the nesting and, when helpful, relied on the chart’s templating to pull the resources block from values with the right indentation. Lesson: keep configuration in values and import it into templates; it prevents subtle YAML mistakes and supports environment overlays.

## BEYOND THE CORE LAB
I clarified the difference between a chart’s version and the application’s version and how both should evolve. I saw how helpers enforce label and name consistency, which keeps Services and Pods in sync. I exercised both port-forwarding styles and concluded the Service approach is the better teaching default. I also became more comfortable developing on Apple Silicon in a world where many artifacts still default to x86.

The images below depicts these
![1img](./1img.png)
![2img](./2img.png)
![3img](./3img.png)
![4img](./4img.png)
![5img](./6img.png)
![6img](./6img.png)
![7img](./7img.png)
![8img](./8img.png)
![9img](./9img.png)
![10img](./10img.png)
![11img](./11img.png)
![12img](./12img.png)
![13img](./13img.png)
![14img](./14img.png)
![15img](./15img.png)
![16img](./16img.png)
![17img](./17img.png)
![18img](./18img.png)

DETAILED CONCLUSION
I used Helm to package and deploy a web app to a local Kubernetes cluster and proved it worked in the browser. I began by internalizing the roles of Chart.yaml, values.yaml, and templates; scaffolded a chart; customized images, scaling, resources, and labels; then linted and rendered locally. My initial deploy attempts surfaced real issues — an x86\_64 Helm on Apple Silicon, a kube context that pointed to the wrong endpoint, running Helm from the wrong directory, and mis-nested resource settings. I resolved each one with targeted fixes, re-validated, and proceeded. After the context and YAML structure were corrected, the deployment went through, the rollout completed, and I accessed the app via a stable Service port-forward. I then replayed the project’s exact pod-level steps to align with the deliverables while keeping a practical method I’ll genuinely use.

This project reinforced habits I intend to keep: verify cluster connectivity before touching Helm, lint and render templates first, drive configuration through values rather than editing templates directly, and prefer Service-centric access when teaching or testing. I’m grateful to Darey.io for broadening my understanding and giving me room to stretch. The outcome isn’t just a working demo — it’s a reliable pattern I can reuse confidently for future workloads.

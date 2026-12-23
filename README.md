# Akhil Jain — DevOps & Cloud Platform Engineering Portfolio

A responsive, static portfolio website with seven interactive engineering case studies and project-specific architecture diagrams.

## Run locally

Open `index.html` in a modern browser. There is no build step or package installation.

## Interactive experience

- Seven unique architecture maps: Hunch multi-cloud platform, AWS Control Tower + AFT, ServiceNow/AAP IAM automation, Jenkins CI/CD, Kubernetes GitOps, observability, and Golden AMI engineering.
- Each map uses clickable SVG components and labelled connectors. Selecting a node synchronises the stage navigator, technical inspector, validation checks and highlighted workflow path.
- Play, pause, resume and reset controls animate a guided walkthrough across the five engineering stages.
- Each project includes technical deep dives, operational scenarios and architecture trade-offs.
- Desktop diagrams fit within the project panel. On mobile, only the diagram canvas scrolls horizontally; the page itself remains within the device width.

## Accuracy and confidentiality notes

Architecture diagrams are simplified, interactive project views—not live infrastructure maps or claims of exact production topology. The portfolio distinguishes user-described experience from illustrative reference architecture and recommended engineering controls. Review project statements, metrics, integration details and environment-specific claims before publishing.

The AFT case study distinguishes the AWS Control Tower management account from the dedicated AFT management account and separates account vending from post-provisioning customizations. The IAM automation section treats the ServiceNow-to-AAP integration as an environment-specific API/custom integration boundary rather than claiming an out-of-the-box ServiceNow webhook in Ansible Automation Platform.

Client names are intentionally omitted from public-facing experience descriptions.

## Publish to the existing Vercel site

1. Download and extract this ZIP.
2. In the Git repository connected to your Vercel project, replace the root `index.html` with this file.
3. Commit and push the change to the configured deployment branch.
4. Confirm the Vercel deployment succeeds, then review the live website on desktop and mobile.

The files in this package are prepared locally; this package does not itself deploy or modify the live Vercel site.

## Profile links

- Website: https://akhil-jain-dev.vercel.app/
- GitHub: https://github.com/akhiljain26845
- LinkedIn: https://www.linkedin.com/in/akhil-jain-83444b106
- Email: akhiljain26845@gmail.com

## Technical documentation consulted

- AWS Control Tower Account Factory for Terraform (AFT): https://docs.aws.amazon.com/controltower/latest/userguide/aft-getting-started.html
- AWS AFT architecture and workflow: https://docs.aws.amazon.com/controltower/latest/userguide/aft-account-provisioning.html
- Red Hat Ansible Automation Platform workflows: https://docs.ansible.com/automation-controller/latest/html/userguide/workflows.html
- Red Hat Ansible Automation Platform webhook configuration: https://docs.ansible.com/automation-controller/latest/html/userguide/webhooks.html
- Jenkins Pipeline: https://www.jenkins.io/doc/book/pipeline/
- Argo CD automated sync: https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/
- Prometheus `histogram_quantile()`: https://prometheus.io/docs/prometheus/latest/querying/functions/#histogram_quantile
- OpenTelemetry Collector: https://opentelemetry.io/docs/collector/
- HashiCorp Packer Amazon EBS builder: https://developer.hashicorp.com/packer/integrations/hashicorp/amazon/latest/components/builder/ebs

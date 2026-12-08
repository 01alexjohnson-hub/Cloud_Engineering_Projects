# Cloud Engineering Projects

Infrastructure built by someone who used to audit it. I spent years assessing AWS, Azure and GCP environments for FedRAMP as a 3PAO assessor. These projects are the other side of that work: cloud infrastructure that starts compliant instead of getting fixed after the assessment.

Every resource and every policy here maps to a NIST 800-53 control, and everything was built on a near-zero budget: free tier, local tools, one short proof deploy for evidence, then tear down.

## Projects

| Project | What it is | Highlights |
|---|---|---|
| [FedRAMP-Ready AWS Landing Zone](./fedramp-aws-landing-zone/) | Terraform for a multi-account AWS Organization with FedRAMP guardrails | 77 resources, 7 modules, 17 NIST 800-53 controls; deployed live and scored by Security Hub, then destroyed |
| [Compliance-as-Code CI/CD Pipeline](./compliance-cicd-pipeline/) | GitHub Actions pipeline that blocks non-compliant Terraform before it deploys | 7 stages (tflint, validate, Checkov, plan, OPA, report, PR comment), 7 custom Rego policies, baseline-aware gating |

The pipeline scans the landing zone's Terraform as its sample code, so the two projects work together: one builds the environment, the other keeps it compliant as it changes.

**Built with:** Terraform, AWS (Organizations, SCPs, IAM, VPC, CloudTrail, GuardDuty, Security Hub, Config, S3, CloudWatch), GitHub Actions, Open Policy Agent / Rego, Checkov, tflint, Python.

## Lessons learned

**Scanning is 30% of the work, gating is 70%.** Getting Checkov and OPA to produce findings was the easy part. Deciding what actually fails a pull request was the real engineering: documented exceptions can't block every PR, but new violations still have to. That's why the pipeline diffs each PR against a baseline of accepted findings instead of using a simple pass/fail, and why each scanner owns a clear set of checks so they don't produce duplicate or contradictory gates.

**`terraform destroy` doesn't turn everything off.** After the landing zone's proof deploy, Security Hub and GuardDuty kept billing quietly across 16 to 17 regions, because they're account and region-level subscriptions, not resources the stack cleaned up. The signal was a small but climbing bill and a top-spend region where nothing had been deployed. The fix was a scripted region-by-region disable and verify. The takeaway: billing, not the resource list, is the ground truth for whether something is really off, and any module that enables a service across regions needs a matching teardown path.

**Pin versions and validate the CI environment before building on it.** Debugging the OPA policies against Rego v1 in CI was a reminder to pin tool versions and confirm what the runner actually has before stacking more stages on top of it.

## About

Alex Johnson: FedRAMP and FISMA assessment background, now building AI agents and cloud automation. Each project folder has its own README with architecture, control mapping and a quick start.

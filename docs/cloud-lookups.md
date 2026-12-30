# Cloud lookups

Most review tools read the diff and, at best, the rest of the repository. That can't catch the bug where the code is
right and the deployed world is wrong. Some examples:

- a value in AWS Parameter Store that the changed code can no longer parse
- a parameter or environment variable that is set in staging and missing in production
- a queue whose settings the new code assumes are different (FIFO, visibility timeout, message size)
- a role that lacks the permission a new call needs

With cloud lookups on, pickthree checks the pull request against the **live state** of the resources your app runs
with, at review time. A finding that rests on a lookup names the resource and the environment, and says when it was
checked:

> _Deployed state checked:_ SSM parameter /myapp/staging/timeout in `staging` and SSM parameter
> /myapp/prod/timeout in `production`, as of 2026-12-30 14:02 UTC (review time, not deploy time).

The review body says how many lookups it made, or why cloud checks were skipped.

## How it works

- **Typed, read-only tools.** During the review the model can read a parameter, list the parameters under a path,
  describe a secret, describe a queue, read a Lambda function's settings, or ask IAM's policy simulator whether a role
  may make a call. There is no general cloud CLI, and every tool sends only fixed read actions.
- **It finds what to look up in your repository.** It looks at the config keys and parameter names the changed code
  reads, at your infrastructure code (Terraform, CDK, CloudFormation, Serverless, SAM) and at your deploy config. It
  looks up only names it found there.
- **It assumes a role in your own account.** The review runs on your runner and exchanges the job's GitHub OIDC token
  for short-lived credentials of a read-only role you create. Pickthree the company never holds a credential. The role
  session is named `pickthree-<run id>`, so every read shows in your CloudTrail.

## What it can and can't see

| Resource | Pickthree sees | Pickthree never sees |
|---|---|---|
| SSM parameter, `String` or `StringList` | type, version, last-modified time, the value | |
| SSM parameter, `SecureString` | type, version, last-modified time | the value (it is read without decryption, and the ciphertext is dropped) |
| Secrets Manager secret | whether it exists, last changed, rotation | the value (the role is denied `GetSecretValue`, and pickthree has no tool that asks for it) |
| SQS queue | its attributes (FIFO, visibility timeout, retention, size, redrive) | its messages |
| Lambda function | runtime, handler, timeout, memory, layers, the **names** of its environment variables | their values |
| An app role | allowed or denied per action, from IAM's policy simulator | |

**Plain values go to the model.** A `String` parameter's value is part of the prompt, so it goes to Anthropic under
your own API key, like the diff does. If some of your plain-text config is sensitive, exclude it (below) or keep it out
of the role's path prefix.

**Values are never posted.** Before anything is saved or posted, pickthree takes every plain value the run read out
of the findings, the audit's evidence, the repeated patterns, the checklist notes, the summary and the overview, and
puts `‹deployed value›` in its place. A suggested fix that would quote a value is left out instead, so you never get a
suggestion with a placeholder in its code. Bare words such as `true`, `false` or `enabled` are left alone. A comment
names the resource, the environment and the time, never the value.

**IAM is the boundary, not the prompt.** The role grants exact read actions on the name prefixes you choose, and
denies decryption and secret values outright. A hijacked review can read only what that policy allows. Pickthree checks
this a second time: its client refuses any action outside its read table, and a build-time test fails if that table
holds a mutating action. Lambda's `GetFunctionConfiguration` returns environment variable values to the caller, and
IAM can't grant the names alone. Pickthree keeps only the names, but if that is not enough for you, leave
`FunctionNamePrefix` empty.

## Untrusted pull requests

Fork PRs and PRs by authors outside your organisation get a diff-only review. Pickthree looks up nothing for them,
and the review says so. Concretely, pickthree trusts a PR only when its head repository is the base repository and
GitHub calls the author `OWNER`, `MEMBER` or `COLLABORATOR`, or, for an author GitHub labels otherwise (it labels a
private org member `CONTRIBUTOR`), when the author is a person with `admin`, `maintain` or `write` permission on the
repository. The role's trust policy, which you control, is the other
half: the template lets only `pull_request` runs of the one repository assume it. A `pull_request` run from a fork
gets no OIDC token at all.

## Set it up

### 1. Create the role

Deploy [`cloud/pickthree-readonly-role.yaml`](../cloud/pickthree-readonly-role.yaml) with CloudFormation in each
account you want reviews to read (an account per environment, or one account for all of them). Read it first: it is
short, and it is everything pickthree may do.

```bash
gh api repos/<owner>/<repo> --jq '.owner.id, .id'   # GitHubOwnerId, GitHubRepoId

aws cloudformation deploy \
  --stack-name pickthree-review-readonly \
  --template-file pickthree-readonly-role.yaml \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides \
    GitHubOwner=<owner> GitHubRepo=<repo> GitHubOwnerId=<owner id> GitHubRepoId=<repo id> \
    ParameterPathPrefix=/myapp/ SecretNamePrefix=myapp/ QueueNamePrefix=myapp- FunctionNamePrefix=myapp-
```

- **Both GitHub OIDC subject formats are trusted.** Repositories created after 2026-07-15 send the immutable subject
  `repo:<owner>@<owner id>/<repo>@<repo id>:pull_request` by default. Older ones send `repo:<owner>/<repo>:pull_request`
  unless they opt in to the new format. The role accepts either, pinned to the one repository. Check yours with
  `gh api repos/<owner>/<repo>/actions/oidc/customization/sub`.
- `SubjectEvent=environment:<name>` pins the role to a GitHub environment instead of `pull_request`.
- If the account already has a `token.actions.githubusercontent.com` OIDC provider, pass its ARN as
  `ExistingOidcProviderArn`.
- Leave a prefix empty to grant nothing of that kind. `SimulatePrincipalArns` lists the app roles a review may check
  permissions for.
- `LocalPrincipalArn` optionally lets one IAM user or role assume it with `sts:AssumeRole`, for reviews you run from a
  workstation (pickthree uses the AWS credentials in the environment for that).

**To revoke access,** delete the stack, or remove the environment from `.pickthree.yaml`.

### 2. Name the environments

In `.pickthree.yaml`, on your default branch:

```yaml
cloud:
  aws:
    environments:
      staging:
        role: arn:aws:iam::111111111111:role/pickthree-review-readonly
        region: eu-west-1
      production:
        role: arn:aws:iam::222222222222:role/pickthree-review-readonly
        region: eu-west-1
    exclude:
      - /myapp/prod/payments/
```

- Only the environments listed here are ever read. Listing only `staging` is a fine answer. Roles and regions must be
  in the standard `aws` partition: China, GovCloud and isolated regions are not supported.
- `exclude` lists name prefixes (of parameters, secrets, queues, functions and roles) that are never looked up, and
  are left out of a listing. A secret or function named by its ARN is matched by its name.
- Pickthree reads this file from the **base branch**, like all of its policy. A pull request can't add an environment,
  point a review at another role, or drop an exclusion for its own review.
- `cloud` can't be set in your personal `~/.pickthree/config.yaml`. Only the repository decides.

### 3. Let the job ask for an OIDC token

Add `id-token: write` to the review job's permissions:

```yaml
permissions:
  contents: write
  pull-requests: write
  issues: read
  id-token: write
```

Without it the review still runs, and says that cloud checks were skipped.

## When cloud checks are skipped

| The review says | Why |
|---|---|
| _Cloud checks skipped: a PR from a fork gets a diff-only review._ | the PR's head is another repository |
| _Cloud checks skipped: the PR's author is outside the repository's organisation (…)._ | GitHub doesn't call the author an owner, member or collaborator, and they can't write to the repository |
| _Cloud checks skipped: the PR author's permission on the repository could not be read._ | GitHub refused or failed the permission read for an author it didn't call a member |
| _Cloud checks skipped: no credentials to assume the role with (…)._ | the job lacks `id-token: write`, and there are no AWS credentials in the environment |
| _Cloud checks skipped: the network is off (PICKTHREE_NO_NETWORK)._ | `PICKTHREE_NO_NETWORK` is set |

With no `cloud` in `.pickthree.yaml`, the review runs as it always has and says nothing about the cloud.

## Limits

- AWS only, for now: SSM Parameter Store, Secrets Manager (metadata), SQS, Lambda and IAM's policy simulator.
- A review makes at most 60 lookups, and the same lookup twice is answered from the first.
- A lookup shows the state **as of review time**. A deploy after the review can change it.
- When a name is built at runtime, or differs per environment in a way the repository doesn't spell out, the review
  may not find the resource. It never guesses names.

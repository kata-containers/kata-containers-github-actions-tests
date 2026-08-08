# Two-lane CI

How a pull request is tested without handing its code the project's
credentials, and how a pull request that changes the CI is tested by the CI it
changes.

!!! warning "A proof of concept, looking for an owner"
    The design below runs end to end, but only part of the CI has moved onto
    it. What remains is listed under [What is still to do](#what-is-still-to-do).
    Anyone picking this up should read
    [The files that cannot test themselves](#the-files-that-cannot-test-themselves)
    and [Repository settings this rests on](#repository-settings-this-rests-on)
    first, because neither is visible from the code.

## The problem

Almost all of this project's CI ran on `pull_request_target`. That trigger
resolves the workflow file from the base branch, then runs the fork's code with
the repository's secrets. Two consequences shaped everything here.

A contributor got no CI at all until a maintainer added a label. That is a
person's attention standing between a push and its first test result, on every
push.

Worse, a pull request that changed the CI could not be tested by the CI it
changed. `pull_request_target` runs the base branch's copy of every workflow, so
the new one never ran, the old one ran instead, and the result was green having
tested none of the change. The way around it was to push the branch into the
main repository and run `ci-devel` by hand: unreviewed code, inside the
repository being protected, tested on a branch rather than on the pull request.

!!! info "What forced the timing"
    `actions/checkout` from v7 on refuses to check out a fork's commit in a
    privileged context unless the caller passes `allow-unsafe-pr-checkout`. That
    did not create the problem. It made it impossible to keep ignoring.

## The shape

Three runs, in order, each doing only what its trigger safely allows.

```mermaid
flowchart TD
    PR[Fork pull request] -->|pull_request| U["<b>Untrusted lane</b><br/>ci-on-push.yaml<br/>no secrets · free runners · every push"]
    U -->|artifacts| T["<b>Trusted lane</b><br/>ci-on-push-trusted.yaml<br/>workflow_run · holds the secrets · builds nothing"]
    T -->|"the pull request's commit,<br/>on a branch of this repository"| D["<b>Dispatched run</b><br/>ci-pr-suites.yaml<br/>workflow_dispatch · the pull request's own workflow files"]
    T -.->|commit status| PR
    D -.->|commit status| PR
```

The build — the largest and least reviewable body of code in any pull request —
never sees a secret. What runs with credentials is a thin lane that publishes
artifacts somebody else built, and the suites a maintainer agreed to run by
labelling.

## The untrusted lane

`.github/workflows/ci-on-push.yaml`, on `pull_request`: every push, every fork,
no label. It builds the amd64 and arm64 tarballs and runs everything that fits
on a runner GitHub hands out — basic CI, CRI-containerd, the Kubernetes suites
on free runners, `kata-deploy` and `kata-monitor` tests.

It holds nothing worth stealing: `permissions: {}` at the top, and a fork's
`pull_request` is given no repository secrets in any case. Two consequences had
to be designed around.

**Images cannot be pushed to a registry.** The build writes each image as a
Docker archive instead, uploads it as an artifact, and the test job loads it
straight into the cluster's image store — `import_image_archives` in
`tests/gha-run-k8s-common.sh`. The images are tagged for `localhost`
deliberately: if a load silently fails, the pull fails and the test goes red,
rather than passing against whatever happened to be in the registry.

**Kernel module signing wants a pin, and a pin is a secret.** The composite
action in `.github/actions/kbuild-sign-pin/` uses the real one where it exists
and otherwise derives an ephemeral pin, masked in the log and identical across
every job of the run.

## The trusted lane

`.github/workflows/ci-on-push-trusted.yaml`, on `workflow_run` of the untrusted
lane. It builds nothing. Its jobs, in order:

`resolve`
:   Finds the pull request behind the run and reads its labels. A fork's commit
    cannot be resolved through `commits/{sha}/pulls`, so this asks
    `pulls?state=open&head={owner}:{branch}` and filters by SHA. It posts the
    pointer status described below, and decides whether anything privileged may
    run at all.

`wait-for-artifacts`
:   Polls the untrusted run until what this lane consumes has been uploaded.

`authorise`
:   Re-reads the label and re-checks the head SHA immediately before the first
    privileged step. A label removed, or a branch force-pushed, while the lane
    sat in a queue stops it here.

`publish-images`
:   Loads the archives the untrusted lane produced and pushes them to `ghcr.io`.

`dispatch-suites`
:   Puts the pull request's commit on `ci/pr-<number>`, dispatches the suites
    there, points the pull request at the resulting run, and waits for it.

`report`
:   Fails when anything above failed or was cancelled, so that the run's
    conclusion means what it says.

### Why a dispatched run exists at all

A `workflow_run` reads its own workflow file from the default branch, and so
does every reusable workflow it reaches through `uses: ./`. Calling the suites
from the trusted lane would therefore run the default branch's copy of
`run-k8s-tests-on-aks.yaml`, and a pull request changing that suite would watch
the old one pass — the original problem, moved.

`workflow_dispatch` is the only trigger that reads its workflow file from a ref
of the caller's choosing, and that ref has to be a branch: `refs/pull/N/head` is
refused outright. Hence `ci/pr-<number>`, a branch of this repository carrying
the pull request's commit, force-pushed on each run and deleted when the pull
request closes by `.github/workflows/ci-pr-branch-cleanup.yaml`.

!!! danger "What that costs, stated plainly"
    A dispatched run is privileged and its YAML is a fork's. It can name any
    secret this repository holds and ask for any token scope the repository
    allows. `ok-to-test` is what stands in front of it, exactly as it does on
    the `pull_request_target` lane this replaces. The containment is
    configuration rather than workflow code — see
    [Repository settings this rests on](#repository-settings-this-rests-on).

!!! failure "What does not help, so that nobody reaches for it"
    Scoping the Azure federated credential by OIDC subject. The subject names a
    workflow path and a ref, and both are identical whether the file came from
    the default branch or from a fork, because this design puts the fork's copy
    at that very path on a branch of this repository.

### The pointer status

A `workflow_run` run is attributed to the default branch, so nothing that
searches by the pull request's head SHA finds it — Gatekeeper included. The
trusted lane therefore posts a commit status on the head SHA under the context
`Trusted CI lane`, whose target URL is its own run, and a second one for the
dispatched run.

Gatekeeper follows both, in `get_pointed_at_runs` in
`tools/testing/gatekeeper/jobs.py`, and reads those runs' jobs directly. Check
names, live status and fail-fast behaviour are all unchanged as a result. Only a
token with write access can post a commit status, and a fork's `pull_request`
never gets one, so the pointer cannot be forged by the code under test.

## The label

`ok-to-test` no longer gates builds or static checks. It gates one thing:
running a pull request's own workflow files and tests with this repository's
credentials, on hardware the project pays for.

- `.github/workflows/revoke-ok-to-test.yaml` takes the label away when someone
  without write access force-pushes, so it cannot outlive the diff it was
  granted for.
- The `authorise` job re-checks it, so removing it mid-run stops the run.
- Adding it late starts the lane that was waiting for it, through
  `.github/workflows/retest.yaml`, which also answers `/retest` from a member or
  collaborator. Neither is optional plumbing: `workflow_run` fires once, when
  the untrusted lane is first requested, and never again for that run.

## Gatekeeper

`tools/testing/gatekeeper/required-tests.yaml` maps changed paths to sets of
required checks. The sets follow the lanes:

| Set | What is in it | Label required |
| --- | --- | --- |
| `test` | the untrusted lane's suites | none |
| `test-trusted` | the dispatched run's suites | `ok-to-test` |
| `test-prt` | whatever still needs the `pull_request_target` lane | `ok-to-test-prt` |
| `static` | static checks, the self-hosted ones included | none |

A change under `.github/workflows/` requires the test sets, because a change to
a suite is now genuinely exercised before it merges. A change under `tests/`
does the same.

!!! note "Check names are structural"
    A check is named `Root workflow / caller job / leaf job (matrix)`. Renaming
    a job or a workflow renames its check, and Gatekeeper waits for a name it
    will never see — for hours, since a name it has not seen is a job it assumes
    is still to come. Change `required-tests.yaml` in the same commit.

## Spending scarce hardware last

A tier that needs machines the project is short of can wait for a cheaper tier
covering the same ground.

Within one run, `needs:` does it: `run-k8s-tests-on-tee` in
`run-kata-coco-tests.yaml` waits for `run-k8s-tests-coco-nontee`, which runs on
a free runner. The `gate-tee-on-nontee` input decides whether a failure merely
delays it or stops it altogether. Pull requests stop; nightlies do not, because
losing a night of TDX and SNP coverage to one non-TEE flake costs more than the
machines do.

Across runs — the cheap tier in the untrusted lane, the expensive one in the
dispatched run — `needs:` cannot reach, so `.github/workflows/wait-for-jobs.yaml`
polls the other run by job name. The dispatched run is handed the untrusted
run's id as `artifact-run-id`, and that is the run to watch.

## The files that cannot test themselves

A privileged trigger always resolves its workflow file from the default branch.
That is these five files, and keeping the list at five is the point:

```text title="Always the default branch's copy"
.github/workflows/ci-on-push-trusted.yaml     the trusted lane
.github/workflows/ci-pr-branch-cleanup.yaml   deletes ci/pr-<N>
.github/workflows/gatekeeper.yaml
.github/workflows/retest.yaml                 /retest, and the label start
.github/workflows/revoke-ok-to-test.yaml
```

Everything else is the pull request's own: `tests/`, the build scripts, every
suite workflow including `run-k8s-tests-on-aks.yaml`, and Gatekeeper's
configuration and its Python. A new test runs. A changed suite runs. Only wiring
a *new* suite into one of the five above waits for a merge.

## Repository settings this rests on

None of this is visible in the code, and the containment depends on all of it.

!!! danger "The default `GITHUB_TOKEN` permission must be read-only"
    A workflow may only reduce what the repository allows, never exceed it,
    which is what stops a fork's YAML — running dispatched, and privileged —
    from asking for `packages: write`. Publishing stays in the trusted lane,
    which is always the default branch's code.

`ci-dispatcher` environment
:   Holds `CI_DISPATCH_TOKEN`, with a deployment branch policy naming only the
    default branch. A job on `ci/pr-<N>` that asks for this environment never
    starts at all, which is how the token is kept out of reach of the
    fork-authored YAML on that branch.

`CI_DISPATCH_TOKEN`
:   A fine-grained token with `Contents: write` and `Workflows: write` on this
    repository. `GITHUB_TOKEN` cannot do this job: GitHub refuses an App token
    any ref write whose commit introduces workflow files, and there is no
    permission a workflow can ask for to change that. Deleting such a ref is
    allowed, which is why the branch cleanup needs nothing special.

`ci` environment
:   Used by the suites. It must **not** carry a deployment branch policy that
    excludes `ci/pr-*`, or the dispatched run never starts.

Labels
:   `ok-to-test` for the trusted and dispatched work; `ok-to-test-prt` for
    whatever is left on the old lane.

## What is still to do

- Move the remaining suites off `pull_request_target`, one at a time: coco,
  NVIDIA, zvsi. Each move is a suite call added to `ci-pr-suites.yaml` and a set
  of names moved in `required-tests.yaml`.
- Build s390x and ppc64le in the trusted lane. Those builds need a self-hosted
  runner, so they need `allow-unsafe-pr-checkout` with no secrets passed and
  minimal permissions: a narrow exception, documented where it is made.
- Answer the self-hosted question. The untrusted lane runs fork code on the
  project's s390x and ppc64le machines with no label in front of it. No secret
  is reachable from there, so what is exposed is the machine: if those runners
  are ephemeral, this is bounded to abuse of compute, and if they are long-lived
  hosts, one job can leave something behind for the next. Ephemeral runners, and
  keeping credentialed pools apart from this one, is the answer. A label is not:
  fork code ran on those machines after `ok-to-test` anyway.
- Extend the tiering to NVIDIA: GPU after arm64 CPU, arm64 CPU after x86_64. The
  last of those is a cross-run wait.
- Delete `ci-on-push-prt.yaml`, and `ci.yaml`'s privileged path with it, once
  nothing needs them.
- Replace `CI_DISPATCH_TOKEN` with a GitHub App, so that the credential is not
  tied to one person.

!!! note "Deviations in the sandbox repository"
    `kata-containers-github-actions-tests` is where this was proven, and its
    `main` carries one final commit holding everything true only there: s390x
    and ppc64le jobs commented out, the `pull_request_target` set silenced, and
    images published under that repository's own package namespace. Reverting
    that one commit gives the state meant for `kata-containers`.

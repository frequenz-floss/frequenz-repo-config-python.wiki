# Configuring a new GitHub repository

There is quite a bit of configuration that needs to be done when creating a new open source repository.

## Issues

### Labels

Review the list of labels and add:

* `part:xxx` labels that make sense to the project
* All labels used by automation in the project, for example look for labels listed in:

  * `.github/keylabeler.yml`
  * `.github/labeler.yml`
  * `.github/dependabot.yml`
  * `.github/workflows/release-notes-check.yml`

## Discussions

This depends on the repo, but in general we want this:

* Remove the *Show and tell* and *Poll* categories
* Rename the *Q&A* category to *Support* and change the emoji to :sos:

## Settings

### General

#### Default branch

* Rename to `v0.x.x` (this is required for the common CI to work properly when creating releases)

#### Features

- [ ] Wikis
- [x] Issues
- [ ] Sponsorships
- [x] Projects
- [x] Preserve this repository
- [x] Discussions

#### Pull Requests

- [x] Allow merge commits: Default to pull request title and description
- [ ] Allow squash merging
- [ ] Allow rebase merging
- [ ] Always suggest updating pull request branches
- [x] Allow auto-merge
- [x] Automatically delete head branches

#### Archives

- [ ] Include Git LFS objects in archives

#### Pushes

- [x] Limit how many branches and tags can be updated in a single push: 5


### Collaborators and teams

* Give the team owning the repository *Role: Admin*
* Give *everybody* team *Role: Triage*

### Branches

After importing code to the repository, add the following *Branch protection rules* (as always this is a guideline, defaults that should be used unless there is a reason to diverge):

#### Protect matching branches

1. Add a rule for the **main branch** without wildcards so merge queues can be enabled (for example `main` or `v0.x.x`):

   **NOTE:** This is only to enable the merge queue, all the real protection rules will be added afterwards via *Rulesets*. This is why all other protections are disabled here.

   - [ ] Require a pull request before merging
     - [ ] Require approvals: 1
     - [ ] Dismiss stale pull request approvals when new commits are pushed
     - [ ] Require review from Code Owners
     - [ ] Restrict who can dismiss pull request reviews
     - [ ] Allow specified actors to bypass required pull requests
     - [ ] Require approval of the most recent reviewable push
   - [ ] Require status checks to pass before merging
     - [ ] Require branches to be up to date before merging
     - **(add all the tests that should pass)**
   - [ ] Require conversation resolution before merging
   - [ ] Require signed commits
   - [ ] Require linear history
   - [x] Require merge queue:
     * Maximum pull requests to build: **5**
     * Minimum pull requests to merge: **2** (this should be the only change to defaults) or after **5** minutes
     * Maximum pull requests to merge: **5**
     - [x] Only merge non-failing pull requests
     * Consider check failed after **60**
   - [ ] Require deployments to succeed before merging
   - [ ] Lock branch
   - [ ] Do not allow bypassing the above settings
   - [ ] Restrict who can push to matching branches (this might be disabled while pushing the initial changes)
   - Rules applied to everyone including administrators
     - [ ] Allow force pushes
     - [ ] Allow deletions

### Rules

#### Rulesets

![Importing rulesets](https://github.com/frequenz-floss/frequenz-repo-config-python/assets/1031485/eb0ec2be-a28a-440f-a6ce-fb9d8d42a6cd)

Import the following rulesets:

* [Disable creation of non-release tags](https://github.com/frequenz-floss/frequenz-repo-config-python/files/13204838/Disable.creation.of.non-release.tags.json)
* [Disable creation of other branches](https://github.com/frequenz-floss/frequenz-repo-config-python/files/13204839/Disable.creation.of.other.branches.json)
* [Disallow removal and force-pushes of gh-pages](https://github.com/frequenz-floss/frequenz-repo-config-python/files/13204840/Disallow.removal.and.force-pushes.of.gh-pages.json)
* [Protect released tags](https://github.com/frequenz-floss/frequenz-repo-config-python/files/13204841/Protect.released.tags.json)
* [Protect version branches](https://github.com/frequenz-floss/frequenz-repo-config-python/files/13204842/Protect.version.branches.json)

**NOTE:** You might need to adapt the status checks to check for.

### Code security and analysis

* Enable *Dependabot version updates* if relevant

## Code

The basic code configuration should be generate using [repo-config](https://frequenz-floss.github.io/frequenz-repo-config-python/).
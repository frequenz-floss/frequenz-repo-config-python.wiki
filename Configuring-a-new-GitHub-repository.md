# Configuring a new GitHub repository

There is quite a bit of configuration that needs to be done when creating a new repository.

## Issues

* Review the list of labels and add `part:xxx` labels that make sense to the project. Make sure you update the following files with these labels:

  * `.github/ISSUE_TEMPLATE/bug.yml`
  * `.github/labeler.yml`
  * `.github/keylabeler.yml`

## Discussions

This depends on the repository, but in general we want this:

* Remove the *Show and tell* and *Poll* categories
* Rename the *Q&A* category to *Support* and change the emoji to :sos:

## Settings

### General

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

* Give the team owning the repository *Role: Admin*, after the configuration is done it is recommended to leave it at *Maintain*.
* Give *everybody* team *Role: Triage*

### Branches

After importing code to the repository, add *Branch protection rules* with the following options (as always this is a guideline, defaults that should be used unless there is a reason to diverge):

#### Protect matching branches

1. Add a rule for the **main branch** without wildcards so merge queues can be enabled (for example `main` or `v0.x.x`):

   - [x] Require a pull request before merging
     - [x] Require approvals: 1
     - [x] Dismiss stale pull request approvals when new commits are pushed
     - [x] Require review from Code Owners
     - [ ] Restrict who can dismiss pull request reviews
     - [ ] Allow specified actors to bypass required pull requests
     - [x] Require approval of the most recent reviewable push
   - [x] Require status checks to pass before merging
     - [ ] Require branches to be up to date before merging: add all the tests that should pass
   - [ ] Require conversation resolution before merging
   - [x] Require signed commits
   - [ ] Require linear history
   - [x] Require merge queue:
     * Maximum pull requests to build: **5**
     * Minimum pull requests to merge: **2** (this should be the only change to defaults) or after **5** minutes
     * Maximum pull requests to merge: **5**
     - [ ] Only merge non-failing pull requests
     * Consider check failed after **60**
   - [ ] Require deployments to succeed before merging
   - [ ] Lock branch
   - [ ] Do not allow bypassing the above settings
   - [x] Restrict who can push to matching branches (this might be disabled while pushing the initial changes)
     - [x] Restrict pushes that create matching branches
   - Rules applied to everyone including administrators
     - [ ] Allow force pushes
     - [ ] Allow deletions

2. Add a rule for the `gh-pages` branch with all checks disabled (all checkboxes unticked).  Pushes to this branch are done automatically.

3. Add a rule for the `*` wildcard to forbid creating or deleting branches accidentally (branches should be created only when new major versions are created).

   All restrictions should be disabled (checkboxes unticked) except for:

   - [x] Restrict who can push to matching branches (this might be disabled while pushing the initial changes)
     - [x] Restrict pushes that create matching branches

### Tags

* Add a *Protected tags rule for `*`

### Code security and analysis

* Enable *Dependabot version updates*
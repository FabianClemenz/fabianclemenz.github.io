+++
title = "Publishing to PyPI Without an API Token"
authors = ["Fabian Clemenz"]
description = "How to release a Python package from GitHub Actions with Trusted Publishing, uv and a manual approval, without storing a secret"
tags = ["python", "pypi", "github actions", "uv", "oidc", "security", "supply chain"]
categories = ["infrastructure", "security", "programming"]
slug = "pypi-trusted-publishing"
date = 2026-12-03T08:50:00+01:00
draft = false
+++
#### *or: The safest secret is the one you don't have*

If you just want the workflow - scroll to the [TL;DR](#tldr) section at the end of the article.

The classic way to publish a Python package from CI is an API token in the repository secrets. It works, but this token is valid until somebody revokes it, and whoever gets hold of it can publish a version of your package in your name. Everybody who updates afterwards installs it.

PyPI offers a better way called **Trusted Publishing**. We use it for [erdify](https://github.com/devsuit-berlin/erdify), and there is no PyPI secret left in the repository.

## How it works

GitHub can issue a short-lived, signed token to a running workflow, using OpenID Connect (OIDC). It states which repository, which workflow file and which environment it was issued for. PyPI checks the signature, compares these details with what you configured, and returns an upload token that is only valid for a short time.

So instead of "whoever knows this secret may publish", the rule becomes "this workflow in this repository may publish".

## Step 1: Configure PyPI

Open your project on PyPI and go to **Manage → Publishing**. Add a GitHub publisher with:

* the owner and the repository name
* the workflow file name, e.g. `publish.yml`
* the environment name, e.g. `pypi`

The environment is optional, but please set it. We need it in the next step. If your project doesn't exist on PyPI yet, you can add a *pending publisher* in your account settings instead.

## Step 2: Create the GitHub environment

In your repository, go to **Settings → Environments** and create `pypi`. Two settings are important here:

* **Required reviewers**: a person has to approve each deployment.
* **Deployment branches and tags**: only allow tags matching `v*`.

Now a workflow alone can't publish anything. Somebody has to look at it and click on approve.

## Step 3: The workflow

```yaml
name: Publish to PyPI

on:
  release:
    types: [published]

permissions:
  contents: read

jobs:
  publish:
    runs-on: ubuntu-latest
    environment: pypi
    permissions:
      id-token: write
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
      - uses: astral-sh/setup-uv@1db35dd8eee11c5894872e0b383ae6c406cf738d # v10.4.0
      - name: Set version from release tag
        run: uv version "${GITHUB_REF_NAME#v}"
      - run: uv build
      - run: uv publish --trusted-publishing always
```

The important line is `id-token: write`. Without it, GitHub doesn't issue the OIDC token. It's set on the job and not for the whole workflow, so other jobs don't get it.

As a bonus, the version comes from the release tag: `v1.2.3` becomes `1.2.3`. You can't forget to bump it in the `pyproject.toml` anymore.

## Step 4: Pin your actions

Look at the `uses:` lines above. They point to a commit hash, not to a tag like `@v7`. A tag can be moved to different code, a hash can't. In a workflow that is allowed to publish your package, this matters.

Nobody wants to update hashes by hand, so let Dependabot do it. It updates the hash and the version comment behind it:

```yaml
version: 2
updates:
  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "monthly"
```

## Separate building from publishing

In the workflow above, the build runs in the same job that is allowed to publish. For a small pure Python package, I think that's acceptable. As soon as your build installs a lot of third-party code, it isn't. A compromised build dependency could use the job's permissions to publish something on its own.

[erdify-studio](/posts/erdify-studio/) has a JavaScript frontend with all the npm packages that come with it. So there, the work is split:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      # checkout, npm ci, npm run build, uv build
      - uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
        with:
          name: dist
          path: dist/

  publish:
    needs: [build]
    runs-on: ubuntu-latest
    environment: pypi
    permissions:
      id-token: write
    steps:
      - uses: actions/download-artifact@9000827ccba6bdab643e8b6fd33ac0654aef8333 # v8.0.2
        with:
          name: dist
          path: dist/
      - uses: astral-sh/setup-uv@1db35dd8eee11c5894872e0b383ae6c406cf738d # v10.4.0
      - run: uv publish --trusted-publishing always
```

The build job runs all the foreign code, but can't publish. The publish job can, but only uploads finished files.

## Test it first

A version number on PyPI can only be used once, even if you delete the release. So try the whole path on [TestPyPI](https://test.pypi.org/) first. It needs its own publisher and its own environment, and a different URL in the last step:

```bash
uv publish --trusted-publishing always --publish-url https://test.pypi.org/legacy/
```

## Don't forget the old token

If you are switching from an API token, delete it. Remove it from the GitHub secrets **and** revoke it on PyPI. As long as it exists, you have gained nothing.

## What it doesn't solve

Trusted Publishing protects the way to PyPI, not your code. If somebody can merge into your main branch and approve the release, they can still publish. So protect your branches and tags, and use two-factor authentication.

## TL;DR

1. On PyPI, add a publisher with the repository, `publish.yml` and the environment `pypi`.
2. On GitHub, create the environment `pypi` with required reviewers and only allow `v*` tags.
3. Give the publishing job `id-token: write` and run `uv publish --trusted-publishing always`.
4. Pin your actions to commit hashes and let Dependabot update them.
5. Build in a separate job if your build runs a lot of third-party code.
6. Delete the old API token.

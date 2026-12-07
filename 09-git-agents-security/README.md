# Git Security Agents: Securing a GitHub Repo

## Session Overview

This live session takes a small, deliberately insecure Flask app and fixes it with free GitHub security features, one problem at a time. Each demo starts with the problem, then shows the feature that catches it. The demo is instructor-led, so there's no need to follow along during the session.

You will learn how to:
- Stop secrets from being pushed with secret scanning and push protection
- Find and fix vulnerable packages with Dependabot alerts and security updates
- Find vulnerabilities in your own code with CodeQL code scanning
- Stop direct pushes to `main` with a branch ruleset

By the end of the session, you should be able to:
- Turn on GitHub's free security features for your own repo
- Read a Dependabot alert and decide whether to merge its pull request
- Trace a CodeQL alert from user input to the vulnerable line
- Explain why a leaked secret must be revoked, not just deleted from the code

## Prerequisites

- A GitHub account
- Basic Git: commit, push and pull request
- Python 3, only if you want to run the demo app yourself

## Setup

To recreate the demo in your own account after the session:

1. On GitHub, create a new **public** repo and select **Add a README file**. Several of these features are paid add-ons on private repos.
2. Clone it, copy in `app.py` and `requirements.txt`, then commit and push.
3. In **Settings → Advanced Security**, turn on:
   - Dependabot alerts and Dependabot security updates
   - Secret scanning and push protection
   - CodeQL analysis: **Set up → Default → Enable CodeQL**
4. Wait a few minutes. A Dependabot pull request for `requests` appears in the **Pull requests** tab, and the SQL injection alert appears under **Security → Code scanning**.

> **Warning:** the demo app is insecure on purpose. Run it only on your own machine, and don't deploy it or copy its code into a real project.

## What Each Feature Catches

| Feature | What it catches in the demo | Where to find it |
|---|---|---|
| Push protection | A personal access token in a commit | The error message from `git push` |
| Dependabot | `requests==2.19.0`, an outdated package with known vulnerabilities | **Security → Dependabot**, and its pull request |
| CodeQL | A SQL injection in `app.py` | **Security → Code scanning** |
| Rulesets | A direct push to `main` | The error message from `git push` |

## Session Files

- Demo repo: [theStanz42/09-git-security-agents-demo](https://github.com/theStanz42/09-git-security-agents-demo)
- Demo app files (`app.py`, `requirements.txt`) will be added to this folder after the session

# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## How to work

1. first create a working Git branch
2. understand what you want to do. Repeat the questions to get a deeper understanding. Do not update the code at this time. 1.
3. update the code when we ask you to write it
4. please repeat the question and update the code until we are satisfied
5. when we ask you to commit, commit your changes to Git

## Project Overview

This is a CloudFormation/SAM template for setting up AWS infrastructure to enable GitHub Actions deployments. It creates the necessary OIDC provider, IAM roles, and S3 bucket for secure CI/CD operations.

## Architecture

The template creates:
- **OIDC Provider** (`OidcProviderGitHub`): Enables GitHub Actions to assume AWS roles without storing credentials
- **IAM Role** (`RoleGithubActionsAdministrator`): Administrator role that GitHub Actions can assume via OIDC
- **S3 Bucket** (`BucketTerraformStates`): Storage for Terraform state files and deployment artifacts

The trust relationship is configured to allow only specific GitHub repositories (based on the `PrefixGitHubRepository` parameter) to assume the role.

## Common Commands

### Setup and Configuration
Before deploying, you must edit the Makefile:
- Set `stack_name` (line 3): CloudFormation stack name
- Set `github_organization_name` (line 4): GitHub organization/user prefix

### Deployment
```bash
make deploy
```
Deploys the CloudFormation stack using SAM CLI with the configured parameters.

### Resource Information
```bash
make describe
```
Retrieves and displays the outputs (S3 bucket name and IAM role ARN) needed for configuring GitHub Actions.

## Prerequisites

- AWS CLI configured with appropriate permissions
- SAM CLI installed
- CloudFormation deployment permissions in target AWS account


# ECR Image Scan Github Action

Scan an image uploaded to ECR and fail if vulnerabilities are found.

> **Fork notice:** This is a `Tasktop-Cloud-PVS` fork of [alexjurkiewicz/ecr-scan-image](https://github.com/alexjurkiewicz/ecr-scan-image), pinned to the `v1.7.1` tree, with upstream commit [`e9f927f`](https://github.com/alexjurkiewicz/ecr-scan-image/commit/e9f927f7a62f613c9258d528a7e7564668caaffa) backported to fix intermittent `Unhandled scan status "PENDING"` failures (ROOT-3072). We did not take upstream v2.0.0/v3.0.0, which drop support for ECR basic scanning.

## Quick Start

```yaml
      - name: Scan Docker image
        id: docker-scan
        uses: Tasktop-Cloud-PVS/ecr-scan-image@<commit-sha>
        with:
          repository: myorg/myimage
          tag: v1.2.3
          fail_threshold: high
```

## Inputs

| Input  | Required? | Description |
| ------ | --------- | ----------- |
| repository | :white_check_mark:  | ECR repository, eg myorg/myimage |
| tag    | :white_check_mark: | Image tag to scan |
| fail_threshold | | Fail if any vulnerabilities equal to or over this severity level are detected. Valid values: critical, high, medium, low, informational. Default value is high. |
| ignore_list | | List of CVE IDs to ignore.<br/>:warning: **Note**: The `ignore_list` can either be a multi-line string (like the example below) or a list (separated using commas or spaces) containing CVE IDs to be ignored. |

## Outputs

| Output | Description |
| ------ | ----------- |
| total | Total number of vulnerabilities detected. |
| critical | Number of critical vulnerabilities detected. |
| high | Number of high vulnerabilities detected. |
| medium | Number of medium vulnerabilities detected. |
| low | Number of low vulnerabilities detected. |
| informational | Number of informational vulnerabilities detected. |
| unknown | Number of unknown vulnerabilities detected. |

## Required ECR permissions

To use this GitHub action in your workflow, your ECR role/user will need to have the following permissions:
- `ecr:DescribeImageScanFindings`
- `ecr:StartImageScan` (unless [**scan on push**](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-scanning.html#scanning-repository) is enabled)

## Development

This action is implemented as a Docker rather than a Javascript action because [that would require committing node_modules to the repository](https://help.github.com/en/actions/building-actions/creating-a-javascript-action#commit-tag-and-push-your-action-to-github).

You can test the action by running it locally like so:

```sh
docker build -t ecr-scan-image:dev .
docker run -t \
  -e INPUT_REPOSITORY=myorg/myapp \
  -e INPUT_TAG=test-tag \
  -e INPUT_FAIL_THRESHOLD=critical \
  -e AWS_ACCESS_KEY_ID=xxx \
  -e AWS_SECRET_ACCESS_KEY=xxx \
  -e AWS_REGION=xxx \
  ecr-scan-image:dev
```

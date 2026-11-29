# AWSBatch-MapReduce

A 2022 demo of a map-reduce pipeline on AWS Batch. A setup job lists the input Parquet
files and submits an array map job, one child per file, and a reduce job that depends
on it. Each map child renders its file to a PNG with Datashader, and the reduce job
stitches the PNGs into a video. The infrastructure is defined with Pulumi in C#.

![The map-reduce demo](diagrams/map_reduce_demo.png)

## Layout

| Path | What it is |
|---|---|
| `infra/` | Pulumi program: the S3 bucket, the IAM roles, the EC2 compute environment and the job queue |
| `src/awsbatch-mapreduce/` | The setup job (C#), image tag `setup` from `Dockerfile` |
| `src/awsbatch-map/` | The map job (Python, Datashader), image tag `map` from `Python.Dockerfile` |
| `Reduce.ps1` | The reduce job: downloads the images from S3 and builds `output.mp4` with ffmpeg; image tag `reduce` from `Powershell.Dockerfile` |
| `BuildAndDeploy.ps1` | Runs `pulumi up`, then builds and pushes the three images to ECR |
| `diagrams/` | Excalidraw sources and PNGs of AWS Batch and of this demo |

![How AWS Batch runs jobs](diagrams/batch_explained.png)

## Deploy

Needs Pulumi, Docker, the AWS CLI and PowerShell, with an AWS profile for the target
account. Resources are created in `eu-west-1`.

```powershell
./BuildAndDeploy.ps1 -accountID <account id> -awsProfile <profile>
```

`-SkipPulumi` and `-SkipBuild` skip either half. Run `pulumi destroy` in `infra/`
when you are done: the compute environment and the bucket cost money while they exist.

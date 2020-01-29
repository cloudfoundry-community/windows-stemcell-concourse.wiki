# Adding the pipeline to Concourse

  You'll need 2 files from this repo, `pipeline.yml` and `vars-min.yml`.

  1. The `vars-min.yml` file will feed values to the pipeline. This yml is a minimum to get started, read below for additional values.

  1. Using the [fly cli](https://concourse-ci.org/fly.html), [login](https://concourse-ci.org/fly.html#fly-login) to concourse, and [set](https://concourse-ci.org/setting-pipelines.html#fly-set-pipeline) the pipeline with variables filled.

#### Powershell Set Pipeline

 ```powershell
  fly -t <MY-TARGET> set-pipeline `
   --pipeline create-windows-stemcell `
   --config .\pipeline.yml `
   --load-vars-from .\vars-min.yml
 ```

#### Bash Set Pipeline

 ```bash
 fly -t <MY-TARGET> set-pipeline \
   --pipeline create-windows-stemcell \
   --config ./pipeline.yml \
   --load-vars-from ./vars-min.yml
 ```
# Running in an offline environment

The pipeline assumes your Concourse workers have access to the internet. If thats not the case, you can download the needed assets to a local S3 compatible bucket can adjust the pipeline to retrieve from there. You'll need to made the following available:

- LGPO
- Stembuild
- A clone of this repo

Additionally you'll need to add the docker images to a local repository and adjust the pipeline to retrieve the local image. The needed images are:

- cfcommunity/windows-stemcell-concourse
- pivotalservices/concourse-curl-resource
There is a sepreate branch named "air-gapped", that holds example pipeline and vars for creating stemcells in an environment where the Concourse workers have no direct internet access.

To test the pipeline, the following tools & systems where used:

- GitLab: to hold a clone of this repo
- Minio: as an S3 compatible blob store
- Harbor: as a container image repository

Alternatly you could use any S3 compatible storage, any Git based code repository, and any Docker image registry. The action below would be the same, just with different URLs.

## Get Started

1. In Minio, created a bucket "windows-stemcell-assets"
1. In Minio, created a bucket "windows-stemcell"
1. Download latest versions of assets:

    - [Stembuild](https://github.com/cloudfoundry-incubator/stembuild/releases)
    - [VMWare Tools](https://packages.vmware.com/tools/releases/latest/windows/x64/)*
    - [LGPO](https://download.microsoft.com/download/8/5/C/85C25433-A1B0-4FFA-9429-7E023E7DA8D8/LGPO.zip)
    - [Windows Update Module](http://gallery.technet.microsoft.com/scriptcenter/2d191bcd-3308-4edd-9de2-88dff796b0bc/file/41459/25/PSWindowsUpdate.zip)

    *Note the version of vmware tools needs to be compatible with the version of your vSphere ESXi hosts. [Here](https://packages.vmware.com/tools/versions) is a chart to match them up.

1. Copy all assets to the windows-stemcell-assets bucket.
1. Mark the assets bucket public `mc policy set public myminio/windows-stemcell-assets`. More on that [here](https://docs.min.io/docs/minio-client-complete-guide.html#policy).

    With the bucket set to public, each asset can assume an address of `http://minio.my-domain.local:9000/windows-stemcell-assets/<ASSET_FILE_NAME>`. The reason to set the bucket public is because of URL lengths. There is a limit in the autounattend of 250 chars. The only way to get a short URL in Minio is by sharing the bucket.

1. In Gitlab import this project by its clone URL. More about importing [here](https://docs.gitlab.com/ee/user/project/import/repo_by_url.html).

    If your Gitlab has access to GitHub, you can [keep a fork of this repo up to date with origin](https://about.gitlab.com/blog/2016/12/01/how-to-keep-your-fork-up-to-date-with-its-origin/). Otherwise you'll need to periodically update the Gitlab project to get the latest from upsteam master.

1. Create a folder in the vCenter datastore named "Win-Stemcell-ISO"
1. Upload the Windows Server ISO to that datastore folder
1. Get the Docker images of:

    - [windows-stemcell-concourse](cfcommunity/windows-stemcell-concourse)
    - [curl-resource](pivotalservices/concourse-curl-resource)

1. Add the images to your container repository (like Harbor or JFrog)
1. Update all values in vars-min.yml to reflect the addresses of all the copying you just did
1. Using the pipeline.yml and vars-min.yml from the air-gapped branch of this project, create the pipeline in Concourse

    ```bash
    fly -t con set-pipeline --non-interactive \
     --pipeline windows-stemcell-concourse-offline \
     --config ./pipeline.yml \
     --load-vars-from ./vars-min.yml
    ```

1. Unpause the pipeline and start the task `create-base`
1. Grab some popcorn and watch the magic happen

### Windows Updates

In a typical Enterprise it is common to have a windows update server within the domain and restrict all users to not use the public update.microsoft.com location. To achieve such an environment you need to have Windows Server Update Services [(WSUS)](https://docs.microsoft.com/en-us/windows-server/administration/windows-server-update-services/get-started/windows-server-update-services-wsus) running on an Active Directory managed domain. Currently this is beyond the scope of this project but we want to give you as much help as possible. The goal would be to modify the base stemcell operating system to not use microsoft URL's, but instead use some other URL. Everything else should stay totally in-tact and follow standard operating. So assuming you are on a domain that has WSUS running and you know the FQDN:PortNumber to the server, you coud then...

- Log in to the base stemcell VM using vSphere remote console
- Bring [this](https://gallery.technet.microsoft.com/scriptcenter/Set-ClientWSUSSetting-2e84b805) powershell module onto the VM
- Move the module to the correct location `PS c:\> cp ./Set-ClientWSUSSetting.ps1 C:/Windows/System32/WindowsPowerShell/v1.0/Modules/Set-ClientWSUSSetting.ps1`
- Run the module to set client WSUS settings `Set-ClientWSUSSetting -UpdateServer "http://<YOUR_WSUS_SERVER>" -UseWSUSServer Enable -AllowAutomaticUpdates Enable -DetectionFrequency 4 -Options DownloadAndInstall`
- Each time you create a new base stemcell VM you would need to do this
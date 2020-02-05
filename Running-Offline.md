There is a sepreate branch named "air-gapped", that holds example pipeline and vars for creating stemcells in an environment where the Concourse workers have no direct internet access.

To test running the pipeline offline, the following tools & systems where used:

- GitLab: to hold a clone of this branch
- Minio: as an S3 compatible blob store
- Harbor: as a container image repository

### Windows Updates

In a typical Enterprise it is common to have a windows update server within the domain, and restrict all users to not use the public update.microsoft.com location. To achieve such an environment you need to have [Windows Server Update Services (WSUS)](https://docs.microsoft.com/en-us/windows-server/administration/windows-server-update-services/get-started/windows-server-update-services-wsus) running on an Active Directory managed domain. Currently this is beyond the scope of this project but we want to give you as much help as possible. The goal would be to modify the base stemcell operating system to not use microsoft URL's, but instead use some other URL. Everything else should stay totally in-tact and follow standard operating. So assuming you are on a domain that has WSUS running and you know the FQDN:PortNumber to the server, you coud then...

- Log in to the base stemcell VM using vSphere remote console
- Bring [this](https://gallery.technet.microsoft.com/scriptcenter/Set-ClientWSUSSetting-2e84b805) powershell module onto the VM
- Move the module to the correct location `PS c:\> cp ./Set-ClientWSUSSetting.ps1 C:/Windows/System32/WindowsPowerShell/v1.0/Modules/Set-ClientWSUSSetting.ps1`
- Run the module to set client WSUS settings `Set-ClientWSUSSetting -UpdateServer "http://<YOUR_WSUS_SERVER>" -UseWSUSServer Enable -AllowAutomaticUpdates Enable -DetectionFrequency 4 -Options DownloadAndInstall`

## Get Started

1. In Minio, created a bucket "windows-stemcell-assets"
1. In Minio, created a bucket "windows-stemcell"
1. Download latest versions of assets:

- [Stembuild](https://github.com/cloudfoundry-incubator/stembuild/releases)
- [VMWare Tools](https://packages.vmware.com/tools/releases/latest/windows/x64/)
- [LGPO](https://download.microsoft.com/download/8/5/C/85C25433-A1B0-4FFA-9429-7E023E7DA8D8/LGPO.zip)
- [Windows Update Module](http://gallery.technet.microsoft.com/scriptcenter/2d191bcd-3308-4edd-9de2-88dff796b0bc/file/41459/25/PSWindowsUpdate.zip)

1. Copy all assets to the windows-stemcell-assets bucket
1. Mark the assets bucket public `mc policy set public stupidapplications/windows-stemcell-assets`
1. Build the sharing address as `http://minio.stupidapplications.local:9000/windows-stemcell-assets/VMware-tools-11.0.5-15389592-x86_64.exe`
1. In Gitlab import this project by its clone URL, [read to lean more about importing](https://docs.gitlab.com/ee/user/project/import/repo_by_url.html)
  *If your Gitlab has access to GitHub, you can [keep a fork of this repo up to date with origin](https://about.gitlab.com/blog/2016/12/01/how-to-keep-your-fork-up-to-date-with-its-origin/). Otherwise you'll need to manually update the Gitlab project to get the latest from upsteam master.
1. Create a folder on the vCenter datastore named "Win-Stemcell-ISO"
1. Upload the Windows Server ISO to that datastore folder
1. Get the Docker images of:

  - [windows-stemcell-concourse](cfcommunity/windows-stemcell-concourse)
	- [curl-resource](pivotalservices/concourse-curl-resource)

1. Add the images to your container repository (like Harbor or Artifactory)
1. Update all values in vars-min.yml to reflect the addresses of all the coping you just did
1. Using the pipeline.yml and vars-min.yml from the air-gapped branch of this project, create the pipeline in Concourse

  ```powershell
    fly -t con set-pipeline --non-interactive `
  --pipeline windows-stemcell-concourse `
  --config ./pipeline.yml `
  --load-vars-from ./vars-min.yml
  ```

1. Unpause the pipeline and start the task `create-base`
1. Grab some popcorn and watch the magic happen

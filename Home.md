## How do I solve folder `/data` permission issue on Windows 10 (NTFS)
* Use WSL 2
* Install Ubuntu-20.4 from Windows store
* set ubuntu as default wsl distro instead of `docker-desktop`
* enter wsl enviroment and add `[automount]`content into `/etc/wsl.conf`

  * automount content:
    * the `uid` and `gid` is must have!
    ```
    [automount]
    enabled = true
    options = "metadata,umask=22,fmask=11,uid=1001,gid=0"
    mountFsTab = false
    
    ```
* Integrate docker with ubuntu distro
* start docker compose inside wsl (must inside wsl)


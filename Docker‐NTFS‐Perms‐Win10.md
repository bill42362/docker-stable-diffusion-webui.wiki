# How to Resolve Permission Issues with the `/data` Folder in a Docker Container on Windows 10 (NTFS)

When running Docker on Windows 10 and mounting an NTFS folder (e.g., `C:\data`) into a container, you may encounter permission issues, such as being unable to use `chown` to modify ownership or facing incorrect permissions. This stems from the incompatibility between NTFS’s permission model and Linux. The following steps demonstrate how to resolve this issue using WSL 2 and an Ubuntu distribution.

---

## Step 1: Use WSL 2
Ensure your system supports and has WSL 2 enabled, as it forms the foundation for running Docker and an independent Linux environment.

1. **Check System Requirements**  
   - Windows 10 version 2004 or higher (Build 19041+).
   - Enable virtualization (VT-x or AMD-V) in the BIOS. Verify this in "Task Manager > Performance" where "Virtualization" should show "Enabled."

2. **Enable WSL 2**  
   - Open PowerShell as an administrator and run:
     ```powershell
     dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
     dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
     ```
   - Restart your computer.

3. **Set WSL 2 as the Default Version**  
   ```powershell
   wsl --set-default-version 2
   ```

---

## Step 2: Install Ubuntu 20.04 from the Microsoft Store
Install an independent WSL distribution to gain better control over the environment, rather than relying on Docker Desktop’s built-in WSL.

1. **Download Ubuntu 20.04**  
   - Open the Microsoft Store, search for "Ubuntu 20.04 LTS," and click "Install."

2. **Initialize Ubuntu**  
   - After installation, launch "Ubuntu-20.04" from the Start menu.
   - Set up a username and password, e.g.:
     - Username: `myuser`
     - Password: Set as desired.
   - Once complete, you’ll enter Ubuntu’s Bash terminal.

---

## Step 3: Set Ubuntu as the Default WSL Distribution
Change the default distribution from `docker-desktop` to `Ubuntu-20.04`, ensuring that running `wsl` launches Ubuntu.

1. **Check Current Distributions**  
   In PowerShell, run:
   ```powershell
   wsl -l -v
   ```
   Example output:
   ```
     NAME                   STATE           VERSION
   * docker-desktop         Running         2
     Ubuntu-20.04           Stopped         2
   ```

2. **Set Ubuntu as Default**  
   ```powershell
   wsl --set-default Ubuntu-20.04
   ```
   Verify again:
   ```powershell
   wsl -l -v
   ```
   Ensure the asterisk `*` appears next to `Ubuntu-20.04`.

---

## Step 4: Enter the WSL Environment and Configure `/etc/wsl.conf`
Configure `/etc/wsl.conf` in Ubuntu to enable NTFS metadata support and specify the User ID (UID) and Group ID (GID).

1. **Enter the Ubuntu Environment**  
   In PowerShell:
   ```powershell
   wsl
   ```
   Or launch the Ubuntu terminal directly.

2. **Edit `/etc/wsl.conf`**  
   - Use `nano` to edit the file:
     ```
     sudo nano /etc/wsl.conf
     ```
   - Add the following content:
     ```
     [automount]
     enabled = true
     options = "metadata,umask=22,fmask=11,uid=1001,gid=0"
     mountFsTab = false
     ```
   - Save and exit (Ctrl+O, Enter, Ctrl+X).

3. **Configuration Details**  
   - `enabled = true`: Enables automatic mounting of Windows drives.
   - `options`:
     - `metadata`: Enables Linux permission metadata on NTFS, allowing `chown` and `chmod` to work.
     - `umask=22`: Sets default permissions (644 for files, 755 for directories).
     - `fmask=11`: Applies a permission mask for files, ensuring consistency.
     - `uid=1001`: Specifies the owner as UID 1001 (must match your WSL user’s UID; check with `id`).
     - `gid=0`: Sets the group to GID 0 (typically the `root` group).
   - `mountFsTab = false`: Disables use of `/etc/fstab`, retaining WSL’s default mounting behavior.

4. **Apply the Configuration**  
   - Restart WSL:
     ```powershell
     wsl --shutdown
     ```
   - Re-enter Ubuntu:
     ```powershell
     wsl
     ```

5. **Verify the Configuration**  
   - Check mount options:
     ```
     mount | grep /mnt/c
     ```
     Look for `metadata` and the specified `uid`/`gid`, e.g.:
     ```
     drvfs on /mnt/c type 9p (rw,dirsync,metadata,umask=22,fmask=11,uid=1001,gid=0)
     ```

---

## Step 5: Integrate Docker Desktop with the Ubuntu Distribution
Configure Docker Desktop to use Ubuntu as its WSL backend instead of the built-in `docker-desktop`.

1. **Open Docker Desktop Settings**  
   - Launch Docker Desktop, click the tray icon, and select "Settings."

2. **Enable WSL 2 Integration**  
   - In the "General" tab, ensure "Use the WSL 2 based engine" is checked.
   - Under "Resources > WSL Integration":
     - Check "Enable integration with my default WSL distro."
     - Check `Ubuntu-20.04` in the list below.
     - Click "Apply & Restart."

3. **Verify Docker CLI**  
   - In the Ubuntu terminal, run:
     ```
     docker --version
     ```
     Should display the version, e.g., `Docker version 27.0.3`.
   - Test a container:
     ```
     docker run hello-world
     ```

---

## Step 6: Start Docker Compose Inside WSL
Run Docker Compose within the Ubuntu WSL environment, not in Windows or Docker Desktop’s built-in WSL.

1. **Install Docker Compose (if not installed)**  
   - Update the package list:
     ```
     sudo apt update
     ```
   - Install Docker Compose:
     ```
     sudo apt install docker-compose
     ```

2. **Navigate to the Project Folder and Start**  
   - Assuming your `docker-compose.yml` is in `/mnt/c/path/to/project`, run:
     ```
     cd /mnt/c/path/to/project
     docker-compose up
     ```
   - Ensure the mounted `/data` folder (e.g., `C:\data`) is on NTFS and has permissions mapped via the `[automount]` settings.

3. **Check Permissions**  
   - Verify the ownership of `/data` in the container:
     ```
     docker-compose exec <service_name> ls -l /data
     ```
   - If it shows `uid=1001` and `gid=0`, the issue is resolved.

---

## Notes
- **Importance of UID and GID**  
  You must specify the correct `uid` and `gid` in `/etc/wsl.conf`, or the container’s permissions may not match expectations. Check your UID:
  ```
  id -u
  ```
  For example, if it outputs `1001`, use `uid=1001`.

- **Why Run Compose in WSL?**  
  Running `docker-compose` in the WSL environment ensures it uses Ubuntu’s configuration, applying `/etc/wsl.conf` settings directly and avoiding Windows-side permission interference.

- **Long-Term Storage and Access**  
  The `/mnt/c` folder on NTFS (e.g., `C:\data`) can be accessed directly in Windows File Explorer while maintaining Linux permissions in the container.

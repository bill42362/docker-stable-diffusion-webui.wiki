# 如何在 Windows 10 上解決 Docker 容器中 NTFS 資料夾 `/data` 的權限問題

在 Windows 10 上運行 Docker 時，若將 NTFS 檔案系統的資料夾（例如 `C:\data`）掛載到容器中，可能會遇到權限問題，例如無法使用 `chown` 修改擁有者或權限不正確。這是因為 NTFS 的權限模型與 Linux 不完全相容。以下步驟展示如何透過 WSL 2 和 Ubuntu 發行版解決這個問題。

---

## 步驟 1：使用 WSL 2
確保你的系統支援並啟用 WSL 2，這是運行 Docker 和獨立 Linux 環境的基礎。

1. **檢查系統要求**  
   - Windows 10 版本 2004 或更高（Build 19041+）。
   - 在 BIOS 中啟用虛擬化（VT-x 或 AMD-V），可在「工作管理員 > 效能」確認「虛擬化」為「已啟用」。

2. **啟用 WSL 2**  
   - 以管理員身份打開 PowerShell，執行：
     ```powershell
     dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
     dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
     ```
   - 重啟電腦。

3. **設置 WSL 2 為預設版本**  
   ```powershell
   wsl --set-default-version 2
   ```

---

## 步驟 2：從 Microsoft Store 安裝 Ubuntu 20.04
安裝一個獨立的 WSL 發行版，以便更好地控制環境，而不是依賴 Docker Desktop 的內建 WSL。

1. **下載 Ubuntu 20.04**  
   - 打開 Microsoft Store，搜尋「Ubuntu 20.04 LTS」，點擊「安裝」。

2. **初始化 Ubuntu**  
   - 安裝完成後，從開始菜單啟動「Ubuntu-20.04」。
   - 系統會提示設置使用者名稱和密碼，例如：
     - 使用者名稱：`myuser`
     - 密碼：自行設定。
   - 完成後，你會進入 Ubuntu 的 Bash 終端機。

---

## 步驟 3：將 Ubuntu 設為預設 WSL 發行版
將預設發行版從 `docker-desktop` 更改為 `Ubuntu-20.04`，確保直接執行 `wsl` 時進入 Ubuntu。

1. **檢查當前發行版**  
   在 PowerShell 中執行：
   ```powershell
   wsl -l -v
   ```
   輸出示例：
   ```
     NAME                   STATE           VERSION
   * docker-desktop         Running         2
     Ubuntu-20.04           Stopped         2
   ```

2. **設置 Ubuntu 為預設**  
   ```powershell
   wsl --set-default Ubuntu-20.04
   ```
   再次檢查：
   ```powershell
   wsl -l -v
   ```
   確認星號 `*` 出現在 `Ubuntu-20.04` 上。

---

## 步驟 4：進入 WSL 環境並配置 `/etc/wsl.conf`
在 Ubuntu 中設置 `/etc/wsl.conf`，啟用 NTFS 的元資料支援，並指定使用者 ID (UID) 和群組 ID (GID)。

1. **進入 Ubuntu 環境**  
   在 PowerShell 中：
   ```powershell
   wsl
   ```
   或直接啟動 Ubuntu 終端機。

2. **編輯 `/etc/wsl.conf`**  
   - 使用 `nano` 編輯文件：
     ```
     sudo nano /etc/wsl.conf
     ```
   - 輸入以下內容：
     ```
     [automount]
     enabled = true
     options = "metadata,umask=22,fmask=11,uid=1001,gid=0"
     mountFsTab = false
     ```
   - 保存並退出（Ctrl+O，Enter，Ctrl+X）。

3. **配置說明**  
   - `enabled = true`：啟用自動掛載 Windows 磁碟。
   - `options`：
     - `metadata`：啟用 NTFS 的 Linux 權限元資料支援，讓 `chown` 和 `chmod` 生效。
     - `umask=22`：設置預設檔案權限（新檔案為 644，資料夾為 755）。
     - `fmask=11`：設置檔案的權限遮罩，確保一致性。
     - `uid=1001`：指定掛載檔案的擁有者為 UID 1001（必須是你 WSL 使用者的 UID，可用 `id` 檢查）。
     - `gid=0`：指定群組為 GID 0（通常為 `root` 群組）。
   - `mountFsTab = false`：不使用 `/etc/fstab`，保持 WSL 預設掛載。

4. **應用配置**  
   - 重啟 WSL：
     ```powershell
     wsl --shutdown
     ```
   - 重新進入 Ubuntu：
     ```powershell
     wsl
     ```

5. **驗證生效**  
   - 檢查掛載選項：
     ```
     mount | grep /mnt/c
     ```
     應包含 `metadata` 和指定的 `uid`、`gid`，例如：
     ```
     drvfs on /mnt/c type 9p (rw,dirsync,metadata,umask=22,fmask=11,uid=1001,gid=0)
     ```

---

## 步驟 5：將 Docker Desktop 與 Ubuntu 發行版整合
配置 Docker Desktop，讓它使用 Ubuntu 作為 WSL 後端，而不是內建的 `docker-desktop`。

1. **打開 Docker Desktop 設置**  
   - 啟動 Docker Desktop，點擊托盤圖標，選擇「Settings」。

2. **啟用 WSL 2 整合**  
   - 在「General」標籤，確認勾選「Use the WSL 2 based engine」。
   - 在「Resources > WSL Integration」：
     - 勾選「Enable integration with my default WSL distro」。
     - 在下方列表中勾選 `Ubuntu-20.04`。
     - 點擊「Apply & Restart」。

3. **驗證 Docker CLI**  
   - 在 Ubuntu 終端機中執行：
     ```
     docker --version
     ```
     應顯示版本，例如 `Docker version 27.0.3`。
   - 測試運行容器：
     ```
     docker run hello-world
     ```

---

## 步驟 6：在 WSL 中啟動 Docker Compose
確保在 Ubuntu 的 WSL 環境中運行 Docker Compose，而不是在 Windows 或 Docker Desktop 的內建 WSL 中。

1. **安裝 Docker Compose（若未安裝）**  
   - 更新套件庫：
     ```
     sudo apt update
     ```
   - 安裝 Docker Compose：
     ```
     sudo apt install docker-compose
     ```

2. **進入資料夾並啟動**  
   - 假設你的 `docker-compose.yml` 在 `/mnt/c/path/to/project`，執行：
     ```
     cd /mnt/c/path/to/project
     docker-compose up
     ```
   - 確保掛載的 `/data` 資料夾（如 `C:\data`）已在 NTFS 上，並透過 `[automount]` 配置正確映射權限。

3. **檢查權限**  
   - 在容器中驗證 `/data` 的擁有者，例如：
     ```
     docker-compose exec <服務名稱> ls -l /data
     ```
   - 若顯示為 `uid=1001` 和 `gid=0`，則問題解決。

---

## 注意事項
- **UID 和 GID 的重要性**  
  必須在 `/etc/wsl.conf` 中指定正確的 `uid` 和 `gid`，否則容器內的權限可能與預期不符。檢查你的 UID：
  ```
  id -u
  ```
  例如，若輸出為 `1001`，則使用 `uid=1001`。

- **為何在 WSL 中啟動 Compose**  
  在 WSL 環境中運行 `docker-compose` 確保它使用 Ubuntu 的配置，直接應用 `/etc/wsl.conf` 的設定，避免 Windows 端的權限干擾。

- **長期儲存與存取**  
  NTFS 上的 `/mnt/c` 資料夾可在 Windows 檔案總管中直接存取（例如 `C:\data`），同時在容器內保持 Linux 權限。

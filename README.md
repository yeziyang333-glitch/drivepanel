# 行車面板 DrivePanel

給機車族用的 Android 行車面板：一鍵開地圖／神盾測速、控制 YouTube Music、同步歌詞與浮動歌詞、天氣與降雨提醒。

## 下載

兩個版本可以同時安裝，功能相同，差別只在要不要當手機桌面：

- **DrivePanel（Panel 版，3.3.4）**：一般 App，不當桌面。[DrivePanel-latest.apk](https://raw.githubusercontent.com/yeziyang333-glitch/drivepanel/main/apk/DrivePanel-latest.apk)
- **DrivePanelLauncher（Launcher 版，3.3.4）**：多了騎車模式（當桌面）、快速設定開關、藍牙耳機自動切換。[DrivePanelLauncher-latest.apk](https://raw.githubusercontent.com/yeziyang333-glitch/drivepanel/main/apk/DrivePanelLauncher-latest.apk)
- 歷史版本：`apk/` 資料夾

每次打開 App 都會自動檢查更新（也可以到 設定 → 關於 → 檢查更新）。

## 更新紀錄

### 3.3.4
- 測試版本：功能與 3.3.3 相同

### 3.3.3
- 補上 UPDATE_PACKAGES_WITHOUT_USER_ACTION 權限，讓 App 自己更新時可以免確認

### 3.3.2
- 檢查更新改用 GitHub API，不再受 5 分鐘快取影響

### 3.3.1
- 測試版本：功能與 3.3 相同，測試 App 自己安裝更新

### 3.3
- 更新改由 App 透過系統安裝 API 自己安裝，之後的更新有機會免確認

### 3.2.4
- 測試版本：功能與 3.2.3 相同

### 3.2.3
- 修正 Launcher 版「LAUNCHER」標籤被擠成兩行，改放在日期上方

### 3.2.2
- 更新視窗與設定頁標示是哪個 App；Launcher 版主頁多「LAUNCHER」標籤

### 3.2.1
- 測試版本：功能與 3.2 相同，用來測試打開 App 時的自動更新提示

### 3.2
- 每次打開 App 就自動檢查更新，有新版本直接詢問是否立即更新

### 3.1
- 分成兩個 App：DrivePanel（Panel 版，不當桌面）與 DrivePanelLauncher（Launcher 版，有騎車模式）
- 原本的「行車面板」更新後就是 DrivePanel，不再當桌面；要騎車模式請另外安裝 DrivePanelLauncher

### 3.0.2
- 修正藍牙耳機短暫斷線重連時打擾導航與通話的問題（90 秒內重連不動作、不自動切畫面、通話中不發通知、通知改靜音）
- 新增診斷紀錄（設定 → 診斷紀錄）

### 3.0.1
- 藍牙耳機連上時跳出「騎車模式已開啟」通知，點一下打開面板（Android 不允許背景直接開畫面）

### 3.0
- 騎車模式：行車面板可以當成手機桌面，騎車時按 Home 就回到面板
- 一般模式：按 Home 自動回到原本的桌面
- 快速設定「騎車模式」開關
- 安全帽藍牙耳機連上自動進入騎車模式，斷線自動結束

### 2.6
- 測試版本：功能與 2.5 相同，用來測試自動更新

### 2.5
- 新增檢查更新：每天自動檢查，有新版本可一鍵下載安裝

---
個人製作的非官方小工具，與 Google、YouTube、神盾測速照相沒有任何關係。APK 未經 Play 商店審核，請自行評估後安裝。

資料來源：歌詞 LRCLIB、歌手別名 MusicBrainz、天氣 Open-Meteo。


---

另一個 App：[連環鬧鐘](alarm/)（`alarm/apk/ChainAlarm-latest.apk`）

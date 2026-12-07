# 自己更新 Release 的步骤

适用仓库：`KKHTAKOISHI/TH155-MOD`
Release：<https://github.com/KKHTAKOISHI/TH155-MOD/releases/tag/pak-files>
Release id：`394736240`

现在发布**只有两个文件**：`th155h.exe`（启动器）与 `th155b.pak`（平衡包）。

---

## 0. 哪些文件需要更新

| 你改了什么 | 需要更新 |
|---|---|
| `th155h.exe`（联机 / 帧数条 / 录像 / Esc 跳过） | Release 附件 + README 校验值 + 网站 |
| `th155b.pak`（数值 / 判定 / 投技 / 角色） | Release 附件 + README 校验值 + 网站 |
| 只改说明文字 | README / 网站即可 |

**`th155.pak`（约 1 GB）绝对不要动** —— 那是原版主数据包，不替换、不上传。

另外：`Netcode.dll` / `netcode.ini` / `th155r.exe` / `plugin\*.nut` 都**不再发布**，旧的四件套做法已废弃。

---

## 1. 算校验值

文件所在目录打开 PowerShell：

```powershell
Get-ChildItem th155h.exe, th155b.pak |
  ForEach-Object { "{0,-14} {1,12:N0} B  {2}" -f $_.Name, $_.Length, (Get-FileHash $_ -Algorithm SHA256).Hash.ToLower() }
```

输出要贴到三个地方：`README.md` 的校验表、Release 说明、网站首页的 SHA256 区块。

---

## 2. 上传到 OSS（网站的直接下载链接）

网站首页的两个下载按钮指向阿里云 OSS：

- `https://kkhhtahk.oss-cn-hongkong.aliyuncs.com/th155h.exe`
- `https://kkhhtahk.oss-cn-hongkong.aliyuncs.com/th155b.pak`

**同名覆盖上传**即可，链接不用改。

---

## 3. 更新 Release 附件

GitHub **不允许两个同名附件**，所以换文件必须先删旧的。

### 网页方式

1. 打开 <https://github.com/KKHTAKOISHI/TH155-MOD/releases/tag/pak-files>
2. 右上角 **✏️ Edit release**
3. 在附件列表里把要换的那个删掉（✗）
4. 把新文件拖进 **Attach binaries by dropping them here**
5. 更新 **Describe this release** 里的校验值
6. **Update release**

### 命令行 / API 方式（更快）

需要一个有 `repo` 权限的 GitHub Token。

```powershell
$token = "你的token"
$repo  = "KKHTAKOISHI/TH155-MOD"
$relId = 394736240
$H = @{ Authorization = "token $token"; "User-Agent" = "th155-mod" }

# 1) 看现有附件（拿 id）
Invoke-RestMethod -Uri "https://api.github.com/repos/$repo/releases/$relId/assets" -Headers $H |
  Select-Object id, name, size

# 2) 删掉同名旧附件
Invoke-RestMethod -Uri "https://api.github.com/repos/$repo/releases/assets/<附件id>" -Method Delete -Headers $H

# 3) 上传新附件
Invoke-WebRequest -Uri "https://uploads.github.com/repos/$repo/releases/$relId/assets?name=th155h.exe" `
  -Method Post -Headers $H -ContentType "application/octet-stream" `
  -InFile "D:\th155原版\th155\th155h.exe" -TimeoutSec 3600

Invoke-WebRequest -Uri "https://uploads.github.com/repos/$repo/releases/$relId/assets?name=th155b.pak" `
  -Method Post -Headers $H -ContentType "application/octet-stream" `
  -InFile "D:\th155\th155b.pak" -TimeoutSec 3600
```

---

## 4. 更新 README 与 CHANGES

```powershell
cd D:\th155-mods
git fetch origin
```

改 `README.md`（校验表）与 `CHANGES.md`（改动条目），然后：

```powershell
git add README.md CHANGES.md
git commit -m "docs: 更新 th155h.exe / th155b.pak 校验值"
git push origin HEAD:main
```

> 网站 `index.html` 也在同一个仓库的 `main` 根目录，改完直接推就会自动发布到 <https://kkhta.space/>（GitHub Pages，1 分钟左右生效）。

---

## 5. 通知联机的人

**双方必须用完全一致的 `th155h.exe` 与 `th155b.pak`。**

```powershell
certutil -hashfile th155h.exe SHA256
certutil -hashfile th155b.pak SHA256
```

> 文件大小相同**不代表**内容相同（pak 是等长替换，改脚本后大小几乎不变）。**必须比 SHA256。**

---

## 常见问题

| 现象 | 原因 / 解决 |
|---|---|
| 上传后变成 `th155h-1.exe` | 没先删旧附件。删掉重名的那个再传 |
| 上传卡住 / 失败 | 换浏览器或用附录的 API 方式；92 MB 需要几分钟 |
| 校验值对不上 | `certutil` 输出里有空格，README 里要写成**连续小写**；确认算的是新文件 |
| 别人说"大小一样但联机不同步" | 双方文件不同。让双方都重新下载并比 SHA256 |
| 推 GitHub 报 `Recv failure: Connection was reset` | 网络抖动，重试即可；必要时 `git config http.version HTTP/1.1` |
| 换完 exe 后行为还是旧的 | 游戏目录里的 `.th155h\` 缓存没删，删掉再启动 |
| README 改完没生效 | 确认推到了 `main` 分支 |

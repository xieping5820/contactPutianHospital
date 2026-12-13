# contactPutianHospital

## 项目说明

用于自动化访问网页并发送预设咨询消息及联系方式，项目包括：

- 主流程脚本：[main.py](main.py)
- 网址采集脚本：[catchad/catch.py](catchad/catch.py)
- 定时调度脚本：[scheduler.py](scheduler.py)
- 一键启动脚本：[start.bat](start.bat)

## 环境要求

- Windows 10 / 11
- Python 3.10 或更高版本
- 系统已安装 Chrome 或 Edge（任意 Chromium 内核浏览器均可）
- 网络可以正常访问百度

## 步骤 0：克隆仓库

```powershell
git clone https://github.com/xieping5820/contactPutianHospital.git
cd contactPutianHospital
```

---

## 方式一：一键启动（推荐）

双击 `start.bat`，或在 PowerShell 里执行：

```powershell
.\start.bat
```

脚本会自动检查 Python、安装依赖、检查 `config.yaml`，然后让你选择模式：

- 输入 `1`：运行主流程 `main.py`
- 输入 `2`：运行链接采集 `catchad/catch.py`
- 输入 `3`：运行定时调度 `scheduler.py`

---

## 方式二：手动分步执行

### 1. 检查 Python

```powershell
python --version
```

没有输出版本号就先安装 Python 3.10+，安装时勾选 "Add Python to PATH"。

### 2. 创建虚拟环境

```powershell
python -m venv .venv
```

### 3. 激活虚拟环境

```powershell
.\.venv\Scripts\Activate.ps1
```

如果提示"禁止运行脚本"，先放开当前窗口的执行策略再激活：

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

不想改执行策略的话，可以完全不激活，后面把 `python` 换成虚拟环境解释器的完整路径：

```powershell
.\.venv\Scripts\python.exe --version
```

### 4. 安装依赖

```powershell
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

国内下载慢可以换源：

```powershell
python -m pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple
```

### 5. 检查配置

仓库自带 `config.yaml`，不需要再复制。用记事本打开：

```powershell
notepad config.yaml
```

重点确认三项：

| 字段 | 说明 |
|---|---|
| `tel_number` | 要留的手机号 |
| `tel_name` | 联系人称呼 |
| `browser_path` | 留空则自动探测 Chrome / Edge；要指定浏览器时填 exe 完整路径 |

### 6. 运行主流程

前台运行（关掉终端就停止）：

```powershell
python main.py
```

后台运行（关闭终端也不停止，日志写入 `run.log`）：

```powershell
Start-Process -FilePath ".\.venv\Scripts\python.exe" -ArgumentList '-u','main.py' -WorkingDirectory "$PWD" -RedirectStandardOutput "$PWD\run.log" -RedirectStandardError "$PWD\run.err.log" -WindowStyle Hidden
```

### 7. 查看进度

看后台日志最后 20 行：

```powershell
Get-Content run.log -Tail 20
```

统计已成功留言的条数：

```powershell
(Select-String -Path run.log -Pattern "已留言").Count
```

看程序自己写的按日期日志：

```powershell
Get-Content (Get-ChildItem logs\*.log | Sort-Object LastWriteTime -Descending | Select-Object -First 1) -Tail 30
```

### 8. 停止运行

前台运行时，在终端按 `q` 或 `Ctrl+C`。

后台运行时，按进程名停止：

```powershell
Get-Process python | Where-Object { $_.Path -like '*contactPutianHospital*' } | Stop-Process -Force
```

### 9. 更新到最新代码

```powershell
git pull
```

### 10. 采集新链接（可选）

```powershell
cd catchad
python catch.py
cd ..
```

### 11. 定时运行（可选）

```powershell
python scheduler.py
```

---

## 配置文件说明

完整示例见 [`config.example.yaml`](config.example.yaml)，实际运行读取 [`config.yaml`](config.yaml)。

| 配置项 | 说明 |
|---|---|
| `browser.tel_number` | 留言里要留的手机号 |
| `browser.tel_name` | 联系人称呼 |
| `browser.enable_otp` | 是否启用"去官网发验证码"流程 |
| `chrome_options.headless` | `false` 显示浏览器窗口，`true` 无界面 |
| `chrome_options.auto_port` | 自动分配调试端口，建议保持 `true` |
| `chrome_options.browser_path` | 留空自动探测；指定时填浏览器 exe 完整路径 |
| `interaction_templates` | 问候语、称谓、亲属、病情、联系方式等话术模板 |
| `deduplication` | 链接 / 机构 / 标题去重开关 |
| `dialogue_mode.mode` | `template` 模板模式（默认，无需 API）；`ai` 需填 `ai_config` 的 `base_url`、`api_key`、`model` |
| `catchad` | 链接采集的并发、翻页、延时、断点续传配置 |

使用 Muse、ego lite 等 Chromium 内核浏览器时，把它的 exe 路径填到 `chrome_options.browser_path` 即可。

---

## 常见问题

**提示找不到 `config.yaml`**

必须在项目根目录（`config.yaml` 所在目录）运行 `main.py`。确认：

```powershell
Get-Location
Get-ChildItem config.yaml
```

**浏览器没有启动或提示路径无效**

把 `config.yaml` 里的 `browser_path` 先留空，让程序自动探测 Chrome / Edge。确实要用指定浏览器时再填完整 exe 路径，注意路径要用英文双引号或斜杠转义。

**日志里大量出现"与页面的连接已断开"**

浏览器被手动关闭或崩溃了。重新启动程序即可，已处理过的链接记录在 `visited_urls.txt` 中会自动跳过。

**想先小范围验证效果**

编辑 `api.txt`，只保留几行链接再运行，确认畅通后再恢复完整列表。

**日志里看不到"留言成功数量"汇总**

程序只在每成功一条时打印 `已留言, 当前数/总数`，汇总请用上面的 `Select-String` 命令统计。

---

## 免责声明

本项目内容仅用于技术研究与测试，请遵守当地法律法规与平台规则。使用者应对自身行为及后果负责。

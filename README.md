# contactPutianHospital

<div align="center">
    <a href="https://github.com/ehnait/contactPutianHospital/releases" target="_blank">
        <img alt="GitHub release (with filter)"
             src="https://img.shields.io/github/v/release/ehnait/contactPutianHospital"></a>
    <a href="https://github.com/ehnait/contactPutianHospital/issues" target="_blank">
        <img alt="GitHub issues" src="https://img.shields.io/github/issues/ehnait/contactPutianHospital"></a>
    <a href="https://github.com/ehnait/contactPutianHospital/issues?q=is%3Aissue+is%3Aclosed" target="_blank">
        <img alt="GitHub closed issues" src="https://img.shields.io/github/issues-closed/ehnait/contactPutianHospital?color=%23A400C8"></a>
    <a href="https://shields.io/" target="_blank">
        <img alt="GitHub top language" src="https://img.shields.io/github/languages/top/ehnait/contactPutianHospital"></a>
</div>

## 项目描述

本项目通过运行[catch.py](catchad/catch.py)以采集[莆田系医院网址](api.txt)，然后用[DrissionPage](https://github.com/g1879/DrissionPage)对浏览器模拟作将目标手机号发送给企业，让企业销售联系目标联系人。

## 使用教程

1. 克隆或下载你的代码到本地。
2. 创建一个新的虚拟环境（可选）。
3. 在终端或命令提示符下进入项目目录，并激活虚拟环境（如果有）。
4. 运行以下命令来安装依赖项：
   ```
   pip install -r requirements.txt
   ```
5. 查看 **main.py**的注释， 确保配置正确 ，运行 **main.py**

项目其实已经在跑了（进程号 3908/6912，日志写到 `run.log`）。下面是完整的手动流程，一条一条来。

## 第 1 步：进入项目目录

```powershell
cd C:\Users\Administrator\Projects\contactPutianHospital
```

## 第 2 步：激活虚拟环境

```powershell
.\.venv\Scripts\Activate.ps1
```

如果提示「禁止运行脚本」，用这个代替（不用激活，直接调解释器，效果一样）：

```powershell
.\.venv\Scripts\python.exe --version
```

## 第 3 步：安装依赖（换电脑或删过 venv 才需要）

```powershell
pip install -r requirements.txt
```

## 第 4 步：改配置（只改一次）

打开 `main.py`，看第 9-22 行，三个地方必须对：

- `browser_path` = 你自己的浏览器 exe 路径（现在是 ego lite 的路径）
- `TEL_NUMBER` = 要留的手机号（现在填的是 `16602895149`）
- `TEL_NAME` = 称呼，可留空

## 第 5 步：启动

前台跑（关掉终端就停，适合先试）：

```powershell
python main.py
```

长时间跑，用分离进程（关掉终端也不停，日志进文件）：

```powershell
Start-Process -FilePath ".\.venv\Scripts\python.exe" -ArgumentList '-u','main.py' -WorkingDirectory "$PWD" -RedirectStandardOutput "$PWD\run.log" -RedirectStandardError "$PWD\run.err.log" -WindowStyle Hidden
```

## 第 6 步：看进度

```powershell
Get-Content run.log -Tail 20
```

每行话术 = 已发送的一条留言，数行数就是条数：

```powershell
(Get-Content run.log | Measure-Object -Line).Lines
```

## 第 7 步：要停的时候

```powershell
Get-Process python | Where-Object {$_.Path -like '*contactPutianHospital*'} | Stop-Process -Force; Get-Process ego -ErrorAction SilentlyContinue | Stop-Process -Force
```

几点实话：

- `api.txt` 有 2943 条，实测约 10-13 秒一条，全量大约 9-11 小时，最好挂着过夜。
- 一定要用第 5 步的分离进程方式，前台跑容易被 IDE 终端 5 分钟上限杀掉（上次就是这样断的）。
- 日志里看不到「留言成功数量」是正常的，代码里计数逻辑没写通，只能靠数行数。

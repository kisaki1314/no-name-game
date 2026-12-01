# 协作指南 / Contributing

本文档面向所有拿到这个 UE 工程写权限的同学。**请先读完第 1 节再动手**，否则很容易把别人的资产搞坏。

- 引擎版本：**Unreal Engine 5.8**（`.uproject` 里 `EngineAssociation` 固定为 5.8，版本不一致请先切版本）
- 仓库：<https://github.com/kisaki1314/no-name-game>
- 工程文件仍叫 `poiuytrewq.uproject`（仓库改过名，工程名没改，不影响使用）
- 默认分支：`main`（协作约定：不直接 push，一律开 PR；管理员可在 Settings → Branches 开启强制保护）

---

## 1. 第一次加入：先装 Git LFS，再 clone

工程里 240 个资产（`.uasset` / `.umap` / 贴图 / 音频）用 **Git LFS** 存储。**没装 LFS 就 clone，拿到的是 130 字节的指针文件，UE 打开资产会直接损坏。**

```bash
# ① 安装 Git LFS
#    Windows: https://git-lfs.com  下载安装后重开终端
#    macOS:   brew install git-lfs
git lfs install          # 全局执行一次即可

# ② 克隆
git clone https://github.com/kisaki1314/no-name-game.git
cd no-name-game

# ③ 确认资产真的下载下来了（应输出 240）
git lfs ls-files | wc -l
git lfs pull
```

**自查**：随便挑一个 `.uasset`，文件大小应该是几 MB；如果只有一百多字节，说明 LFS 没生效，**不要用这个仓库打开引擎**，先重装 LFS 再 `git lfs pull`。

> 错误做法：把本地工程目录直接打包（zip / 网盘）发给别人，或让别人从旧目录复制。
> 那会把 `Saved/` `Intermediate/` `DerivedDataCache/` 混进去，也会绕过 LFS。**一律用 `git clone`。**

---

## 2. 每条改动都走分支 + PR

`main` 是主分支，**协作约定：不要直接 push 到 `main`**，一律开 PR 合并（若管理员已开启分支保护，直接 push 会被服务器拒绝）。

```bash
git switch main
git pull
git switch -c feature/空气炮调整      # 分支名用 feature/ 或 fix/ 前缀

# ... 在 UE 里改东西，保存 ...

git add -A
git commit -m "feat: 调整空气炮推力曲线"
git push -u origin feature/空气炮调整
```

然后在网页上开 Pull Request，合并回 `main`。合并前请确认：

- [ ] `git status` 干净，没有误加的文件
- [ ] `git lfs status` 里没有遗留未提交的 LFS 对象
- [ ] 新加的资产确实走了 LFS（见第 4 节）
- [ ] 工程能在 UE 5.8 里正常打开，没有丢失资产引用（红字/黄色警告）

---

## 3. 二进制资产冲突：先锁，再改

`.uasset` / `.umap` 是二进制文件，**两个人同时改同一个文件，git 无法合并，只能整份覆盖其中一个人的工作**。GitHub 支持 LFS 文件锁（仅 `main` 分支生效）：

```bash
# 改之前：锁住要动的文件
git lfs lock Content/ThirdPerson/Lvl_ThirdPerson.umap

# 看看现在谁锁了什么
git lfs locks

# 改完、提交、推送之后就解锁
git lfs unlock Content/ThirdPerson/Lvl_ThirdPerson.umap
```

如果提示 `already locked by xxx`，**不要 `git lfs unlock --force`**，先找对方确认。

长期建议：**按目录分工**，从源头减少撞车（例如一人负责 `Content/ThirdPerson/`，一人负责 `Content/Characters/`）。

---

## 4. 新增资产 / 新增文件类型

`.gitattributes` 已经把常见二进制格式（`*.uasset` `*.umap` `*.png` `*.wav` `*.fbx` `*.zip` 等）配好了 LFS 规则，正常 `git add` 就会自动走 LFS，**不需要手动 `git lfs track`**。

新增了规则里没有的文件类型时：

```bash
git lfs track "*.someformat"
git add .gitattributes
```

验证某个文件是否走 LFS：

```bash
git check-attr filter -- Content/你的资产.uasset
# 输出 "filter: lfs" 才算正确
```

---

## 5. 不要提交的东西

以下目录/文件已在 `.gitignore` 中忽略，**如果发现它们出现在 `git status` 里，说明有问题，先停下来问，不要 `git add -f`**：

| 路径 | 原因 |
| --- | --- |
| `Binaries/` `Intermediate/` `Saved/` `DerivedDataCache/` | 可再生成的编译/缓存产物，体积大且每机不同 |
| `Build/` | 打包脚本与配置 |
| `*.sln` `*.suo` `.vs/` | IDE 生成的工程文件，每人路径不同 |
| `Config/*PerProjectUserSettings.ini` | 本机个人编辑器设置，提交会互相覆盖 |

---

## 6. 提交信息约定

```
feat: 新增 xxx          # 新功能 / 新资产
fix: 修复 xxx           # 修 bug
refactor: 重构 xxx      # 不改行为的调整
docs: 更新 xxx          # 文档
chore: 调整 xxx         # 配置、依赖、杂项
```

一次提交只做一件事。纯资产替换（比如重新导出了一版贴图）建议在提交信息里写清楚**改了哪些资产、为什么**。

---

## 7. 不要做的事

- ❌ 直接往 `main` push（请开 PR）
- ❌ `git push --force` 到 `main` 或别人的分支
- ❌ 用 `git lfs unlock --force` 抢别人锁着的文件
- ❌ 在 UE 编辑器开着的时候切分支 / 拉取（先关掉编辑器，避免资产被写坏）
- ❌ 提交 `Config/DefaultEngine.ini` 里的本机路径（如 `D:/` 绝对路径）
- ❌ 在没 `git pull` 的情况下开始改，最后再试图合并

## 8. 出问题了怎么办

资产变成 130 字节 / UE 里显示资产损坏：

```bash
git lfs install
git lfs pull
# 还是不行就重新克隆一份干净仓库，别在原地修
```

不确定的改动**先开分支**，坏了大不了删掉分支，`main` 永远是好的。

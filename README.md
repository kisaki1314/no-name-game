# 2组git仓库

Unreal Engine 5.8 工程。

> 仓库内二进制资产（`.uasset` / `.umap` / 贴图 / 音频 / 压缩包等）使用 **Git LFS** 管理。
> 克隆前请先安装 Git LFS：<https://git-lfs.com> ，然后执行 `git lfs install`。

> **多人协作请先读 [CONTRIBUTING.md](CONTRIBUTING.md)** —— Git LFS 前置、分支与 PR 流程、二进制资产加锁规则都在里面。

## 环境要求

- Unreal Engine **5.8**（工程通过 `EngineAssociation` 绑定 5.8）
- Git + Git LFS

## 开始使用

```bash
git clone https://github.com/kisaki1314/no-name-game.git
cd no-name-game
git lfs install      # 每个用户只需一次（全局）
git lfs pull         # 拉取 LFS 二进制资产
```

双击 `poiuytrewq.uproject` 打开工程；若引擎版本不是 5.8，右键 `.uproject` → *Switch Unreal Engine version* 切换。

启用插件：`ModelingToolsEditorMode`（仅编辑器）、`GameplayStateTree`。

## 目录结构

| 路径 | 说明 | 是否入库 |
| --- | --- | --- |
| `Config/` | 工程配置（Default*.ini） | ✅ |
| `Content/` | 资产：蓝图、关卡、动画、网格、贴图等 | ✅（LFS） |
| `poiuytrewq.uproject` | 工程描述文件 | ✅ |
| `Binaries/` `Intermediate/` `Saved/` `DerivedDataCache/` | 编译与缓存产物 | ❌ 已忽略 |
| `Build/` | 打包脚本/配置 | ❌ 已忽略 |

`Content/` 主要模块：

- `ThirdPerson/` — 第三人称模板关卡与游戏模式（`Lvl_ThirdPerson`）
- `Characters/` — 角色骨骼、网格、动画（Mannequins）
- `LevelPrototyping/` — 关卡原型资产
- `Input/` — 输入相关资产
- `myfile/`、`Collections/`、`Developers/` — 工程自建/本地内容

## 关于二进制资产

- 新增的 `.uasset` / `.umap` 等由 `.gitattributes` 自动转入 LFS，无需手动 `git lfs track`。
- 如需查看 LFS 状态：`git lfs status` / `git lfs ls-files`。
- 未安装 LFS 时克隆会得到指针文件，资产会损坏 —— 务必先 `git lfs install`。

## 许可证

未指定。

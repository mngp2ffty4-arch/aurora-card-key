# Aurora 卡密验证

Aurora 液态玻璃风格的卡密验证系统：一个云端卡密验证页 + 一个批量卡密生成器，卡密库由本仓库根目录的 `keys.json` 提供。

## 在线页面（云端 HTML）

| 页面 | 说明 | 链接 |
| --- | --- | --- |
| 卡密验证页 | 用户输入 SK- 卡密，验证通过后展示授权信息 | https://4mmjdxrs6w9ua.doubao.link/app/app_17mdkpc6qff |
| 卡密生成器 | 批量生成 SK- 卡密，支持导出 TXT / keys.json | https://4mmjdxrs6w9ua.doubao.link/app/app_17mdk8csqmm |

## 卡密格式

- `SK-` 前缀 + 15 位随机字符，共 18 个字符，例如 `SK-A7K9M2QXF4THB8D`
- 字符集：`23456789ABCDEFGHJKLMNPQRSTUVWXYZ`（32 个字符，已去掉容易混淆的 `0`、`1`、`I`、`O`）
- 每位 5 bit 熵，15 位共 75 bit，使用浏览器 `crypto.getRandomValues` 生成，批量生成自动去重
- 验证页不区分大小写，粘贴完整卡密会自动识别并去掉 `SK-` 前缀

## 目录结构

| 文件 | 说明 |
| --- | --- |
| `index.html` | 卡密验证页（单文件，无外部依赖） |
| `generator.html` | 批量卡密生成器（单文件，无外部依赖） |
| `keys.json` | 卡密库，验证页与生成器运行时读取 |

## 使用流程

### 自动上传（推荐，生成即生效）

1. 在 [GitHub 创建 Fine-grained token](https://github.com/settings/personal-access-tokens/new)：只勾选 `aurora-card-key` 这一个仓库，Repository permissions → **Contents: Read and write**，生成后复制令牌。
2. 打开卡密生成器，在「自动上传到 GitHub 卡密库」里粘贴令牌并点「保存令牌」（令牌只存在当前浏览器的 localStorage，不会写进页面源码）。
3. 设置数量、授权版本、有效期限，点击「批量生成卡密」。生成完会自动合并仓库里已有的卡密并写入 `keys.json`。
4. 云端验证页刷新（或直接输入卡密验证，验证时会重新拉取最新卡密库）即可生效。

### 手动上传（备用）

1. 打开卡密生成器，设置数量（单次 1–1000 张）、授权版本、有效期限，点击「批量生成卡密」。
2. 点击「导出 keys.json」，导出文件包含当前列表里的全部卡密（生成器启动时会先合并线上卡密库已有内容）。
3. 在本仓库打开 `keys.json` → 编辑 / 上传，用导出的文件覆盖。
4. 刷新卡密验证页，顶部显示「卡密库已同步 · N 张可用」后，即可用新卡密验证。

## keys.json 字段

```json
{
  "version": 1,
  "updatedAt": "2026-12-21T07:00:00.000Z",
  "keys": [
    {
      "key": "SK-A7K9M2QXF4THB8D",
      "plan": "星耀专业版",
      "duration": "365 天",
      "days": 365,
      "status": "valid",
      "createdAt": "2026-12-21T07:00:00.000Z",
      "expiresAt": "2027-12-21T07:00:00.000Z"
    }
  ]
}
```

| 字段 | 说明 |
| --- | --- |
| `key` | 完整卡密，`SK-` + 15 位 |
| `plan` | 授权版本名称，显示在验证成功页 |
| `duration` | 有效期限文案，显示在验证成功页 |
| `days` | 有效天数；`null` 表示永久有效 |
| `status` | `valid` 正常 / `expired` 已过期 / `disabled` 已停用 |
| `createdAt` | 生成时间（ISO 8601） |
| `expiresAt` | 到期时间（ISO 8601）；到期后验证页会自动判定为已过期，永久有效为 `null` |

也支持纯数组格式（`[{ "key": "SK-..." }]`）或字符串数组（`["SK-..."]`）。

## 卡密库同步机制

验证页和生成器按以下顺序依次尝试，任一成功即使用：

1. `raw.githubusercontent.com`（最新，验证页每次都带时间戳绕过缓存重新拉取）
2. `fastly.jsdelivr.net`（国内访问较稳；GitHub 分支文件约有 12 小时缓存，刚更新 `keys.json` 可能短暂滞后）
3. `cdn.jsdelivr.net`
4. `gcore.jsdelivr.net`

全部失败时：

- 验证页顶部显示「离线模式 · 卡密库暂时无法连接」，此时无法验证任何卡密（页面不内置任何卡密）
- 生成器提示「未连接线上卡密库」，导出的 `keys.json` 仅包含本次生成，直接覆盖仓库文件可能丢失旧卡密

## 演示卡密

已全部移除。`keys.json` 初始为空数组，卡密需通过卡密生成器生成后自动或手动上传；验证页不内置任何试用卡密。

## 本地使用

直接双击打开 `index.html` 或 `generator.html` 即可，无需构建、无需安装依赖。

## 安全说明

- 这是纯前端校验：`keys.json` 与页面源码都是公开的，任何人都能看到全部卡密。
- 自动上传用的 GitHub 令牌只保存在你本机浏览器的 localStorage，页面源码和仓库里都不包含令牌；用完可在生成器里点「移除令牌」。不要把带令牌的浏览器交给他人使用。
- 仅适合演示、内测或轻度防护；正式售卖建议把卡密校验放到服务端。
- 如果把仓库改为私有，`raw` / jsDelivr 无法匿名读取 `keys.json`，验证页会因连不上卡密库而无法验证。
# Aurora 卡密验证

Aurora 液态玻璃风格的卡密验证系统：一个云端卡密验证页 + 一个批量卡密生成器，卡密库由本仓库根目录的 `keys.json` 提供。

## 在线页面（云端 HTML）

| 页面 | 说明 | 链接 |
| --- | --- | --- |
| 卡密验证页 | 用户输入 SK- 卡密，验证通过后展示授权信息 | https://4mmjdxrs6w9ua.doubao.link/app/app_17mdkpc6qff |
| 卡密生成器 | 批量生成 SK- 卡密，支持导出 TXT / keys.json | https://4mmjdxrs6w9ua.doubao.link/app/app_17mdk8csqmm |

## 卡密格式

- `SK-` 前缀 + 15 位随机字符，共 18 个字符，例如 `SK-XXRAYQ6GAEFVKMF`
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
      "key": "SK-XXRAYQ6GAEFVKMF",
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

1. `raw.githubusercontent.com`（最新）
2. `fastly.jsdelivr.net`（国内访问较稳；GitHub 分支文件约有 12 小时缓存，刚更新 `keys.json` 可能短暂滞后）
3. `cdn.jsdelivr.net`
4. `gcore.jsdelivr.net`

全部失败时：

- 验证页回退到内置的 4 张演示卡密，顶部显示「离线模式 · 使用内置卡密」
- 生成器提示「未连接线上卡密库」，导出的 `keys.json` 仅包含本次生成，直接覆盖仓库文件可能丢失旧卡密

## 演示卡密

| 卡密 | 版本 | 期限 | 状态 |
| --- | --- | --- | --- |
| `SK-XXRAYQ6GAEFVKMF` | 星耀专业版 | 365 天 | 有效 |
| `SK-NX3ZQZXFN4GRPW4` | 月光高级版 | 180 天 | 有效 |
| `SK-J256GQVT28BK3R6` | 新星体验版 | 30 天 | 有效 |
| `SK-DPPPPRY2JPU4JVT` | 历史体验版 | 已结束 | 已过期（用于测试过期提示） |

## 本地使用

直接双击打开 `index.html` 或 `generator.html` 即可，无需构建、无需安装依赖。

## 安全说明

- 这是纯前端校验：`keys.json` 与页面源码都是公开的，任何人都能看到全部卡密。
- 仅适合演示、内测或轻度防护；正式售卖建议把卡密校验放到服务端。
- 如果把仓库改为私有，`raw` / jsDelivr 无法匿名读取 `keys.json`，验证页会退回内置演示卡密。
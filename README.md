# KT 队伍辅助 · 在线站

本仓库由 [kt-helper](https://github.com/OA-Guxue8/kt-helper) 自动生成，用于 GitHub Pages 静态托管。

## 免责声明

- 本页是玩家自建的《战锤 40,000：杀戮小队》第三版辅助工具，**非官方产品**，不盈利、无广告、不售卖。
- 规则文本整理自社区人工汉化版规则与官方英文规则；模型照片、徽记等美术资源版权归 **Games Workshop** 所有，仅作规则识别与教学参考。版权方如有异议，联系即删。
- 数据可能存在版本差异或笔误；正式比赛请以官方最新规则书、任务包与官方 FAQ 为准。

## 入口

- `index.html` 总目录 → `angels-of-death.html`（死亡天使）、`raveners.html`（蛇虫）

## 生成方式

```powershell
python tools/publish_site.py --push          # 含官方美术（默认）
python tools/publish_site.py --push --no-art # 无美术轻量版
```
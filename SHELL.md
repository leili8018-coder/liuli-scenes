# 壳的索引格式（schema 2）

`liuli-shell` 读同一个 `index.json`，只是多认一个 `plugins[]` 数组和 `category` 字段。
老的 `scenes[]` 不用动，壳会自动归到「场景」。

## 分类

包放在 `packs/<category>/<id>.zip`，文件夹按分类分好；索引里的 `category` 才是壳认的字段。

| key | 中文 |
|---|---|
| scene | 场景 |
| player | 播放器 |
| theme | 主题 |
| visual | 可视化 |
| tool | 工具 |
| other | 其他 |

## 条目

```json
{
  "id": "demo_dawn",
  "name": "演示·晨雾",
  "category": "scene",
  "version": 1,
  "api": 1,
  "author": "leili",
  "desc": "一句话介绍",
  "file": "packs/scene/demo_dawn.zip",
  "sha256": "可选，填了必须完全一致",
  "size": 698,
  "preview": "可选，相对路径或绝对地址",
  "entry": "manifest.json"
}
```

- `version` 比本机大 → 壳显示「更新」
- `file` 相对 `index.json`，也可以写绝对 https
- 包结构、manifest、限制见 `README.md`（场景包规范）与 `liuli-shell` 的 `repo/README.md`

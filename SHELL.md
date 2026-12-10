# 壳的索引格式（schema 2）

`liuli-shell` 读同一个 `index.json`，只是多认一个 `plugins[]` 数组和 `category` 字段。
老的 `scenes[]` 不用动，壳会自动归到「场景」。

## 分类

场景放 `scenes/<id>.zip`、写进 `scenes[]`；其它放 `plugins/<category>/<id>.zip`、写进 `plugins[]`。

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
  "id": "liuli_player",
  "name": "琉璃播放器",
  "category": "player",
  "version": 1,
  "api": 1,
  "author": "leili",
  "desc": "一句话介绍",
  "file": "plugins/player/liuli_player.zip",
  "sha256": "可选，填了必须完全一致",
  "size": 0,
  "preview": "可选，相对路径或绝对地址",
  "entry": "manifest.json"
}
```

- `version` 比本机大 → 壳显示「更新」
- `file` 相对 `index.json`，也可以写绝对 https
- 包结构、manifest、限制见 `README.md`（场景包规范）与 `liuli-shell` 的 `repo/README.md`

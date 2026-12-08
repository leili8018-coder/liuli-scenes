# liuli-scenes

琉璃横屏舞台「场景」模式的场景包仓库。

## 目录

- `index.json` —— 索引，App 拉这个决定有没有更新
- `scenes/<id>.zip` —— 场景包

## index.json 结构

```json
{
  "schema": 1,
  "updated": "ISO8601",
  "engine": 1,
  "scenes": [
    {
      "id": "sea_sunset",
      "name": "海边日落",
      "type": "shader",
      "version": 1,
      "engine": 1,
      "file": "scenes/sea_sunset.zip",
      "sha256": "…",
      "size": 1234,
      "desc": "一句话说明"
    }
  ]
}
```

`engine` 是宿主 shader 引擎版本，包里声明的 engine 大于 App 支持的版本时跳过，不加载。

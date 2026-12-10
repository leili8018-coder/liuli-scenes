# liuli-scenes

琉璃 · 场景包仓库。

App 通过 `index.json` 拉列表，按需下载 `scenes/<id>.zip`，装到本机私有目录；
同 id 的包会顶掉内建版本。下面是完整的包格式规范，照着做就能跑，不用改本体。

---

## 目录（按分类）

```
index.json               索引，App 拉这个决定有哪些包、有没有更新
packs/scene/<id>.zip     场景
packs/player/<id>.zip    播放器
packs/theme/<id>.zip     主题
packs/visual/<id>.zip    可视化
packs/tool/<id>.zip      工具
packs/other/<id>.zip     其他
previews/<id>.png        列表缩略图（可选）
scenes/<id>.zip          旧路径，保留兼容，不再新增
```

分类看 `index.json` 里的 `category`；文件夹只是给人看的，壳不靠路径判断。
老的 `scenes[]` 条目不用动，壳会自动归到「场景」。

---

给做场景的人照着填就行。做完打成一个 zip，发给我或者传到仓库都能装。

---

## 一、包结构

zip 里面**直接放文件，不要再套一层文件夹**：

```
scene.zip
├── manifest.json     必需
├── main.glsl         必需
├── params.json       可选（没有就不显示参数面板）
└── preview.png       可选（仓库列表缩略图）
```

限制：

- id 只能是 `a-z 0-9 _`，1–32 个字符
- 解压后总量 ≤ 8 MB，文件数 ≤ 64
- 子目录里的文件会被忽略，务必放在根

---

## 二、manifest.json

```json
{
  "id": "sea_dawn",
  "name": "海边清晨",
  "version": 1,
  "engine": 1,
  "desc": "一句话介绍，会显示在仓库列表里",
  "capabilities": {
    "time": true,
    "moon": false,
    "look": true
  }
}
```

| 字段 | 说明 |
|---|---|
| id | 唯一标识，装了同 id 会顶掉旧的 |
| name | 显示名 |
| version | 版本号，仓库里比本机大就提示更新 |
| engine | 宿主引擎版本，**必须 ≤ 1**，大于 1 会拒绝安装 |
| capabilities.time | 有昼夜：显示左上时间盘，每帧给 `uTod` |
| capabilities.moon | 有月亮：显示日期与月相，给 `uMoonPhase` / `uMoonDay` |
| capabilities.look | 可 360° 环视，给 `uLook` |

---

## 三、main.glsl

两种写法，二选一。

### 写法 A：只写 mainImage（推荐，最省事）

本体自动帮你套 `#version 300 es` 和入口：

```glsl
void mainImage(out vec4 fragColor, in vec2 fragCoord){
    vec2 uv = fragCoord / iResolution.xy;
    vec3 col = mix(vec3(0.04,0.06,0.12), vec3(0.35,0.52,0.85), uv.y);
    fragColor = vec4(col, 1.0);
}
```

### 写法 B：整段着色器

自己写 `#version 300 es` 和 `main()`，把颜色写进任意 `out vec4`：

```glsl
#version 300 es
precision highp float;
uniform vec3  iResolution;
uniform float iTime;
out vec4 O;

void main(){
    vec2 uv = gl_FragCoord.xy / iResolution.xy;
    O = vec4(uv, 0.5, 1.0);
}
```

### 本体每帧提供的 uniform

| uniform | 类型 | 含义 |
|---|---|---|
| `iResolution` | vec3 | 画面宽、高、1 |
| `iTime` | float | 运行秒数 |
| `uLook` | vec2 | 视角 yaw / pitch（弧度） |
| `uTanHalf` | float | 垂直半视场角正切，双指缩放改它 |
| `uTod` | float | 一天中的时刻 0–1（0.5 = 正午） |
| `uMoonPhase` | float | 0 新月 / 0.5 满月 / 1 又新月 |
| `uMoonDay` | float | 相对今天的天数偏移 |
| `iMouse` | vec4 | 触摸位置与按下状态 |

**参数 uniform**：`params.json` 里每个 `key` 自动对应 `u` + 首字母大写。
例如 `key: "haze"` → uniform `uHaze`。

### 写作建议

- 只支持 GLES 3.0，别用 3.1+ 的语法
- 不要读纹理、不要采样外部图片（引擎目前不提供纹理槽）
- 循环要写常量上限，别用动态次数的 for
- 目标 60fps：分辨率会掉到 540p 也照样能跑
- 坐标建议和网页预览一致：`fragCoord / iResolution`

---

## 四、params.json

```json
{
  "schema": [
    { "key": "haze",  "label": "雾气",   "type": "slider",    "min": 0.0, "max": 1.0, "step": 0.01, "default": 0.35 },
    { "key": "chop",  "label": "浪高",   "type": "slider",    "min": 0.0, "max": 1.0, "step": 0.01, "default": 0.45 },
    { "key": "storm", "label": "暴雨",   "type": "switch",    "default": 0 },
    { "key": "mood",  "label": "色调",   "type": "segmented", "options": ["冷","中","暖"], "min": 0, "max": 2, "default": 1 }
  ]
}
```

| type | 值范围 | 说明 |
|---|---|---|
| slider | min–max | 普通滑块 |
| switch | 0 / 1 | 开关，>0.5 视为开 |
| segmented | 0 … n-1 | 分段选择，文案取 `options` |

不写 `default` 时按 0.5 处理（switch 按 1）。

---

## 五、仓库发布

仓库根目录放 `index.json`：

```json
{
  "scenes": [
    {
      "id": "sea_dawn",
      "name": "海边清晨",
      "version": 1,
      "engine": 1,
      "file": "scenes/sea_dawn.zip",
      "sha256": "可留空，填了会校验",
      "size": 12345,
      "desc": "一句话介绍",
      "preview": "previews/sea_dawn.png"
    }
  ]
}
```

- `file`、`preview` 都是相对 `index.json` 的路径
- `preview` 不填也能装，列表里显示一块占位
- 同名同 id 的会覆盖本机旧版

---

## 六、最小可跑示例

`manifest.json`

```json
{
  "id": "demo_sky",
  "name": "示例天空",
  "version": 1,
  "engine": 1,
  "capabilities": { "time": true, "moon": false, "look": true }
}
```

`main.glsl`

```glsl
void mainImage(out vec4 fragColor, in vec2 fragCoord){
    vec2 uv = fragCoord / iResolution.xy;
    vec2 p = (fragCoord - 0.5 * iResolution.xy) / iResolution.y;

    // 天空渐变，uTod 一来就能看出一整天在变
    vec3 day   = mix(vec3(0.55,0.70,0.92), vec3(0.08,0.24,0.60), uv.y);
    vec3 night = mix(vec3(0.06,0.08,0.16), vec3(0.01,0.01,0.05), uv.y);
    float sunUp = clamp(sin((uTod - 0.25) * 6.2831), -1.0, 1.0);
    vec3 col = mix(night, day, smoothstep(-0.1, 0.25, sunUp));

    // 一颗太阳，位置跟着时刻走
    vec2 sun = vec2(cos((uTod - 0.25) * 6.2831), sin((uTod - 0.25) * 6.2831)) * 0.45;
    float d = length(p - sun);
    col += vec3(1.0, 0.82, 0.55) * smoothstep(0.05, 0.0, d);

    fragColor = vec4(col, 1.0);
}
```

`params.json`

```json
{ "schema": [ { "key": "haze", "label": "雾气", "type": "slider", "min": 0.0, "max": 1.0, "default": 0.2 } ] }
```

打包成 zip（根目录三个文件），右抽屉 → 场景仓库 → 本地导入，即可看到。

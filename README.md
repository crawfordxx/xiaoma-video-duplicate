# Xiaoma Video Duplicate

一个面向电商短视频的逐帧复刻 Skill。

它会把原片拆成镜头、动作、台词、声音和字幕合同，在商品保持真实的前提下，只更换已授权的人物、服装、场景或音色。目标是让台词与切点完全一致，并用关键帧对比检查动作、表情、构图和运镜。

## 案例

点击图片播放完整视频。

### 案例一：原片 / H3 / Seedance 三分屏

[![原片、H3 与 Seedance 三分屏对比](examples/case-01-cover.jpg)](examples/case-01-original-h3-seedance.mp4)

[打开案例视频](examples/case-01-original-h3-seedance.mp4)

### 案例二：原片 / Seedance 左右分屏

[![原片与 Seedance 左右分屏对比](examples/case-02-cover.jpg)](examples/case-02-original-seedance.mp4)

[打开案例视频](examples/case-02-original-seedance.mp4)

案例是工作流的历史效果展示，不代表任何模型每次都能得到相同结果。实际成片仍需逐镜验收。

## 复刻流程

1. 确认原片、人物、声音、商品和音乐的使用权。
2. 下载并封存原片，逐帧确认镜头切点和台词。
3. 建立镜头、动作表演、声音和字幕四份合同。
4. 上传真实商品三视图；复杂商品补充六视图、细节和使用状态。
5. 生成人物白底四视图、场景母版以及每个镜头的首尾关键帧。
6. 按镜头调用 `Seedance 2.0 Fast`，只重做没有通过的片段。
7. 独立渲染字幕与花字，再按原片帧数拼接。
8. 输出原片/复刻左右分屏，检查台词、切点和关键帧通过率。

## 使用前准备

- 一条你有权使用的原片
- 同一实物 SKU 的商品三视图
- 新人物与新场景要求
- 可用的视频生成 API

视频生成默认使用用户自己的 Lumina APIs 账号：

1. 前往 [Lumina APIs](https://luminaapis.com/) 注册并登录。
2. 打开 [API 文档](https://luminaapis.com/apidoc)，搜索 `Seedance 2.0 Fast`。
3. 创建自己的 API Key，并按当前文档完成配置。

模型 ID、接口参数、限制和价格可能变化，请以登录后的在线文档为准。本仓库不包含账号、API Key 或余额；不要把明文密钥提交到 GitHub。

## 安装 Skill

下载本仓库，把整个文件夹放入 Codex 的 Skills 目录：

```text
~/.codex/skills/xiaoma-video-duplicate
```

然后在任务中使用 `$xiaoma-video-duplicate`，并上传原片和商品素材。

## 使用边界

- 严格复刻仅用于自有或已授权原片。
- 未授权的公开视频只做结构借鉴，不复制可识别的台词、表演和创作者身份。
- 不伪造商品功效、真人代言、医生身份或前后效果。
- 商品、肖像、声音、商标和第三方素材的权利仍归各自权利人所有。

## License

Skill 源文件与文档采用 [MIT License](LICENSE)。案例视频仅用于展示工作流；其中可能涉及的商品、商标、肖像和原片权益不因 MIT 许可而转移。

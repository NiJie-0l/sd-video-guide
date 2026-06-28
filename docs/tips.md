# 经验沉淀

## 参数调优

### 步数 (Steps)

| 范围 | 效果 | 建议 |
|------|------|------|
| 10-15 | 速度快，细节少 | 快速预览 |
| 20-25 | 均衡 | 日常生成 |
| 30+ | 细节丰富 | 最终输出 |

> 视频生成不需要太高步数，帧间一致性比单帧细节更重要。

### CFG Scale

| 范围 | 效果 |
|------|------|
| 4-6 | 自由度高，可能偏离提示词 |
| 7-8 | 标准，推荐 |
| 9-12 | 严格遵循提示词，可能过饱和 |
| 12+ | 经常出现伪影 |

### 帧数与运动幅度

- 16 帧：标准长度，运动幅度适中
- 24 帧：更流畅，需要更多 VRAM
- 运动幅度 (motion_scale)：1.0 为标准，>1.5 容易变形

## 常见问题

### 画面闪烁

**原因**：帧间一致性不足。

**解决**：
1. 降低 CFG Scale（7-8）
2. 增加运动模块权重
3. 使用 ControlNet 约束
4. 降低运动幅度

### 画面变形

**原因**：运动幅度过大或提示词冲突。

**解决**：
1. 简化动作描述
2. 降低 motion_scale
3. 使用更强的反向提示词
4. 减少帧数

### 生成速度慢

**解决**：
1. 降低分辨率先预览
2. 减少 Steps（15-20）
3. 启用 xformers / fp16
4. 使用更轻量的模型

### VRAM 不足

**解决**：
1. 启用 `--lowvram` 模式
2. 分辨率降到 384x384
3. 帧数降到 8
4. 关闭 ControlNet（如果不需要）

## 提示词技巧

### 结构化写法

```
[主体描述], [动作], [环境/场景], [光影], [风格], [画质词]
```

### 有效画质词

```
masterpiece, best quality, highly detailed, 8k, 
cinematic lighting, volumetric lighting, 
depth of field, film grain
```

### 避免冲突

- 不要同时写 "standing" 和 "running"
- 不要同时写 "close-up" 和 "wide angle"
- 风格词只选一个："anime" 或 "photorealistic"，不要混用

## 检索技巧

### 找模型

1. **Civitai** — 模型/LoRA 最大的社区
2. **HuggingFace** — 官方模型和学术模型
3. 关键词搜索：`civitai [用途] model` 或 `huggingface [模型名]`

### 找提示词

1. **Civitai** — 每个模型下有用户分享的提示词
2. **PromptHero** — 专门收集提示词
3. 搜索：`[模型名] prompt examples`

### 找教程

1. **B站** — 国内 SD 视频教程最多
2. **Reddit r/StableDiffusion** — 英文社区
3. 关键词：`SD视频生成教程` / `AnimateDiff workflow`

## 下一步

查看 [版本更新](changelog.html) 了解教程变更，或 [推荐资源](resources.html) 下载工具和预设。

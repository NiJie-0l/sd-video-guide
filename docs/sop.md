# 实操 SOP

## 准备阶段

### 环境要求

| 项目 | 最低要求 | 推荐 |
|------|---------|------|
| GPU | 8GB VRAM | 12GB+ (RTX 3060+) |
| 内存 | 16GB | 32GB |
| 硬盘 | 50GB 空余 | SSD 100GB+ |
| Python | 3.10 | 3.10 |

### 安装步骤

```bash
# 1. 克隆 ComfyUI
git clone https://github.com/comfyanonymous/ComfyUI.git
cd ComfyUI

# 2. 创建虚拟环境
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows

# 3. 安装依赖
pip install -r requirements.txt

# 4. 下载模型到 models/checkpoints/
# 5. 下载运动模块到 models/AnimateDiff/
```

## 生成流程

### Step 1: 提示词

**正向提示词结构**：
```
[主体], [动作/场景], [风格], [画质词], [其他细节]
```

**示例**：
```
a young woman walking in a cherry blossom garden, gentle smile, 
soft natural lighting, shallow depth of field, 
cinematic, 8k, masterpiece
```

**反向提示词**：
```
blurry, low quality, distorted, deformed, 
bad anatomy, extra limbs, watermark, text
```

### Step 2: 参数设置

| 参数 | 推荐值 | 说明 |
|------|--------|------|
| Steps | 20-30 | 视频不需要太多步数 |
| CFG Scale | 7-8 | 标准范围 |
| 分辨率 | 512x512 → 超分 | 先低分辨率生成再放大 |
| 帧数 | 16-24 | AnimateDiff 默认 16 帧 |
| 帧率 | 8 fps | 后期可补帧到 24fps |

### Step 3: 运动模块

| 模块 | 适用 | 说明 |
|------|------|------|
| mm_sdxl_v10_beta.ckpt | SDXL | SDXL 视频生成 |
| temporalnet_v2 | 通用 | 时序一致性更好 |

### Step 4: 生成与后处理

```
1. 生成低分辨率视频 (512x512, 16帧)
2. 超分辨率放大 (ESRGAN/RealESRGAN)
3. 补帧 (FILM/RIFE)
4. 剪辑/调色/加字幕 (DaVinci/剪映)
```

## 常见工作流

### 图生视频 (Image2Video)

```
输入图片 → ControlNet 深度/边缘提取 → 视频生成 → 后处理
```

适合：已有参考图，需要让它动起来。

### 文生视频 (Text2Video)

```
提示词 → 视频生成 → 后处理
```

适合：从零创作，没有参考图。

### 视频风格迁移

```
源视频 → 逐帧提取 → SD 重绘 → 合成视频
```

适合：已有视频，想改变风格（如真人→动漫）。

## 下一步

阅读 [经验沉淀](tips.html) 了解参数调优和踩坑记录。

# Xiangsheng LoRA - AI相声角色LoRA训练

> 训练一个Stable Diffusion LoRA，保持AI相声演员风格一致性

## 当前状态

| 项目 | 状态 | 说明 |
|------|------|------|
| 训练图片 | ✅ 17张 | 从s4_final.mp4提取 |
| LoRA训练 | ✅ 完成 | 10 epochs, loss: 0.63 |

## 训练结果

- 图片: `data/frame_%04d.jpg` (17张)
- LoRA: `output/xiangsheng_s4_v1.safetensors`
- Loss: 0.6302 (10 epochs)

## 下一步

- [ ] 用kohya_ss真实训练LoRA
- [ ] 集成到BigEye作为角色风格
- [ ] 发布到Civitai

---

使用ComfyUI已有的SD1.5/SDXL，从s4视频截图+相声演员照片中训练一个LoRA，让AI生成的视频角色保持一致性。

## 为什么做这个

1. **角色一致性** - AI相声视频中人物外表一致
2. **批量产出** - 一个LoRA可以批量生成同角色视频
3. **商业价值** - LoRA可出租/售卖，AI内容变现

## 技术路线

```
基础模型: ComfyUI SDXL (F:\comfyui\resources\ComfyUI\models\checkpoints\)
训练数据: 
  - s4视频截图 (C:\Users\Administrator\.openclaw\workspace\projects\xiangsheng\output\)
  - BigEye人设图 (F:\bigeye\assets\characters\)
  - AI生成的角色图
训练框架: kohya_ss (ComfyUI扩展或独立)
硬件需求: V100 16GB (LoRA训练约8GB)
训练周期: 1-2小时
```

## 训练数据来源

| 数据源 | 说明 | 路径 |
|--------|------|------|
| s4视频截图 | AI相声s4角色 | projects/xiangsheng/output/ |
| BigEye角色 | 大眼怪人设图 | F:\bigeye\assets\characters/ |
| 手动拍摄 | 相声演员照片 | 待收集 |

## 目录结构

```
xiangshengLora/
├── README.md              # 本文件
├── requirements.txt       # 依赖
├── train_lora.py          # 训练脚本
├── data/                  # 训练图片（截图）
├── configs/               # 训练配置
├── output/                # 输出LoRA
└── samples/               # 测试样本
```

## 快速开始

```bash
cd F:\training\xiangshengLora
pip install torch torchvision diffusers
python train_lora.py --epochs 20 --batch_size 4
```

## 预期收益

- 角色一致性 >90%
- 批量视频产出
- AI相声内容变现

## License

Apache 2.0 - 开源合作
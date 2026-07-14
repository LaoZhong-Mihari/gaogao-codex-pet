# 糕糕 Codex Pet

糕糕是一只成年长身、低低趴着的三花像素猫：半眯眼、环纹尾巴，一副“都行吧”的校园猫表情。

这个仓库提供可直接安装的 Codex animated pet v2 包。除了 9 组基础动作，新版还包含完整的 16 个看向方向；方向帧保持两只前脚、紧凑头颈和统一的低分辨率像素风格。

![糕糕动作与方向总览](previews/contact-sheet.png)

## 安装

将 `gaogao` 目录复制到 Codex 的 pets 目录：

```bash
mkdir -p "$HOME/.codex/pets/gaogao"
cp gaogao/pet.json gaogao/spritesheet.webp "$HOME/.codex/pets/gaogao/"
```

包内结构：

```text
gaogao/
├── pet.json
└── spritesheet.webp
```

`pet.json` 使用 `spriteVersionNumber: 2`。图集尺寸为 `1536 × 2288`，每格 `192 × 208`，共 8 列、11 行。

## 动作

- `idle`：慢呼吸、眨眼、尾巴轻摆
- `running-right` / `running-left`：低低地小步移动
- `waving`：勉强营业式抬爪
- `jumping`：小幅起身/轻跳
- `failed`：趴平认命
- `waiting`：半眯眼等候
- `running`：低头忙碌
- `review`：冷静审阅
- `look`：顺时针 16 方向看向，间隔 22.5°

方向专项预览：

![糕糕 16 个看向方向](previews/look-directions.png)

更详细的造型与图集约束见 [ART_GUIDE.md](ART_GUIDE.md)。

## 说明

仓库未附加开源许可证。除非权利人另行许可，请勿默认将素材视为可再授权内容。

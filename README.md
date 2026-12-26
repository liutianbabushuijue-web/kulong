# video-director

Reusable agent skill (`skills/video-director/SKILL.md`) for coordinating end-to-end video production — from brief, source verification, and spoken script to shot-by-shot storyboarding, audio pacing, assembly, and final QA.

---

## 视频总导演 Skill

把零散创意或现有素材推进成可直接交付的知识讲解、产品演示、口播或品牌视频。

### 目录

```text
skills/
└── video-director/
    └── SKILL.md
```

### 覆盖环节

1. **创意简报与事实边界**：先读现有材料，区分事实、假设与创意表达，不虚构数据、案例或授权。
2. **口播脚本与节奏**：按平台与时长建立钩子、冲突/问题、贯穿案例与收尾。
3. **分镜与视听映射**：逐镜头对齐时间轴、画面素材来源、屏幕文字、转场与声音层；复杂项目先出 5–10 秒样片验节奏。
4. **合成与出片质检**：按当前环境实际可用的图像、配音与剪辑工具执行并核验成片。

### 使用方式

将 `skills/video-director` 复制到 Claude Code / Codex / Agent 的本地 `skills/` 目录即可按需加载。

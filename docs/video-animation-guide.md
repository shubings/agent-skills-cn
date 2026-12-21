# 视频/动画包使用指南（商家短视频 + 动画短片）

基于开源二次整理：video-shotcraft（Apache-2.0）、remotion-superpowers（MIT）、garden-skills（MIT），来源见 NOTICE.md。

## 装什么
- `skills/video/video-shotcraft`：电影感产品宣传片镜头配方（Remotion，可导出剪映）
- `skills/video/create-short` 等 remotion-superpowers 精选：建短片、字幕、配音、配乐、转场、生成片段
- `skills/animation/motion-showreel`、`web-video-presentation`：动效展示与网页视频演示

## 商家短视频流程（15 秒竖版）
1. 脚本：钩子 3 秒（招牌/价格）→ 卖点 9 秒 → 店名地址电话结尾卡 3 秒。
2. 画面：AI 生成或实拍素材，竖版 720×1280，字幕烧录，店名占位先确认再定稿。
3. 配音配乐：add-voiceover / add-music；字幕 add-captions 逐句对齐。
4. 交付：先交片后付款的试用单，含 1 次修改；发布时勾选 AI 生成标识。

## 动画短片流程（绘本/IP 角色）
1. 先锁角色设定（外形、配色、标志物）与场景，生成首帧图确认。
2. 分镜脚本每镜一句话动作+台词，台词先配音再对口型/时长。
3. Remotion 拼接+字幕，逐镜检查角色一致性，漂移的镜头重生成。

## 避坑
- 生成视频里的文字、招牌、品牌包装逐帧检查，避免品牌特写。
- 商家价格/地址/电话人工核对；不承诺播放量。

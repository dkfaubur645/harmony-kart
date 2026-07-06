# 3D 卡丁车 (HarmonyOS)

基于经典 J2ME 游戏《3D卡丁车》(Jet Set Racing, Numfum Ltd) 复刻的 HarmonyOS 版伪 3D 卡丁车竞速游戏。

## 项目信息

- **Bundle Name**: `com.razor.kart`
- **Target SDK**: `6.0.2(22)`
- **开发框架**: ArkTS / ArkUI (Stage 模型)
- **渲染方式**: Canvas 分段投影伪 3D 渲染 (segment projection)

## 玩法

- **3 条赛道**:翡翠环道(新手)、沙漠竞速(进阶)、雪峰之巅(挑战)
- **触控操作**:左下 ◀ ▶ 转向;右下 A 油门 / B 刹车
- 3 圈竞速,与 4~6 名 AI 对手比拼名次
- 计圈计时、最快圈记录、实时排名
- 冲出路面会大幅减速,弯道有离心力,注意提前入弯

## 技术要点

- `entry/src/main/ets/game/Game.ets`:游戏引擎(赛道构建、物理、AI 避让、碰撞、投影渲染、HUD)
- `entry/src/main/ets/pages/Index.ets`:ArkUI 界面(主菜单/触控/暂停/结算)与游戏主循环
- 横屏全屏运行,60fps 目标帧率

## 构建运行

1. 使用 DevEco Studio 打开本项目
2. 首次打开等待 hvigor 依赖同步完成
3. 配置签名 (File → Project Structure → Signing Configs → 自动签名)
4. 连接 HarmonyOS 设备或启动模拟器,运行 entry 模块

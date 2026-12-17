# NEON://TRACE

赛博空间「信号追踪」动作解谜游戏（Android 原生 / Kotlin）。

## 玩法
- 滑动屏幕控制「信号核心」
- 躲避红色防火墙脉冲
- 连接所有蓝色目标节点即过关
- 无文字引导，第一关用脉动圆环引导上手

## 隐秘彩蛋
- 无任何明文开关 / 字符串
- 通过「连续极限闪避 + 方向保持 + 时间窗」行为时序触发
- 触发后背景网格噪波相位平滑偏移（见 `EasterEggEngine`）

## 构建
```bash
./gradlew assembleDebug
```
产物：`app/build/outputs/apk/debug/app-debug.apk`

## 配置
所有可调参数集中在 `config/Config.kt`，运行期可通过 `ConfigStore`（DataStore）持久化覆盖。
游戏内右上角「⚙」按钮进入设置界面。

## 结构
```
config/      配置与持久化
game/        核心循环、状态机、视图
game/entity/ 核心/节点/脉冲实体
game/system/ 彩蛋引擎等系统
game/level/  关卡生成
service/     前台信号服务
util/        工具类
ui/          设置界面
```

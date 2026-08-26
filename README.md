# Maplestory_Classic_AI_BOT

# 冒险岛怀旧服自动挂机脚本 v7.7 - 结构说明
# 署名：天赐gg   QQ群 44040026

## 一、项目概述
- 版本：v7.7（持续扫描版）
- 语言：Python 3.13
- GUI：PyQt5（4个标签页）
- 输入方式：keybd_event + 全按键硬件扫描码

## 二、6个核心类
1. Win32Input - 按键模拟（key_down/key_up/press/set_foreground）
2. GameWindowDetector - 窗口检测（枚举窗口+关键词匹配+排除自身）
3. WindowCapture - 截图（mss为主，PIL备用）
4. MapleBot - 挂机核心逻辑（检测/移动/攻击/巡逻/主循环）
5. BotSignals - QThread信号（日志/状态/击杀数）
6. MainWindow - PyQt5 GUI界面

## 三、MapleBot 核心方法
| 方法 | 功能 |
|------|------|
| loop() | 主循环，每0.01秒持续扫描 |
| find_monsters() | 模板匹配+NMS去重+尺寸过滤 |
| find_player_by_nametag() | 名字标签定位角色 |
| move_to() | 无限时间移动到怪物 |
| face_monster() | 极短0.015秒转身 |
| attack_normal() | Ctrl普通攻击5~10次 |
| attack_aoe() | X群攻（≥2只怪触发） |
| patrol() | 无限巡逻+撞墙自动转向 |
| check_hp_mp() | 血条检测+自动吃药 |

## 四、主循环三段式距离判断
- dist ≤ 80px（贴身）→ 直接攻击（冷却0.3秒）
- 80px < dist ≤ 260px → 分级短按靠近（0.10/0.06/0.03秒）
- dist > 260px → move_to无限移动

## 五、GUI 4个标签页
1. ⌨ 键位 - 攻击/跳跃/捡取/喝药/群攻下拉；方向键锁定
2. ⚔ 攻击 - 检测范围/贴身距离/上下范围（下拉）+ 攻击参数 + 群攻设置
3. ❤️ HP/MP - 开关 + HP阈值 + MP阈值（已简化）
4. 🔍 其他 - 角色定位 + 识别/移动设置 + 巡逻/捡取开关

## 六、关键默认参数
- 怪物检测范围：260px
- 贴身攻击距离：80px
- 攻击冷却：0.3秒
- 攻击次数：5~10次
- 群攻触发：≥2只怪
- HP/MP阈值：30%
- 名字标签置信度：0.55

## 七、打包命令
python -m PyInstaller --onefile --windowed --name "系统设置_v7.7" --hidden-import=cv2 --hidden-import=numpy --hidden-import=mss --hidden-import=keyboard --hidden-import=PyQt5 --hidden-import=PIL --collect-submodules=PyQt5 maple_bot_v7.7.py

## 八、署名
天赐gg

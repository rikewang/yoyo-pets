# YOYO 桌宠（macOS）

一只住在 macOS 桌面上的 3D 歪头小 YOYO —— 支持 **71 款精选 3D 举物**、**12 种潮玩手办材质**、实时点击动态特效、眼神跟随、自定义举牌、久坐提醒与低电量提醒。

> 本仓库为 **YOYO 桌宠** 的官方公开下载与发布页（仅包含安装说明与 Releases 安装包，不开放源码）。

<p align="center">
  <a href="https://github.com/rikewang/yoyo-pets/releases/latest">
    <img alt="Download macOS DMG" src="https://img.shields.io/badge/Download-macOS%20DMG%20(v1.0.0)-ff6b2b?style=for-the-badge&logo=apple&logoColor=white">
  </a>
  <img alt="macOS 13+" src="https://img.shields.io/badge/macOS-13.0%2B%20Universal-333333?style=for-the-badge">
  <img alt="Size" src="https://img.shields.io/badge/Size-1.6%20MB-2ea87e?style=for-the-badge">
</p>

---

## 效果预览

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/preview-bubbles.png" alt="转头吹彩虹泡泡" width="100%" /><br/>
      <sub>点击转头吹出彩虹泡泡</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/preview-dandelion.png" alt="转头吹散蒲公英" width="100%" /><br/>
      <sub>点击吹散蒲公英绒球</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/preview-kite.png" alt="头顶放风筝" width="100%" /><br/>
      <sub>蓝白风筝高飘头顶随风摆动</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/preview-rpg.png" alt="点击发射 RPG 火箭筒" width="100%" /><br/>
      <sub>点击触发 RPG 火箭炮与爆炸特效</sub>
    </td>
  </tr>
</table>

---

## 功能亮点

- **71 款精选 3D 举物**：涵盖美食（超大黄蜜柚、冰糖葫芦、玉米段、大红苹果等）、花植（红枫叶枝、向日葵、蒲公英等）、搞怪（百元大钞、尖叫鸡、小金砖等）、节庆（闪耀仙女棒、一炷长线香、非遗鱼灯）、办公（喝水便签、拼豆下班牌、红底涨字牌、加薪水蓝牌）等全部分类，支持关键词秒搜。
- **丰富实时动态 & 点击互动**：
  - 🫧 **吹泡泡棒 / 白色蒲公英**：点击 YOYO，她会转头面向左手边把道具凑近嘴边，吹出透明彩虹泡泡或漫天蒲公英降落伞。
  - 💥 **双黑小手枪 / 玩具火箭筒**：点击 YOYO 发射金色曳光子弹或 RPG 火箭炮与火焰爆炸特效。
  - 👏 **蓝色拍手器**：点击快速高频摇手啪啪拍掌。
  - 🪁 **蓝白风筝 / 🐝 小蜜蜂 / 🎇 仙女棒 / 🕯️ 一炷香**：头顶随风轻摆、持续扇动双翅、实时烟花火星与袅袅青烟。
- **12 种盲盒潮玩质感**：真实手办、3D 高亮、釉面陶瓷、梦幻渐变、液态玻璃、磨砂透明、糖果果冻、极光珠光、绒毛植绒、电镀金属、星钻闪粉、奶油泥塑。
- **贴心桌宠守护**：
  - 眼神局部跟随鼠标、拖动身体自由挪位、拖动底座 360° 旋转、透明区域自动穿透不打扰工作。
  - 极简顶部菜单栏状态显示（专注时长 · 电量），支持自定义举字圆牌、久坐护眼提醒与低电量举 USB-C 充电线提醒。
- **原生轻量**：Apple Silicon（M1/M2/M3/M4）与 Intel Mac 通用二进制，安装包仅 **1.6 MB**。

---

## 下载与安装

### 1. 下载安装包
前往 [**Releases 页面**](https://github.com/rikewang/yoyo-pets/releases/latest) 下载最新版 `YOYO-v1.0.0.dmg`。

- 支持系统：**macOS 13.0 (Ventura) 及以上**（支持 Apple Silicon 与 Intel）

### 2. 安装步骤
1. 双击打开 `YOYO-v1.0.0.dmg`。
2. 将 **`YOYO.app`** 拖入右侧 **`Applications`（应用程序）** 文件夹。

### 3. 首次打开提示处理（重要）
因当前版本使用个人免费签名（未经 Apple 公证），首次从网络下载并打开时，macOS 可能会提示「**无法验证开发者**」或「**YOYO 已损坏，无法打开**」。任选以下一种方式放行即可：

- **方式 A（推荐，一行命令搞定）**：打开「终端（Terminal）」，运行：
  ```bash
  xattr -cr /Applications/YOYO.app
  ```
  之后双击 `/Applications/YOYO.app` 即可正常打开。
- **方式 B（系统设置）**：打开「**系统设置 → 隐私与安全性**」，滚动到底部找到 YOYO 提示，点击「**仍要打开**」。

---

## 快捷操作指南

| 操作 | 效果 |
| --- | --- |
| 左键点击 YOYO 身体 | 互动响应（吹泡泡 / 吹蒲公英 / 拍手 / 开火 / 轻拍） |
| 拖动 YOYO 身体 | 在桌面自由移动位置 |
| 拖动底部圆盘 | 360° 旋转查看各个角度 |
| 右键点击 YOYO | 唤出右上角悬浮快捷球（随机搭配 / 换装） |
| 顶部菜单栏图标 | 查看专注时长与电量，快捷「换装 / 举牌 / 设置 / 隐藏」 |

---

## 校验信息（v1.0.0）

```text
File:    YOYO-v1.0.0.dmg
Size:    1.6 MB
SHA-256: 3de1b137ab811d24b02848878d91bb3046f1f6f3c1626488e33924b11c2a63b8
```

欢迎在 [Issues](https://github.com/rikewang/yoyo-pets/issues) 反馈使用问题或想要新增的举物点子！

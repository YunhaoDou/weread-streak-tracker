# weread-streak-tracker

> 微信读书连续阅读追踪 + 月度成就系统。零依赖单页应用,把阅读习惯做成游戏化反馈。

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)

## 它做什么

把你的微信读书阅读数据,变成一个**有进度反馈的习惯追踪器**:

- **当前连读 / 历史最长**:两个核心数字,一眼看到坚持的程度
- **6 个成就徽章**:已达成 / 未达成各自显示,鼓励长期养成
  - 七日连读 / 月度坚持 / 百小时俱乐部 / 完成 5 本 / 深度阅读日 / 百日有书
- **6 个月的月历视图**:每天 4 级颜色深浅,看到月度节奏

## 快速开始

```bash
git clone https://github.com/YunhaoDou/weread-streak-tracker.git
cd weread-streak-tracker
open index.html
```

## 数据格式

JSON 对象,两个主键:

```json
{
  "daily_stats": {
    "2026-06-01": { "minutes": 45, "books_read": 1 }
  },
  "books_finished": [
    { "date": "2026-05-20", "book_title": "活着" }
  ]
}
```

## 自定义成就

修改 `index.html` 顶部的 `ACHIEVEMENTS` 数组:

```javascript
{ id: 'streak100', icon: '🔥', name: '百日马拉松', desc: '连续 100 天阅读', target: 100, metric: 'currentStreak' }
```

`metric` 可选值:
- `currentStreak` — 当前连读天数
- `longestStreak` — 历史最长连读
- `totalMinutes` — 累计阅读分钟
- `totalReadingDays` — 累计阅读天数
- `maxDayMinutes` — 单日最高分钟
- `booksFinished` — 完成的书数量

## 接入官方 WeRead Skill

用任一 [WeRead Skill](https://github.com/YunhaoDou/awesome-weread#skill-安装包) 拉每日阅读统计 + 已读完书籍,合并成上面格式。

## 设计说明

为什么用 emoji?成就系统需要视觉记忆点,emoji 是跨平台稳定的图标。如果想纯净化,把 `ACHIEVEMENTS` 里的 `icon` 改成 SVG/字符即可。

## 隐私

全本地处理,无网络上传。

## 许可

[MIT](LICENSE)

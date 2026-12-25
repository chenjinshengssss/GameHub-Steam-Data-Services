# GameHub 游戏库 · 基于 Steam 公开数据的全栈数据服务项目

《人工智能数据服务》课程大作业 · 陈锦盛（25人工智能3班，202512130336）

## 项目内容
- 5000 款真实游戏、15000 条游戏资料、2202 条中文化玩家短评、45 部 Steam 官方预告片
- 前端：Vue 3 + Vite + Element Plus + Vue Router + Axios（暗黑霓虹游戏主题）
- 后端：Node.js 22 + Express + 内置 node:sqlite
- 数据库：SQLite 5 表 1 视图、主外键与唯一约束、5 个索引，附 schema.sql / init_db.py / check.py

## 功能
首页轮播、分类筛选、热度/评分/热销排行、模糊搜索、游戏详情（宣传片/图片切换、真实价格、资料目录、玩家评价）、愿望单、浏览历史、好友与推荐好友、签到积分与积分商城、B 站游戏集锦外链联动。

## 压缩包内容
`gamehub-dataset-source.zip` 包含完整前端/后端源码、爬虫脚本、SQLite 数据库、原始数据/标注/质检结果与接口文档。

## 在线演示
https://gamehub-app.app.workbuddy.host/?sharecode=NST4XFRDVW
演示账号：user / 123456

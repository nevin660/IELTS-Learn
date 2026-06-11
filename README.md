# 雅思学习系统 · 网页部署版

纯静态网站，无需后端和数据库。题库全部放在 `data/*.json`，改题、加题不用碰代码。学习进度（打卡、词汇、模考成绩、作文草稿）保存在访问者浏览器的 localStorage 中。

## 目录结构

```
ielts-app/
├── index.html          # 全部页面与逻辑（单文件）
└── data/
    ├── vocab.json      # 词汇库（139 词，闪卡+测验+模考生成题共用）
    ├── speaking.json   # 口语题库（Part1 / Part2话题卡 / Part3）
    ├── mock.json       # 模考固定题库（39 题，每次随机抽10题+实时生成5题）
    ├── listening.json  # 听力精听题（3个Section，TTS朗读+填空）
    └── reading.json    # 阅读文章+判断/配对/选择题+解析
```

## 本地预览

直接双击 index.html 打不开题库（浏览器禁止 file:// 读取 JSON）。在本目录运行任意静态服务器：

```bash
python3 -m http.server 8000      # 然后访问 http://localhost:8000
# 或
npx serve .
```

## 部署

把整个 ielts-app 目录上传即可，任选其一：

- **GitHub Pages**：仓库 Settings → Pages → 选择分支根目录
- **Netlify / Vercel / Cloudflare Pages**：把文件夹拖进控制台即完成
- **Nginx**：`root` 指向本目录即可；无需任何特殊配置
- **宝塔/虚拟主机**：上传到站点根目录

注意：听力朗读使用浏览器 Web Speech API，Chrome / Edge / Safari 均支持；建议 HTTPS（部分浏览器在 HTTP 下限制语音）。

## 题库格式（直接编辑 JSON 即可扩充）

**vocab.json** — 数组；cat 取值：edu/env/tech/soc/hea/wrk/aca（对应页面分类下拉框）
```json
{"cat":"edu","word":"curriculum","phon":"/kəˈrɪkjələm/","mean":"n. 课程体系","eg":"Schools should design a balanced curriculum."}
```

**speaking.json**
```json
{
  "cueCards": [{"topic":"Describe ...","points":"You should say: ... 中文说明"}],
  "part1":    [{"q":"Do you ...?","hint":"回答思路"}],
  "part3":    [{"q":"Why ...?","hint":"讨论思路"}]
}
```

**mock.json** — 数组；answer 为正确选项下标（0 起）
```json
{"q":"题干","opts":["A","B","C","D"],"answer":1,"explain":"解析"}
```

**listening.json** — 数组；题目文本中用 `___` 标记填空位置；script 为 TTS 朗读原文；tag 可选 blue/green/gold/red
```json
{"label":"Section 1","tag":"blue","title":"场景名","questions":[{"text":"1. The rent is £ ___ .","ans":"650"}],"script":"完整英文原文..."}
```

**reading.json** — 单对象：title、paragraphs（label+text）、tfng、match、mcq（answer 为下标）、analysis（答案解析表）。照现有结构增删即可。

## 功能一览

28 天递进打卡课程（每日任务自动生成、全部完成才可打卡、连续打卡统计）· 词汇闪卡与三模式自动出题测验 · 听力精听 + 无限随机听写训练（电话/价格/日期/拼写）· 口语 Part2 抽题计时（1+2 分钟）· 阅读自动评分 · 写作字数统计与草稿保存 · 15 题随机模考与雅思区间估分 · 历史成绩记录

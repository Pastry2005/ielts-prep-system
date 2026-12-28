# 雅思备考系统 · IELTS Prep System

A single-file, zero-dependency, responsive IELTS preparation web app covering Listening, Reading, Speaking, and Writing. All practice progress stays in the current browser's local storage—no account, no server, no upload.
单文件、零依赖、响应式的雅思备考网页，包含听力、阅读、口语、写作四个模块。练习进度只保存在当前浏览器本地，不需要账号，也不会上传到服务器。

**Live app / 在线使用:** https://pastry2005.github.io/ielts-prep-system/

> One unified responsive version for desktop and mobile. Download `index.html` and open it in any modern browser to use it offline.
> 电脑与手机共用同一个响应式版本，不再拆分「电脑版 / 手机版」。下载 `index.html` 用现代浏览器打开即可离线使用。

---

## English

### What's inside

- **Listening** — Dictation drills for the 5,208-word core vocabulary set. Each prompt plays `word ×2 → example sentence ×2 → word ×2`; you can replay the audio at any time. After submitting, the app shows the correct spelling, phonetics, Chinese definitions (including multiple core senses), and the example sentence with translation.
- **Smart word loop** — In `仅错词 + 新词` (weak words + new words) mode, a new word answered correctly the first time is marked as known; a misspelled word enters a loop until you spell it correctly 3 times in a row. A separate mistake book keeps first-time misses until you remove them manually, and supports focused practice.
- **Mark as known** — If you heard the word correctly but only missed a letter, you can mark it as known after feedback to remove it from both the loop and the mistake book.
- **Unified progress** — Home, material pages, and quiz pages all use one total: `已练 N / 5,208 词`; the quiz progress bar uses the same figure and updates immediately after each answer.
- **Four modules, separate libraries** — Listening, Reading, Speaking, and Writing each have their own material library. Built-in materials can be hidden or restored; you can import your own JSON material packs. Material parsing and AI-assisted pack building run locally in the browser.
- **Speaking question bank** — The built-in Speaking library keeps Part 1 / Part 2 question sets, topics, questions, and Part 2 cue-card bullets only; it contains no reference answers. Imported Speaking packs may include reference answers, which are displayed inside the app.
- **Backup & restore** — Export your progress as JSON and import it back on the same browser or another device. Importing replaces the current progress, so export a backup first if needed.

### Progress & multiple users

- Progress is stored only in the current browser's local storage. It is not tied to a GitHub account and is never sent to a server.
- Different browsers, devices, or browser profiles have independent progress. To let several people share one computer without mixing their data, use separate browser profiles (for example, Chrome/Edge profiles) or separate browsers.
- Clearing site data, using a private/incognito window, or switching devices will not carry progress over. There is currently no automatic cross-device sync; use backup export/import.
- The app interface is currently in Chinese. This README and the repository description are bilingual.

### Content & copyright notice

- This project is a personal study tool and a collection of review materials: page interaction, study workflows, and practice content across the four modules.
- Some vocabulary, example sentences, speaking topics, and writing patterns were compiled from publicly available learning resources and personal notes. They are for personal study and knowledge sharing only, not for commercial use. Copyright in third-party content remains with the original authors or rights holders.
- This project makes no claim of ownership over such third-party content. If you are a rights holder and would like a piece of content removed or adjusted, please open an Issue in this repository and it will be reviewed and handled promptly.
- The tool is provided free of charge, "as is", for study reference only, with no guarantee of exam questions or results.

---

## 中文

### 功能概览

- **听力**：核心语料 5,208 词听写。每道题按「单词 ×2 → 例句 ×2 → 单词 ×2」播放，可随时重听；提交后才显示正确拼写、音标、多个核心中文释义、英文例句和翻译。
- **智能错词循环**：在「仅错词 + 新词」模式下，新词首次答对即视为已会；答错的词进入错词循环，连续写对 3 次才消灭。另设独立错题本，首次答错或空提交永久收录，只能手动移出，并支持筛选专项练习。
- **标记已掌握**：听出来但拼写只差一点时，可在反馈页点「标记已掌握」，把词移出错词循环和错题本，也可撤销。
- **统一总进度**：首页、资料页和答题页统一只显示总进度「已练 N / 5,208 词」，答题页进度条采用同一口径，提交答案后立即更新。
- **四模块独立资料库**：听力、阅读、口语、写作各有独立资料库；内置资料可移除或恢复，也可导入自己的 JSON 语料包。语料解析与 AI 资料助手均在浏览器本地完成，不上传资料。
- **口语题库**：内置口语资料只保留 Part 1 / Part 2 题组、话题、问题与 Part 2 答题要点，不含参考答案；自己导入的口语资料包可以带参考答案，并在资料页中显示。
- **备份与恢复**：支持导出 JSON 进度备份并在同一浏览器或其他设备导入。导入会替换当前进度，如需保留原进度请先导出备份。

### 进度保存与多人使用

- 练习进度只保存在当前浏览器的本地存储中，不与 GitHub 账号关联，也不会上传服务器。
- 不同浏览器、不同设备或不同浏览器用户配置之间进度相互独立。多人共用一台电脑时，建议各自使用不同的浏览器用户配置（Chrome / Edge 的「个人资料」）或不同浏览器。
- 清除网站数据、使用无痕/隐私窗口或更换设备后，原进度不会保留或自动同步；目前请通过导出/导入备份迁移进度。
- 目前应用界面为中文，本 README 与仓库简介为中英双语。

### 内容说明与版权声明

- 本项目是本人备考期间整理的练习工具和复习材料集合，包括页面交互、练习流程以及四个模块的练习内容。
- 其中部分词汇、例句、口语话题、写作句式等内容，参考或收集自网络公开学习资料与个人复习笔记，仅用于个人学习与交流，不用于商业用途；相关第三方内容的版权归原作者或相应权利人所有。
- 本项目不对上述第三方内容主张原创权。若原作者或权利人认为某部分内容不宜公开，欢迎通过本仓库 Issues 联系，核实后会及时删除或调整。
- 本工具按「现状」免费提供，仅供备考练习参考，不保证题目命中或考试结果。

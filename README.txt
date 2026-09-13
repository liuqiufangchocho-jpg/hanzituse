汉字涂色 · Platform Core v1.0

上传结构：
/index.html
/platform/supabase-config.js
/platform/platform-core.js
/platform/platform-ui.css

本版新增：
1. 新任务链接写入 Supabase tasks 表，使用 ?taskId=...。
2. 教师可选任务标题、学生名单、截止日期。
3. 学生任务先选择班级和姓名；Closed / Expired 任务禁止进入。
4. 学生 100% 完成涂色任务后写入 task_results，score/accuracy 均记为 100。
5. 同一学生重复完成时沿用 Platform Core 的 attempts / best result 规则。
6. 成功完成后可下载英文 Certificate of Completion；证书不显示学生姓名或班级。
7. 旧版 ?d= 分享链接继续兼容，但旧链接不会写入 Supabase。

无需创建新表或运行新的 SQL。

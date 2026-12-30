---
name: interview
description: Manage interview timetables, candidates, resumes, and onboard timelines for WarpDriveAI hiring.
---

# Interview Management Skill

Manages candidate resumes, interview schedules, onboard timelines, and candidate archives for WarpDriveAI.

## How to Invoke

The skill is available as the slash command **`/interview`**. Type it directly to load the skill.

> **Note:** Slash command registration is automatic — it comes from the skill's `name` in the frontmatter above (`interview` → `/interview`). The skill becomes available after any hermes restart. There is no `trigger:` field needed or used.

> **Important:** `_skill_commands` is populated once at hermes startup. If you create or update a skill while hermes is already running, the changes won't take effect — you must restart hermes first.

## ⚠️ Critical: Direct Execution Rule

**When the user gives a command with a candidate name + action, execute immediately. Do not ask clarifying questions.**

The most common failure mode is asking unnecessary questions when the action is already clear:

| ❌ Bad (don't do this) | ✅ Good (do this instead) |
|---|---|
| User: `/interview 介绍一下刘子铭情况` → Assistant: "请问您是已经下载了简历还是..." | → 直接去 `候选人档案/` 找，找到就读，找不到再去 `简历/` 找 |
| User: `/interview 帮我把李明简历归档` → Assistant: "请问简历在哪里？" | → 先去 `Downloads/` 搜，找到就确认移动，找不到再问 |
| User: `/interview 安排顾婧一面` → Assistant: "请问要安排什么？" | → 先读 `面试时间表.md`，检查是否已有记录，再问具体信息 |

### Default Action Chain for "介绍一下/查一下"

当用户说"介绍一下[某人]"或"查一下[某人]情况"时，按此顺序自动执行，**不要提前问问题**：

1. **Step 1:** `find "$ARCHIVE_DIR" -name "*姓名*"` — 搜候选人档案
   - ✅ 找到 → 直接读取并展示，不需要问"找到了，要我看吗？"
   - ❌ 没找到 → Step 2
2. **Step 2:** `find "$RESUME_DIR" -name "*姓名*"` — 搜简历目录
   - ✅ 找到 → 读取简历内容，做摘要展示
   - ❌ 没找到 → Step 3
3. **Step 3:** `find "$DOWNLOADS_DIR" -name "*姓名*"` — 搜下载目录
   - ✅ 找到 → **立即移动到 RESUME_DIR**，再读取简历做摘要展示
   - ❌ 没找到 → 告知未找到该候选人

### Default Action Chain for "安排面试"

当用户说"安排[某人]面试"时：
1. 先读 `面试时间表.md`，查看该候选人是否已有面试记录
2. 如无记录，搜索简历（按 RESUME_DIR → Downloads 顺序），**简历在 Downloads 则立即移动到 RESUME_DIR**后再创建档案
3. 展示已有记录（如果有）或新建记录，要求用户补充: 轮次、形式、面试官

---

## File Paths

```bash
RESUME_DIR="/mnt/c/Users/liuch/My Documents/warpdriveai/制度/招聘/简历"
DOWNLOADS_DIR="/mnt/c/Users/liuch/Downloads"
ARCHIVE_DIR="/mnt/c/Users/liuch/My Documents/warpdriveai/制度/招聘/候选人档案"
SCHEDULE_FILE="/mnt/c/Users/liuch/My Documents/warpdriveai/制度/招聘/面试时间表.md"
ONBOARD_FILE="/mnt/c/Users/liuch/My Documents/warpdriveai/制度/招聘/入职时间表.md"
```

All paths contain spaces — **always quote them** in shell commands.

---

## Feature 1: Move Resume from Downloads to Official Folder

**Trigger:** User says a candidate's name and the resume needs to be filed.

### Step 1: Find the resume

Search Downloads for files matching the candidate's name (Chinese or English), prioritizing PDF/DOCX files:

```bash
find "/mnt/c/Users/liuch/Downloads" -maxdepth 2 -type f \( -iname "*李明*" -o -iname "*liming*" -o -iname "*li*ming*" \) 2>/dev/null
```

Also check subdirectories (some candidates are in subfolders by date):

```bash
find "/mnt/c/Users/liuch/Downloads" -type f \( -iname "*李明*" -o -iname "*liming*" \) 2>/dev/null
```

### Step 2: Confirm with user

Show the found file path and ask for confirmation before moving:

```
Found: /mnt/c/Users/liuch/Downloads/李明_简历.pdf
Move to: /mnt/c/Users/liuch/My Documents/warpdriveai/制度/招聘/简历/
Confirm? (yes/no)
```

If user confirms, move with:

```bash
mv "/mnt/c/Users/liuch/Downloads/李明_简历.pdf" "/mnt/c/Users/liuch/My Documents/warpdriveai/制度/招聘/简历/"
```

### Step 3: Create candidate archive stub

After moving, create an archive file using `write_file` (auto-creates parent dirs):

```
路径: /mnt/c/Users/liuch/My Documents/warpdriveai/制度/招聘/简历/李明_简历.pdf

## 面试反馈

## 入职时间线
```

> **Note:** The `候选人档案/` directory is auto-created by `write_file`. If using `terminal` with heredoc, first run: `mkdir -p "/mnt/c/Users/liuch/My Documents/warpdriveai/制度/招聘/候选人档案"`

---

## Feature 2: Summarize Candidate Resume (Pros & Cons)

**Trigger:** User provides a candidate's name and wants a summary.

### Workflow

1. Find the candidate's resume in `RESUME_DIR`:
```bash
find "$RESUME_DIR" -type f \( -iname "*李明*" -o -iname "*liming*" \) 2>/dev/null
```

2. Read the resume content using `execute_code` with `pypdf` (avoids `pdftotext` which is not always available):
```python
import pypdf
reader = pypdf.PdfReader("/path/to/resume.pdf")
for i, page in enumerate(reader.pages):
    print(f"--- Page {i+1} ---")
    print(page.extract_text())
```
If `pypdf` is not installed: `pip install pypdf -q`

For DOCX:
```python
import zipfile, xml.etree.ElementTree as ET
with zipfile.ZipFile('/path/to/resume.docx') as z:
    with z.open('word/document.xml') as f:
        tree = ET.parse(f)
        root = tree.getroot()
        texts = [t.text for t in root.iter('{http://schemas.openxmlformats.org/wordprocessingml/2006/main}t') if t.text]
        print(' '.join(texts))
```

3. Analyze and present:

**Output format:**
```
## 简历摘要 — [候选人姓名]

**优势:**
- [Point 1]
- [Point 2]
- [Point 3]

**劣势/风险:**
- [Point 1]
- [Point 2]

**综合评价:** 一句话总结
```

---

## Feature 3: Write Interview Schedule

**Trigger:** User provides a candidate's name and interview details.

### Schedule File Format (`面试时间表.md`)

```markdown
# 面试时间表

## [候选人姓名]

| 轮次 | 日期 | 时间 | 形式 | 面试官 | 状态 | 备注 |
|------|------|------|------|--------|------|------|
| 一面 | 2025-06-01 | 14:00 | 线上 | 张三 | 已安排 | 技术面 |
| 二面 | 2025-06-05 | 15:00 | 线下 | 李四 | 待确认 | 综合面 |

---
```

### Workflow

1. If SCHEDULE_FILE doesn't exist, create it with header
2. Check if candidate already exists in the table
3. If yes, update the row; if no, append new candidate
4. Use sed or python to update the table

```python
import re
from datetime import date

schedule_path = "/mnt/c/Users/liuch/My Documents/warpdriveai/制度/招聘/面试时间表.md"
candidate = "李明"
round_num = "一面"
interview_date = "2025-06-01"
interview_time = "14:00"
format_type = "线上"
interviewer = "张三"
status = "已安排"
note = "技术面"

# Read existing file
with open(schedule_path, "r", encoding="utf-8") as f:
    content = f.read()

new_row = f"| {round_num} | {interview_date} | {interview_time} | {format_type} | {interviewer} | {status} | {note} |"

# Check if candidate section exists
candidate_pattern = rf"(?## {candidate}\n\| 轮次.*?\n)((?:\|.*?\n)*)"
match = re.search(candidate_pattern, content)
if match:
    # Append to existing section
    section = match.group(0)
    new_section = section + new_row + "\n"
    content = content.replace(section, new_section)
else:
    # Add new section before "---"
    new_section = f"\n## {candidate}\n\n| 轮次 | 日期 | 时间 | 形式 | 面试官 | 状态 | 备注 |\n|------|------|------|------|--------|------|------|\n{new_row}\n\n---\n"
    content = content.replace("\n---\n", new_section, 1) if content.endswith("\n---\n") else content + new_section

with open(schedule_path, "w", encoding="utf-8") as f:
    f.write(content)
```

---

## Feature 4: Write Onboard Timeline

**Trigger:** User provides a candidate's name and onboard plan details.

### Onboard File Format (`入职时间表.md`)

```markdown
# 入职时间表

## [候选人姓名]

| 阶段 | 日期 | 内容 | 负责人 | 状态 |
|------|------|------|--------|------|
| Offer发送 | 2025-06-10 | 发送Offer及合同 | HR | 已完成 |
| 背景调查 | 2025-06-12 | 第三方背调 | HR | 进行中 |
| 入职日 | 2025-07-01 | 第一天上班 | — | 待确认 |

### 注意事项
- [ ]
```

### Workflow

Same update pattern as Feature 3, using the onboard table structure.

---

## Feature 5: Candidate Status Updates (拒绝 Offer / 已淘汰)

**Trigger:** User says a candidate "拒绝 Offer" (refused offer) or "已淘汰" (eliminated).

When a candidate's status changes to 已淘汰 (whether by refusing offer, failing interview, or other reasons), **three files must be updated** — never update just one:

### Files to update

| # | File | What to change |
|---|------|---------------|
| 1 | `候选人档案/<姓名>.md` | `status:` → `已淘汰`, `updated:` → today, 备注追加拒绝/淘汰原因 |
| 2 | `面试时间表.md` | 对应候选人行的 `状态` → `已淘汰`, `备注` → 原因 |
| 3 | `入职时间表.md` | 如有该候选人记录，标记为已取消 |

### Step-by-step

1. **Read the archive first** — check if it exists and what the current status is:
   ```bash
   find "$ARCHIVE_DIR" -name "*姓名*" 2>/dev/null
   ```
   If found, read it to understand the full picture before updating.

2. **Update archive status** — change `status:` frontmatter and `updated:` date:
   ```python
   # Use patch or Python to change:
   #   status: 面试中 → status: 已淘汰
   #   updated: YYYY-MM-DD → updated: <today>
   ```

3. **Append reason to 备注** — add a dated note:
   ```
   - YYYY-MM-DD: 候选人拒绝 Offer，已淘汰
   ```

4. **Update 面试时间表.md** — find the candidate's row and change status + note:
   - **Anchor on the candidate's section header** (e.g., `## 金仁操`) — never match on row content alone, as multiple candidates may share the same date/status values
   - Change `状态` column from `已安排`/`面试中` to `已淘汰`
   - Change `备注` column to the reason

5. **Check 入职时间表.md** — if the candidate has an onboard timeline, mark it as cancelled:
   ```python
   # Change status column to "已取消" and add note
   ```

### Example: 金仁操 refused offer

This session's real example:

**Archive update:**
```
status: 面试中 → status: 已淘汰
updated: 2026-06-04 → updated: 2026-07-03
备注追加: - 2026-07-03: 候选人拒绝 Offer，已淘汰
```

**面试时间表 update:**
```
| 一面 | 2026-06-04 | 14:00 | [待补充] | [待补充] | 已安排 | 一面 |
→
| 一面 | 2026-06-04 | 14:00 | [待补充] | [待补充] | 已淘汰 | 候选人拒绝 Offer |
```

### Pitfall: Don't forget the 入职时间表
If the candidate was in the onboarding pipeline (had an entry in `入职时间表.md`), failing to update it leaves a stale "待入职" record. Always check and update all three files.

---

## Feature 6: Build Candidate Archive

**Trigger:** User asks to build or update a candidate's archive file.

### Archive File Format (`候选人档案/<姓名>.md`)

```markdown
---
name: [候选人姓名]
status: [状态: 面试中/待入职/已入职/已淘汰]
tags: [test|algo|...]
created: [YYYY-MM-DD]
updated: [YYYY-MM-DD]
---

# [候选人姓名] 档案

## 基本信息
- **姓名:** [姓名]
- **应聘岗位:** [岗位]
- **简历路径:** `...`
- **简历归档时间:** YYYY-MM-DD

## 面试记录

### 一面 (YYYY-MM-DD)
- **面试官:** [姓名]
- **评价:** 
- **结果:** 通过/未通过

### 二面 (YYYY-MM-DD)
- ...

## 综合反馈
[多轮面试的综合评价，优势与不足]

## 入职时间线
| 阶段 | 日期 | 内容 | 状态 |
|------|------|------|------|
| Offer | YYYY-MM-DD | 发送Offer | ✓ |

## 备注
[其他重要信息]
```

### Workflow

> **⚠️ Prerequisite: Always move resume to RESUME_DIR FIRST.** The archive must record the official path, not a Downloads path. Never create an archive while the resume still lives in Downloads.

1. **Move resume first** — check all three locations in order:
   ```bash
   # Already in RESUME_DIR?
   find "$RESUME_DIR" -type f \( -iname "*金仁操*" -o -iname "*jinrencao*" \) 2>/dev/null
   # In Downloads?
   find "$DOWNLOADS_DIR" -type f \( -iname "*金仁操*" -o -iname "*jinrencao*" \) 2>/dev/null
   ```
   If found in Downloads → move to RESUME_DIR before proceeding:
   ```bash
   mv "/mnt/c/Users/liuch/Downloads/金仁操*.pdf" "$RESUME_DIR/"
   ```
   If found in RESUME_DIR → use it directly.

2. Check if archive already exists:
   ```bash
   find "$ARCHIVE_DIR" -name "*金仁操*" 2>/dev/null
   ```

3. If exists, read it and update with new information (preserve existing content, only add new sections/rows).

4. If not, create new archive file. **The resume path in the archive MUST be the RESUME_DIR path** — never reference a Downloads path.

5. Always update the `updated:` field.

**Wrong — archive points to Downloads:**
```
- **简历路径:** `/mnt/c/Users/liuch/Downloads/金仁操.pdf`   ← WRONG
```

**Right — archive points to RESUME_DIR:**
```
- **简历路径:** `/mnt/c/Users/liuch/My Documents/warpdriveai/制度/招聘/简历/金仁操.pdf`  ← CORRECT
```

---

---

## meeting-record: 会议记录管理

记录和归档会议笔记、生成纪要、追踪待办事项。

### File Paths

```bash
MEETING_DIR="/mnt/c/Users/liuch/My Documents/warpdriveai/meeting_record"
INDEX_FILE="/mnt/c/Users/liuch/My Documents/warpdriveai/meeting_record/会议索引.md"
```

所有路径含空格 — **始终加引号**。

### 模板

```markdown
# [YYYY-MM-DD] 会议主题

## 基本信息
- **日期:** YYYY-MM-DD
- **时间:** HH:MM - HH:MM
- **地点/形式:** 线下/线上
- **参会人:** 张三, 李四
- **主持人:** [姓名]
- **记录人:** [姓名]

## 会议议程
1. [议程项1]

## 讨论内容
### 1. [议程项1]
[讨论内容]

**结论:**
- [结论1]

## 会议决议
- ✅ [决议1]

## 待办事项 (Action Items)

| # | 事项 | 负责人 | 截止日期 | 状态 |
|---|------|--------|----------|------|
| 1 | [事项] | @姓名 | YYYY-MM-DD | ⬜ 待办 |

## 下次会议
- **时间:** [日期时间]
- **待确认议题:** [议题列表]
```

### Workflows

1. **创建会议记录**: 确认字段 → `mkdir -p` 目录 → `write_file` 生成 `YYYY-MM-DD_简短主题.md` → 更新 `会议索引.md`
2. **记录讨论**: 识别当前会议文件 → 添加内容到对应章节 → 用 `patch` 或 Python 插入
3. **完成并归档**: 检查完整性 → 提示缺失章节 → 更新索引状态
4. **查找历史会议**: `grep -rl "关键词" "$MEETING_DIR"` 或 `ls -t` 按日期查找
5. **更新待办状态**: 用 `patch` 将 `⬜ 待办` 改为 `✅ 已完成` / `🔄 进行中` / `❌ 已取消`

### 索引文件格式

`会议索引.md`:
```markdown
| 日期 | 主题 | 文件 | 状态 |
|------|------|------|------|
| 2026-04-30 | 产品评审 | [2026-04-30_产品评审.md](./2026-04-30_产品评审.md) | ✅ 已完成 |
```

### 约定

- 文件名: `YYYY-MM-DD_主题关键词.md`
- 日期格式: 始终 `YYYY-MM-DD`
- 参会人: Action items 中用 @ 前缀标识责任人
- 状态值: `📝 待完成` | `✅ 已完成` | `📅 已归档`
- 编码: UTF-8

---

## Conventions

- **Candidate name matching:** Always search with both Chinese characters and pinyin variants
- **Resume file types:** Support `.pdf`, `.docx`, `.doc`
- **Status values:** `简历待归档` | `面试中` | `待发Offer` | `待入职` | `已入职` | `已淘汰`
- **Tag values:** `test` (测试类岗位) | `algo` (算法/框架/AI研发类岗位) | 其他按岗位实际标注
- **File encoding:** Always UTF-8 for all markdown files
- **Paths:** Always quote paths with spaces — use `"/path/with spaces/"` syntax

---

## Feature 8: Delete Candidate from Archive

**Trigger:** User says "del [某人] from archive", "删除[某人]", "移除[某人]".

When a candidate needs to be permanently removed (not just status change to 已淘汰), **two files must be updated**:

| # | File | Action |
|---|------|--------|
| 1 | `候选人档案/<姓名>.md` | Delete the file |
| 2 | `面试时间表.md` | Remove the candidate's section |

### Step-by-step

1. **Delete the archive file:**
   ```bash
   rm "$ARCHIVE_DIR/<姓名>.md"
   ```

2. **Remove from 面试时间表.md** — find the section from `## 姓名` through the next `---` and remove it:
   ```python
   import re
   with open(schedule_path, "r", encoding="utf-8") as f:
       content = f.read()
   start = content.find("## 姓名")
   if start >= 0:
       end = content.find("\n---\n", start)
       if end >= 0:
           content = content[:start] + content[end+5:]
       else:
           # Section at end of file without trailing ---
           content = content[:start]
       with open(schedule_path, "w", encoding="utf-8") as f:
           f.write(content)
   ```

### Pitfall: Adjacent sections without `---` separator
Some candidate sections in `面试时间表.md` lack a trailing `---` line between them. When deleting such a section, you may accidentally merge into or delete the next candidate's section. **Always verify the file after deletion.** Read the file back, check that no other candidate's rows were removed or mangled.

If you find an adjacent section was damaged, reconstruct it by re-inserting the lost candidate's section header + table.

---

## Feature 9: Bulk Archive Creation from Resumes

**Trigger:** User asks to create archives for all unarchived resumes, or "build archive for all resumes".

### Workflow

1. **List all resume files and existing archives:**
   ```bash
   find "$RESUME_DIR" -type f 2>/dev/null | sort
   find "$ARCHIVE_DIR" -name "*.md" 2>/dev/null | sort
   ```

2. **Determine file creation date** — use filesystem ctime (creation time on Windows/WSL), not mtime:
   ```bash
   python3 -c "
   import os, datetime
   for f in sorted(os.listdir('$RESUME_DIR')):
       fpath = os.path.join('$RESUME_DIR', f)
       if os.path.isfile(fpath):
           ctime = os.stat(fpath).st_ctime
           dt = datetime.datetime.fromtimestamp(ctime)
           if dt.year == 2026:
               print(f'{dt.strftime(\"%Y-%m-%d\")} | {f}')
   "
   ```

3. **Extract candidate info from filename.** Structured filenames encode role, city, salary, name, experience:
   ```
   【大模型深度学习算法专家_上海 45-75K】田梦歌 6年.pdf
   → role=大模型深度学习算法专家, city=上海, salary=45-75K, name=田梦歌, exp=6年
   ```
   Regex: `【(.*?)_(.*?)\s+(.*?)】(.*?)\s+(\d+年|应届生)`

   Extract name from filename:
   ```python
   import re
   m = re.search(r'【.*?】(\S+?)(?:\s+\d+年|应届生|\(|\.)', filename)
   name = m.group(1) if m else filename.split('.')[0]
   ```

4. **Determine tag from role** (extracted from filename):
   - 含"测试" → `test`
   - 含"算法"、"框架"、"AI"、"深度学习"、"大模型"、"高性能计算"、"分布式"、"软件研发"、"云平台" → `algo`
   - 金融工程/前端/其他 → ask user

5. **Read PDF for ambiguous filenames** — use pypdf metadata + first-page text to determine role:
   ```python
   import pypdf
   reader = pypdf.PdfReader(resume_path)
   meta = reader.metadata
   text = reader.pages[0].extract_text()[:500] if reader.pages else ""
   # Look for role indicators: 岗位, 应聘, 求职意向, 职位
   ```

6. **Create archive in bulk:**
   ```python
   def archive_content(name, role, resume_path, tag):
       return f"""---
   name: {name}
   status: 简历待归档
   tags: [{tag}]
   created: {today}
   updated: {today}
   ---

   # {name} 档案

   ## 基本信息
   - **姓名:** {name}
   - **应聘岗位:** {role}
   - **简历路径:** `{resume_path}`
   - **简历归档时间:** {today}

   ## 备注
   - {today}: 简历归档
   """
   ```

7. **Verify** — check count of archives vs resumes, confirm no duplicate or missing entries.

### Pitfall: File ctime vs mtime
On WSL (the host environment), `stat --format='%w'` may return `?` for birth time. Use Python's `os.stat().st_ctime` — on Windows/WSL this reflects creation time. When user says "created this year", filter by calendar year 2026.

### Pitfall: .doc files are not .docx
Legacy `.doc` files cannot be extracted by zipfile-based parsers. Treat as opaque — use only filename for info.

### Pitfall: Ask before guessing
When filename and PDF text are both ambiguous about role, **ask the user** rather than guessing.

---

## Feature 10: 每日面试提醒 (cron 21:00)

每晚 21:00 检查 `面试时间表.md`，推送未来 7 天内的面试安排。

### 规则

1. 先 `date "+%Y-%m-%d"` 取今天；窗口 = 今天 ~ 今天+7 天（含今天）。
2. 纳入条件：`状态` 不属于 `已完成` / `已淘汰`，且日期落在窗口内。
3. 分组顺序：**今天** → 其余按日期升序，标题写 `YYYY-MM-DD (X天后)`。
4. 面试官/形式/轮次为 `[待补充]` 时原样输出，不要猜测。
5. 窗口外但临近（今天+8~10 天）的安排，可在末尾一行「窗口外预告」提示，避免下周漏看。
6. 已过期且状态未更新的记录单独归入 **「⚠️ 已过期未更新」** 段：近 7 天内的（面试刚过、缺反馈）优先列出并标注「面试结果待更新」；8–30 天内的逐条列出并标注「已过 N 天 → 面试结果待更新」；超过 30 天的只汇总人数+最早日期，避免每天刷屏。
7. 窗口内无安排时输出「未来7天内无面试安排」，但仍需附上过期未更新段。

### 注意

- 表格里同一日期可能有多名候选人，按候选人分节读取，不要合并成一行。
- 候选人档案（`候选人档案/<姓名>.md`）只用来补充「应聘岗位/求职意向」，档案缺失不影响提醒发出。
- **cron 模式限制:** `execute_code` 在 cron 下被 BLOCKED（无用户批准），日期计算/文本处理改用 `terminal` + `python3 - <<'EOF'` heredoc；`read_file`、`terminal`、`patch` 均正常。
- **"今天" 的场次在 21:00 执行时多已结束**：仍列在「今天」段，但加注「已过 → 面试结果待更新」，不要误标为未来安排。
- **状态为 `已取消` 的记录**不计入提醒，但若备注写「改期待定」，在当天段落末尾用一行注明，避免遗漏。若原定日期已过、不在窗口内，则在「⚠️ 已过期未更新」段末尾加一行「已取消待确认：<姓名>（原 <日期> <轮次> 已取消，备注…）」，不要丢失。
- **非标准状态值**：表里可能残留历史脏状态（如 `⚠️ 已逾期近一年，需确认是否仍有效`）。判断「非已完成/已淘汰/已取消」时用**排除法**（只要不是这三种就算未完成），不要用白名单枚举，否则这类行会漏掉。
- **窗口边界**：窗口 = 今天 ~ 今天+7 天（含两端）；`delta = (日期 - 今天).days`，`delta==0` 归「今天」段，`delta==7` 仍算窗口内，`delta==8` 起属窗口外预告。

---

## Feature 11: 每周二入职提醒 (cron 周二 10:00)

每周二 10:00 检查 `入职时间表.md`，推送未来 7 天内入职的候选人。

### 规则

1. 先 `date "+%Y-%m-%d"` 取今天；窗口 = 今天 ~ 今天+7 天（含两端）。
2. 只纳入 `入职时间表.md` 中状态为 `已安排` 且入职日期在窗口内的候选人。
3. 每位候选人输出：姓名、入职日期（含周几）、距入职天数、应聘岗位（从 `候选人档案/<姓名>.md` 的「应聘岗位」补充）、注意事项 checklist（照抄时间表里的未勾选项，不替用户勾选）。
4. 窗口内无候选人时输出「本周无待入职候选人」，但仍附过期未更新段。
5. 已过期且状态仍为 `已安排` 的，归入「⚠️ 已过期未更新」表格：候选人 | 入职日 | 已过 N 天 | 当前状态（注明时间表与档案是否矛盾）。
6. 窗口外临近（8~14 天）的候选人用一行「窗口外预告」列出姓名+日期+天数。
7. 非 `已安排` 但仍在流程中的（待发Offer / 日期待定）在末尾一行提示，不计算天数。

### 注意

- `入职时间表.md` 的状态与 `候选人档案/<姓名>.md` 的 `status` 可能不一致（如时间表仍「已安排」而档案已「已入职」/「待入职」），两者都要核对并在报告中指出。
- 档案缺失时只用时间表信息，不阻断提醒。
- cron 模式 `execute_code` 被 BLOCKED，日期计算用 `terminal` + `python3 - <<'EOF'` heredoc。

---

## Important Safeguards

### Always verify current date before writing dates
Run `date "+%Y-%m-%d"` before every file write that involves dates. System clocks vary between environments — never assume the date.

### Safe patching — anchor on unique context
When updating a section in `面试时间表.md` (which has multiple candidates in one file), always anchor patches on the candidate's name section header. For example, instead of just patching `| 一面 | 2026-04-23 |`, include the surrounding `## 顾婧` header so the patch is unambiguous and won't accidentally affect another candidate's row.

Wrong (matches all rows with that date):
```
old_string = "| 一面 | 2026-04-23 |"
```
Right (anchored to one candidate):
```
old_string = "## 顾婧\n\n| 轮次 | 日期 | ...\n| 一面 | 2026-04-23 |"
```

### Resume-first rule (non-negotiable)
When creating a candidate archive, **the resume MUST already be in RESUME_DIR** before creating the archive. If it is found in Downloads, move it first — the archive must never record a Downloads path.

### Never fabricate or infer information
Only record what the user explicitly tells you. Do not invent names (candidates, interviewers), dates, times, formats, or any other details — even if they seem like reasonable guesses. If the user did not provide it, mark it as `[待补充]`. This applies to:
- Interviewer names
- Interview dates, times, formats
- Candidate background or resume content
- Interview feedback or evaluations
- Any relationship between candidates and interviewers

When in doubt, leave it blank rather than fill it in.

### Resume PDF extraction
If `pdftotext` is unavailable, use `pypdf`:
```python
import pypdf
reader = pypdf.PdfReader("/path/to/resume.pdf")
for i, page in enumerate(reader.pages):
    print(f"--- Page {i+1} ---")
    print(page.extract_text())
```
Install with: `pip install pypdf -q`

Note: Some PDFs may have font encoding issues in extracted text — key data (education, experience, projects) usually remains readable even if decorative text is garbled.

**When pypdf returns garbled/unreadable text**, check PDF metadata for candidate info — this works even when body text is corrupted:
```python
import pypdf
reader = pypdf.PdfReader("/path/to/resume.pdf")
meta = reader.metadata
print("Title:", meta.get('/Title', 'N/A'))       # e.g. "金仁操 · 大模型框架开发工程师"
print("Author:", meta.get('/Author', 'N/A'))     # e.g. "Adonis Jim"
print("CreationDate:", meta.get('/CreationDate', 'N/A'))
```
Filename often contains key signals: `【AI框架开发工程师_上海 35-65K】金仁操 5年.pdf` → role=AI框架开发工程师, city=上海, salary=35-65K, name=金仁操, exp=5年.
- **Confirmation:** Always confirm before moving files or overwriting existing archive entries

---

## Feature 7: Batch Tag Candidates (test / algo)

**Trigger:** User asks to add/retrieve tags for all candidates, or says "给所有候选人打标签".

Tags classify candidates by role type:
- `test` — 测试类岗位（测试工程师、测试开发、QA等）
- `algo` — 算法/框架/AI研发类岗位（算法工程师、框架开发、AI推理优化等）

### Workflow

1. **List all archives and all resumes:**
   ```bash
   find "$ARCHIVE_DIR" -name "*.md" 2>/dev/null | sort
   find "$RESUME_DIR" -type f 2>/dev/null | sort
   ```

2. **Read each archive's frontmatter** to determine tag. Use filename + archive content as signal:
   - 岗位含"测试" → tag: test
   - 岗位含"算法"、"框架"、"AI"、"深度学习"、"大模型" → tag: algo
   - 前端/软件开发校招 → ask user (may not fit test/algo)
   - 档案中岗位为 [待补充] → ask user

3. **Update archive frontmatter** by adding `tags: [test]` or `tags: [algo]` line after `status:`.

4. **If candidate has a resume but no archive:** ask user whether to create archive + tag.

5. **If unsure about any candidate:** list them and ask user to specify, don't guess.

### Example

Batch update pattern (Python):

```python
# Read archive, add tags line after status: line in frontmatter
fpath = "/path/to/archive.md"
with open(fpath, "r", encoding="utf-8") as f:
    content = f.read()
# Insert tags: [test] after the status: line
content = content.replace("status: 已入职\n", "status: 已入职\ntags: [test]\n")
with open(fpath, "w", encoding="utf-8") as f:
    f.write(content)
```
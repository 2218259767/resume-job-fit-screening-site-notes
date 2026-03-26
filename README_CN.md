# resume-job-fit-screening-site-notes

这是 `resume-job-fit-screening` 的**社区站点知识库**。  
你可以把它理解成一句话：

**一个人搞定一个招聘站，全社区都能复用。**

## 这个仓库是干什么的

不同公司的官网招聘站，接口结构、参数、详情页规则、签名方式都可能不一样。  
如果每个人都自己重复踩坑，时间会浪费得非常夸张。

所以这个仓库专门拿来放：

- 公开可复用的站点接入说明
- 已验证可工作的抓取方式
- 统一格式的 `site-note`
- 自动同步所需的 `index.json`

它和 skill 主仓库是拆开的：

- `resume-job-fit-screening`
  - 放技能逻辑、脚本、模板
- `resume-job-fit-screening-site-notes`
  - 放站点接入说明和索引

这样做的好处很明显：

- 某个站点修好了，不用等 skill 主体重新发版
- 贡献者只改 site-note 就能帮助更多人
- 普通用户可以直接同步最新 note，不用重新安装 skill

## 普通用户需要关心这个仓库吗

通常**不需要单独操作很多**。

如果你只是想使用 skill，最简单的方法是把两个仓库链接发给 Codex：

```text
请帮我安装这个 skill，并启用社区 site-notes：
https://github.com/2218259767/resume-job-fit-screening
https://github.com/2218259767/resume-job-fit-screening-site-notes
```

启用后，skill 就可以自动从这个仓库同步公开站点说明。

## 这个仓库能带来什么价值

它的价值不是“多一个 Markdown 仓库”，而是：

- 让社区已经验证过的站点方法可以直接复用
- 减少重复逆向、重复抓包、重复试错
- 让 skill 越用越强，而不是每个人本地各自为战

换句话说：

**你贡献的不只是一个文件，而是别人少踩的几十分钟到几小时坑。**

## 当前已支持的站点

目前公开可同步的站点包括：

- 美团 `meituan`
- 快手 `kuaishou`
- 飞书招聘站 `feishu`
- 字节跳动 `bytedance`
- 小红书 `xiaohongshu`
- 阿里巴巴 `alibaba`

后续可以继续扩展。

## 仓库结构

```text
.
├── index.json
├── site_notes/
│   ├── alibaba.md
│   ├── bytedance.md
│   ├── feishu.md
│   ├── kuaishou.md
│   ├── meituan.md
│   └── xiaohongshu.md
├── README.md
├── README_CN.md
├── LICENSE
└── .gitignore
```

## `index.json` 是干什么的

`index.json` 是给 skill runtime 用的索引文件。  
skill 会先读取它，再决定需要同步哪些 note。

每条记录通常包含：

- `site_slug`
- `path`
- `sha256`
- `content_version`
- `verified_at`
- `public_safe`
- `access_mode`
- `method_type`

## 如何重新生成 `index.json`

使用 skill 仓库里的脚本：

```bash
python ~/.codex/skills/resume-job-fit-screening/scripts/build_site_note_manifest.py \
  ./site_notes \
  --output ./index.json
```

## 贡献者怎么参与

如果你搞定了一个新站点，或者修好了现有站点，建议流程是：

1. 先在本地验证它确实可用
2. 确认它是公开可复现的方法
3. 用统一模板整理成 `site-note`
4. 跑校验脚本
5. 重建 `index.json`
6. 提交 PR

### 校验命令

```bash
python ~/.codex/skills/resume-job-fit-screening/scripts/validate_site_note.py \
  ./site_notes/<site_slug>.md
```

### 更新索引命令

```bash
python ~/.codex/skills/resume-job-fit-screening/scripts/build_site_note_manifest.py \
  ./site_notes \
  --output ./index.json
```

## 什么内容可以进这个仓库

可以：

- 公开接口说明
- 可复用请求体结构
- 详情页规则
- 字段映射
- 分页、签名、参数等已验证结论

不可以：

- Cookie 原值
- token
- 私人 header
- 登录态信息
- 只能靠个人会话复现的方法

一句话标准：

**只收“公开、安全、可复现”的方法。**

## 用户如何接入这个仓库

如果你想手动启用这个站点库，可以这样配置：

```bash
python ~/.codex/skills/resume-job-fit-screening/scripts/init_runtime.py \
  --registry-enabled true \
  --registry-manifest-url https://raw.githubusercontent.com/2218259767/resume-job-fit-screening-site-notes/main/index.json \
  --registry-notes-base-url https://raw.githubusercontent.com/2218259767/resume-job-fit-screening-site-notes/main/
```

之后，skill 就可以同步这里的公开 note。

## 相关仓库

- Skill 主仓库：
  - `https://github.com/2218259767/resume-job-fit-screening`
- 社区站点说明仓库：
  - `https://github.com/2218259767/resume-job-fit-screening-site-notes`

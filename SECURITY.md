# Security and confidentiality · 安全与保密

ReviewLens ships instructions, documentation and fictional exercises. It has no hosted component or automatic update channel. Its instructions guide the current assistant. They cannot enforce isolation, authorize AI assistance or guarantee deletion.

ReviewLens 仅包含说明、文档和虚构练习。项目没有托管服务或自动更新通道。Skill 不能取得稿件授权、强制隔离或保证删除数据。

## If something goes wrong · 发现异常时

1. Stop the affected workflow. Do not repeat a disclosure to demonstrate it. 停止相关操作，不要为了复现而再次发送敏感内容。
2. Use your own incident process to assess any exposure. Avoid adding content to the project while investigating. 按所在机构的要求处理，不把原始材料放进仓库。
3. Prepare a minimal fictional reproduction. Include the version, affected instruction, expected behavior and observed action. 只用虚构样例说明版本、规则、预期行为和实际动作。
4. Use a verified private maintainer channel if one is available. GitHub Issues are public. If no private route exists, keep sensitive details offline. 安全问题请通过已核实的私密渠道联系维护者。GitHub Issues 公开可见。没有可靠私密渠道时，保留本地记录，不要公开敏感细节。

Never post a manuscript, review, reply, conversation export, screenshot, credential, submission identifier, path or institutional detail in an issue or example. Even a short query or log line may identify a confidential assignment.

不要在公开反馈、示例或提交记录中附上论文、评语、回复、聊天记录、截图、密钥、投稿编号、本地路径或机构线索。短查询和日志也可能暴露稿件身份。

## For maintainers · 维护者须知

Keep the distribution separate from research workspaces. Review every new file and the staged diff. The repository's ignore rules allow only named preview files by default. They cannot detect a private paragraph pasted into an approved file, remove tracked data or prevent forced additions. Avoid symlinks and unreviewed executable content.

保持发布目录与科研材料分离。白名单只能减少误加入新文件的风险，不能识别已放行文件中的敏感段落，也无法清理历史或阻止强制加入。请逐一检查文件及变更内容。

[Privacy and safe alternatives · 保密规则与替代方案](docs/privacy.md) · [Release review · 发布检查](docs/release-checklist.md)

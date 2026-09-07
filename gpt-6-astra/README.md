# Private House Code — GPT-6 Astra 适配版

更新日期：2026-09-07。

这版从 v2.5 精简而来，给 Astra 留出实现判断的空间，同时明确私宅级要求：完整做好当前功能，保持结构简单，让设计、测试、哈希和审批步骤各有实际用途。

主要调整是合并重复约束、缩短规则清单，并明确相关检查通过后的结束条件。真实安全、权限、数据完整性和项目契约继续保留。

**验证状态：尚未进行 Astra 行为测试或对照评测。** 这是提示词适配更新，不承诺已验证的质量、速度或费用收益。仓库原有测试报告和约 47.9% 的余额代理指标降幅来自 GPT-5.6 Sol High，不能用于说明本版效果。

安装时，把本目录的 `SKILL.md` 放入所用工具支持的 `private-house-code` 技能目录。它是自包含版本，不需要旧版的校准参考文件。与根目录 v2.5 二选一安装，避免同时加载两版规则；安装前保留好自己的本地定制。

## English

This adaptation shortens v2.5 for GPT-6 Astra. It keeps the private-house expectations: complete the requested work, use a simple implementation, and keep design and verification proportionate to actual needs. It consolidates repeated rules and makes the stopping condition for verification explicit while preserving real boundaries and project contracts.

**No Astra behavioral tests or paired evaluation have been run for this adaptation.** No quality, speed, or cost improvement is claimed as measured. Existing GPT-5.6 Sol High results, including the roughly 47.9% balance-proxy reduction, do not establish this version's performance.

Install this self-contained `SKILL.md` in your host's `private-house-code` skill directory. Choose either this version or root v2.5, and preserve any local customizations before replacing an installed copy. The v2.5 calibration references are not needed by this version.

The adaptation draws on the [official GPT-6 Astra prompting guidance](https://developers.openai.com/api/docs/guides/latest-model#prompting-best-practices), consulted on 2026-09-07, and this project's existing engineering principles.

Created and maintained by [See-Sol-Lab](https://github.com/See-Sol-Lab). See the repository [license](../LICENSE).

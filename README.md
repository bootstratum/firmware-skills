# firmware-skills

面向 BIOS/固件开发的 AI Agent skills 与 playbooks。

本仓库是 [Bootstratum](https://github.com/bootstratum)（启动层）的 skills 主仓库，由 [Blue T-Rex](https://github.com/BlueT-Rex) 发起维护。

**内核之前 / Before the kernel.**

## 为什么要有这个仓库

一线 BIOS 工程师很少接触 AI，也缺少专门面向固件开发的 Agent 工具和 skill。这里会把可复用的技能、排查步骤和 playbook 开源出来，让 Agent 能真正帮上固件开发的忙。

教程正文在 [firmware-tutorials](https://github.com/bootstratum/firmware-tutorials)。前 12 个月的 playbooks 也放在本仓库，不再单独开一个空仓库。

## 计划中的第一个 skill

`edk2-boot-debug`：解析串口/启动日志，判断所处阶段和可能模块，并覆盖常见失败（ASSERT、死循环、unsatisfied depex、protocol not found、复位循环、status codes）。

具体 skill 规范仍在准备。

## 许可

本仓库默认采用 [Apache License 2.0](LICENSE)。

## 参与

见 [CONTRIBUTING.md](CONTRIBUTING.md)。安全问题请按 [SECURITY.md](SECURITY.md) 报告。

---
title: "GitHub Actions 的成本花在哪里？"
description: "从 ICSE 2024 的实证数据看 GitHub Actions 的 Runner 用量，再用 GitFinOps 追踪到具体工作流和 Job。"
date: 2026-11-28
draft: false
tags: [GitHub Actions, CI, FinOps]
---

**简体中文** | [English](/en/2026-11-28-github-actions-cost-breakdown/)

假设你给一个 PR 推了一次代码，8 分钟后检查结束。这次检查用了多少 Runner 时间？

点开这次运行，里面有三个同时开始的 Job。Linux 跑了 8 分钟，Windows 跑了 6 分钟，macOS 跑了 5 分钟。三个 Runner 加起来用了 `8 + 6 + 5 = 19` 分钟。要算费用，还得把每个 Job 的时长和对应的 Runner 费率放在一起看。

AI 生成代码快了，一天里能做的改动也更多。如果这些改动变成更多 PR，或者在同一个 PR 上多推几次代码，CI 也可能多跑。按刚才那条检查算，多跑 5 次就多用 `5 × 19 = 95` 分钟 Runner 时间。这些额外的分钟进入计费后，Actions 账单也会跟着涨。

要解释账单为什么涨，我会先找出开销最大的工作流，再看它是跑得更勤了，还是每次跑得更久了。

<!--more-->

## 哪些运行用掉了最多的时间？

Islem Bouzenia 和 Michael Pradel 在 ICSE 2024 发表的论文分析了 952 个开源仓库的约 130 万次工作流运行，数据从 2020 年 9 月到 2023 年 2 月。论文把一次运行里各个 Job 占用虚拟机的时长加起来，称为 VM 用时。 [论文 §3](https://software-lab.org/publications/icse2024_workflows.pdf#page=3)

作者以月均 2,000 VM 分钟为分界，把超过这个数字的仓库划到付费档。按论文采用的历史计费模型扣掉免费分钟后，这组仓库平均每年的计算支出估计是 504 美元。 [论文 §4.1](https://software-lab.org/publications/icse2024_workflows.pdf#page=4)

付费档的 VM 用时里，Pull Request 触发的工作流占 **50.7%**，Push 占 30.9%，定时运行占 15.5%。论文能按名称归类的付费档 Job 中，测试占 VM 用时的 54.6%，构建占 36.6%，加起来是 **91.2%**。 [论文表 1 和表 2](https://software-lab.org/publications/icse2024_workflows.pdf#page=5)

付费档有 **17.4%** 的工作流运行以失败告终，这些运行用掉了 **30.9%** 的 VM 用时。回到开头的例子，假如 macOS 的 Job 在第 5 分钟失败，Linux 和 Windows 的 Job 照常跑完，这次失败运行仍然会记上三个 Job 的 19 分钟。看到失败用时高，我会先打开运行记录，查是哪个 Job 失败了，其他 Job 各用了多久。 [论文表 3](https://software-lab.org/publications/icse2024_workflows.pdf#page=6)

## 顺着一条工作流查到 Job

GitFinOps 团队看到 AI 加快了代码产出，GitHub 支出也在上涨。他们因此做了一个工作台，可以把 Actions 开销查到具体的工作流和 Job。 [GitFinOps 官网](https://gitfinops.com/zh-cn/)

先给选定的仓库授权只读 GitHub App，再打开采集。从这时起，GitFinOps 用 Webhook 和 REST API 收集新的执行记录，同时读取当前的缓存与制品清单。 [GitFinOps 接入文档](https://gitfinops.com/docs/)

费用估算用的是已完成 Job 的执行时长和保存的 Runner 费率。工作区可以按仓库和工作流汇总，再往下看具体 Job。我会从费用较高的工作流点进去，比较这几次运行用了哪些 Runner，再看同一个 Job 跑了多少次。

GitFinOps 会标记费率未知的 Job。比较两个工作流的费用前，可以先检查这里有没有缺值。要核对实付金额，再找 GitHub 同一账期的用量报告。 [GitFinOps 成本明细说明](https://gitfinops.com/github-actions-cost/)

{{< figure
    src="/images/gitfinops/cost-trend.webp"
    link="/images/gitfinops/cost-trend.webp"
    align="center"
    width="640"
    alt="GitFinOps 工作台折线图，展示 11 月 1 日至 26 日的费用变化。"
    caption="示例工作区在 11 月 1 日至 26 日的执行费用估算为 642 美元。 [GitFinOps 官网预览](https://gitfinops.com/zh-cn/)"
>}}

## 定时构建一定要每小时跑吗？

假设一个定时构建每小时跑一次，每次只有一个 6 分钟的 Job。它一天要用 `24 × 6 = 144` 分钟。下游每天只取一次制品，这 24 次构建都用得上吗？

我会到 GitFinOps 工作台打开这条定时构建的运行记录，再跟维护者确认它是否还承担别的检查。要是这条工作流只为下游生成制品，可以在 GitHub 把计划改成每天一次。回到工作台记录改动和基线，等有了可比的运行记录，再一起看 Job 总分钟数、运行次数和成功率，也看看下游能否按时取到制品。 [GitFinOps 变更跟踪说明](https://gitfinops.com/github-actions-optimization/)

工作台按最近 7 天的记录找定时执行、重跑和短 Job，失败和长尾 Job 看最近 24 小时。同一个 Job 命中多条规则时，候选执行时长只算一次。缓存和制品也能查，分别看最后访问时间和创建时间，再判断这些文件还要留多久。 [GitFinOps 优化说明](https://gitfinops.com/github-actions-optimization/)

{{< figure
    src="/images/gitfinops/optimization-opportunities.webp"
    link="/images/gitfinops/optimization-opportunities.webp"
    align="center"
    width="640"
    alt="GitFinOps 工作台的优化机会面板，列出 Actions 执行、缓存和制品三类待核查项目。"
    caption="示例工作台标记了待核查的 120 分钟 Actions 执行、2.4 GiB 缓存和 4.8 GiB 制品。 [GitFinOps 官网预览](https://gitfinops.com/zh-cn/#features)"
>}}

论文还按付费档中启用了相应机制的工作流估算了降幅。自定义超时节省了 8.1% 的 VM 用时。新运行触发时取消被替代的旧运行，估算节省 4.1%，使用缓存节省 3.4%。如果查到的是经常卡住的 Job，我会先看它成功时通常跑多久，再核对出错的那一步，决定超时设多少。 [论文表 4](https://software-lab.org/publications/icse2024_workflows.pdf#page=7)

## 收到预算提醒后，去哪里查？

GitFinOps 的 Pro 和 Team 工作区可以设一笔月度预算。GitFinOps 按 UTC 自然月累计已完成且费率已知的 Job 费用估算，到预算的 50%、80% 和 100% 时，给已验证的邮箱发提醒。 [GitFinOps 月度预算说明](https://gitfinops.com/github-cost-governance/)

{{< figure
    src="/images/gitfinops/monthly-budget.webp"
    link="/images/gitfinops/monthly-budget.webp"
    align="center"
    width="640"
    alt="GitFinOps 工作区的月度预算进度条，显示提醒邮箱已验证。"
    caption="示例工作区的执行费用估算为 1,600 美元，达到 2,000 美元月预算的 80%。 [GitFinOps 官网预览](https://gitfinops.com/zh-cn/#features)"
>}}

收到预算邮件，我会回工作区看本月哪些仓库的费用估算最高，挑一条工作流看最近几次运行。假如开头那个 PR 每次 Push 都跑三个平台，就查一下这三个 Job 各自验证了什么。同一次提交有没有被两条工作流各测了一遍？查到这一层，才有依据去改触发条件。 [打开 GitFinOps](https://app.gitfinops.com/open)

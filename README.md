# Automation and Robotic Learning

一条面向自动化专业学生的自学路线，从控制理论和机器人学出发，走向具身智能（Embodied Intelligence）与 Physical AI。

## 学习也是一个反馈闭环

把每个阶段（Phase）的能力要求当作目标，用诊断题测出当前水平。**两者之间的差距，决定你下一步学什么。**

```mermaid
flowchart LR
    A["完成诊断题"] --> B["按知识点评分"]
    B --> C{"总分和核心项都达标？"}
    C -->|是| D["进入下一阶段"]
    C -->|否| E["只复习薄弱项"]
    E -->|换题复测| B
```

### Phase 1 示例 · 从小车到机械臂

**诊断**　用 PID 控速的小车上坡时，电机输出已达上限，车速仍低于设定值。回到平路后，车速为什么可能超过设定值？

**复习**　如果你会调 PID，却说不清原因，先看《Feedback Systems》[第 11.4 节「积分饱和」](https://www.cds.caltech.edu/~murray/books/AM08/pdf/fbs-pid_24Jul2020.pdf#page=16)。

**复测**　机械臂关节的力矩已达上限，位置误差持续为正。若 PID 从零开始积分且未做抗饱和处理，误差首次降到零时，积分项也会归零吗？

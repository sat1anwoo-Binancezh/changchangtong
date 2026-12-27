<div align="center">
  <img src="logo.svg" width="72" height="72" alt="厂厂通标志" />
  <h1>厂厂通 · ChangChangTong</h1>
  <p><strong>面向中国劳动者的工厂招聘、口碑与权益平台</strong></p>
  <p>
    <a href="https://sat1anwoo-binancezh.github.io/changchangtong/?lang=zh">体验中文原型</a>
    &nbsp;·&nbsp;
    <a href="https://sat1anwoo-binancezh.github.io/changchangtong/?lang=en">English demo</a>
    &nbsp;·&nbsp;
    <a href="#english-overview">English overview</a>
  </p>
  <p><sub>交互原型 · 模拟数据</sub></p>
</div>

## 我们为什么做厂厂通

厂厂通致力于**改善中国劳工状况、维护劳动者权益，推动中国人权事业发展**。我们从年轻求职者找工厂岗位时遇到的问题切入。工资怎么计算、加班和住宿条件如何、谁负责签合同、遇到扣薪或违规收费该找谁，这些信息在入职前就应该能看清。

我们希望降低虚假招聘、违规收费、克扣工资和黑中介欺诈带来的风险，也让守信的劳务中介凭透明的待遇和真实口碑获得更多机会。平台将岗位承诺、工厂与中介评价、纠纷处理记录放在同一条求职流程里。

## 原型现在能做什么

[![厂厂通原型首页，展示岗位、工厂口碑榜与权益中心](docs/preview.png)](https://sat1anwoo-binancezh.github.io/changchangtong/?lang=zh)

| 场景 | 可体验的功能 |
| --- | --- |
| 找岗位 | 按城市、岗位、班次和最低时薪筛选，查看薪资条件并收藏 |
| 查口碑 | 分开查看工厂和劳务中介的评分与点评，了解工时、劳动强度、车间、食宿和实发工资 |
| 核对待遇 | 模拟与中介沟通，核对保底时薪、奖励门槛、发薪日期和扣费，保存待遇单 |
| 发起投诉 | 从工厂或中介口碑榜下的权益中心选择投诉对象，记录问题并查看本机记录 |
| 切换语言 | 右上角切换简体中文和英文 |

**原型范围**　岗位、评价、资质和保证金均为模拟数据。聊天、待遇单、点评和投诉记录保存在当前浏览器，正式招聘、签约、投诉受理和赔付属于后续计划。

## 权益保障怎么设计

- **招聘承诺可追溯。** 在签约前列明用工和签约主体、工资、工时、奖金及食宿扣费。发生争议时，可以对照书面承诺与实际履行情况。
- **工厂和中介分开评价。** 工厂口碑侧重工时、工作强度和现场条件，中介口碑侧重收费、信息准确性和承诺兑现。计划为入职经历提供核验渠道，并为当事方提供申诉与复核流程。
- **签约后有维权入口。** 计划为通过平台签订劳动合同的劳动者提供证据留存和纠纷处理入口。拟议流程为提交材料、审核、双方申诉与复核。保证金及赔付机制须在正式上线前明确适用范围、触发条件和复核规则。
- **评价修改可核验。** 计划对工厂和中介点评做区块链存证，让原始版本可核验、未留痕的改动可被发现。评价内容的真实性仍由证据与人工审核判断。

## 下一步

| 阶段 | 交付目标 |
| --- | --- |
| 1 · 小范围验证 | 邀请求职者试用岗位比较与投诉流程，验证最容易遗漏的待遇条款 |
| 2 · 真实数据与审核 | 建立岗位与中介资质核验、入职点评核验、材料脱敏和申诉机制 |
| 3 · 签约与保障 | 完成签约留档、评价存证和纠纷处理流程，再验证保证金安排 |

计划向劳动者免费提供岗位比较和投诉工具，并测试向中介收取标准化岗位发布服务费。付费与口碑排名、点评展示和投诉处理保持独立。拟用 Grok API 从脱敏招聘文本中提取关键待遇条款，附上原文供人工复核。

## 本地运行

克隆或下载仓库，直接在浏览器打开 [index.html](index.html)。原型使用原生 HTML、CSS 和 JavaScript，无需安装依赖。

欢迎反馈难以核对的招聘条款、点评体验或维权入口问题。提交示例前请移除可识别个人身份的信息。 [提交反馈](https://github.com/sat1anwoo-Binancezh/changchangtong/issues/new)

## English overview

ChangChangTong is a factory jobs and reviews platform in development. Our mission is to improve labor conditions, protect workers’ rights, and advance human rights in China by helping job seekers identify deceptive recruiters, misleading offers, and labor scams.

The bilingual prototype lets workers compare pay terms, read separate reviews of factories and staffing agencies, save offer summaries, and try a simulated complaint flow. Planned features include documented employment terms, dispute review, and verifiable review history. The current demo uses synthetic data and stores activity locally.

[Try the English demo](https://sat1anwoo-binancezh.github.io/changchangtong/?lang=en)

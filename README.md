<div align="center">
  <img src="logo.svg" width="72" height="72" alt="ChangChangTong logo" />
  <h1>ChangChangTong · 厂厂通</h1>
  <p><strong>A factory jobs and worker rights platform for China</strong></p>
  <p>
    <a href="https://sat1anwoo-binancezh.github.io/changchangtong/?lang=en">English demo</a>
    &nbsp;·&nbsp;
    <a href="https://sat1anwoo-binancezh.github.io/changchangtong/?lang=zh">中文演示</a>
    &nbsp;·&nbsp;
    <a href="#中文版">中文版 README</a>
  </p>
</div>

## English

### Mission

**ChangChangTong aims to improve labor conditions, protect workers’ rights, and advance human rights in China.** We start with young people looking for factory work, including students and first-time job seekers. They should be able to see who will employ and pay them, what they can earn without bonuses, and where to turn if the offer changes after they arrive.

The platform is designed to help workers recognize deceptive recruiters, misleading listings, unlawful fees, and wage withholding. It also gives responsible staffing agencies a way to earn visibility through clear offers and a record of honoring them.

### Interactive prototype

[![English prototype showing factory jobs, agency details, factory rankings, and worker support](docs/preview-en.png)](https://sat1anwoo-binancezh.github.io/changchangtong/?lang=en)

| Section | What you can do in the demo |
| --- | --- |
| **Jobs** | Filter listings by city, shift, and minimum advertised hourly pay. Open a listing to see the base rate, bonus threshold, payday, and housing terms. Save a job or use the pay calculator to estimate what you would earn. |
| **Factories** | Browse factory rankings and open a profile. Sample worker reviews cover hours, workload, working conditions, meals, housing, and reported pay. You can save a sample review on your device. |
| **Staffing agencies** | Browse agency rankings separately from factory rankings. Open a profile to see example qualification and deposit statuses, and read reviews about fees, service, and whether the agency kept its promises. |
| **Messages** | Try a simulated chat about wages, bonuses, or housing. Open the offer summary from the conversation and save the terms you want to verify. |
| **Account** | Reopen saved jobs, conversations, unsigned offer summaries, reviews, and complaint records. |
| **Worker support** | Use the panel below either reputation ranking to choose a factory or agency, record what happened, and see the local complaint status. An offer summary also provides a route for reporting a pay discrepancy. |

**Demo status.** Listings, reviews, verification badges, and deposits are illustrative. The prototype stores interactions in the current browser. Chats and complaints are simulated, and saved offer summaries are unsigned.

### Planned worker protections

- **Written terms.** Record the contracting party, base pay, working hours, conditions for bonuses, deductions, and accommodation terms before signing. Workers can refer to those terms if actual conditions differ.
- **Independent reviews.** Keep factory conditions and agency conduct separate. Plan for verification of employment history, replies from reviewed parties, and a way to challenge moderation decisions.
- **Tamper-evident review history.** Proposed blockchain records would let readers verify a recorded version of a review and detect undisclosed edits. Evidence and human review would still be needed to assess whether a claim is true.
- **Dispute support for platform-signed contracts.** The planned workflow covers evidence submission, review, response, and appeal. Any deposit-backed remedy depends on published eligibility rules, legal review, and an operational appeals process.

### Roadmap and sustainability

| Stage | Goal |
| --- | --- |
| **1. Worker testing** | Have a small group of job seekers compare offers and try the complaint flow. Identify which terms they commonly miss. |
| **2. Verification and moderation** | Add listing and agency checks, review verification, privacy controls, and an appeals process. |
| **3. Contracts and disputes** | Build contract records, review history verification, and dispute handling. Assess any deposit and compensation process before launch. |

We plan to keep offer comparison and complaint tools free for workers and test subscriptions for agencies that publish standardized listings. Payment would have no influence over rankings, review visibility, or complaint decisions. We also plan to test whether the Grok API can extract terms from redacted job ads and attach source quotes for human review.

### Run locally and share feedback

Download or clone this repository and open [index.html](index.html) in a browser. The prototype uses plain HTML, CSS, and JavaScript. It requires no dependencies or build step.

Use GitHub Issues to report confusing listings, missing review categories, accessibility issues, or difficulties finding support. Remove names, phone numbers, and other identifying details from examples. [Open an issue](https://github.com/sat1anwoo-Binancezh/changchangtong/issues/new)

---

## 中文版

[在线体验](https://sat1anwoo-binancezh.github.io/changchangtong/?lang=zh) · [返回英文](#english)

### 项目使命

**厂厂通致力于改善中国劳工状况、维护劳动者权益，推动中国人权事业发展。** 我们从学生和初次就业的年轻求职者找工厂岗位时遇到的问题做起。求职者在出发或签约前，就应该知道谁用工、谁发薪、拿不到奖金时能赚多少，以及入职后待遇变了该找谁。

平台希望帮助劳动者识别黑中介、虚假招聘、违规收费和克扣工资等问题，也让守信的劳务中介凭透明的岗位信息和履约口碑获得更多机会。

### 交互原型

[![中文原型展示岗位、中介信息、工厂口碑榜和权益中心](docs/preview.png)](https://sat1anwoo-binancezh.github.io/changchangtong/?lang=zh)

| 板块 | 原型里可以做什么 |
| --- | --- |
| **首页招聘** | 按城市、班次和最低广告时薪筛选。点开岗位核对保底时薪、奖金门槛、发薪日期和住宿条件，收藏岗位或试算工资。 |
| **工厂口碑** | 浏览工厂口碑榜和详情。通过示例点评了解工时、劳动强度、车间环境、食宿和实发工资，也可以在本机保存一条示例点评。 |
| **中介口碑** | 单独查看中介评分、资质和保证金的模拟状态，阅读有关收费、服务和履约情况的点评。 |
| **消息** | 模拟咨询工资、奖励或食宿，从对话进入待遇核对单，保存需要确认的条款。 |
| **我的** | 查看已收藏的岗位、咨询记录、未签署待遇单、点评和投诉记录。 |
| **权益中心** | 从工厂或中介口碑榜下方选择投诉对象，记录问题并查看本机状态。待遇单也提供待遇不符的反馈入口。 |

**原型状态。** 岗位、点评、认证标识及保证金信息均为模拟。交互记录保存在当前浏览器，聊天与投诉均为演示，待遇单为未签署记录。

### 计划中的权益保障

- **书面确认待遇。** 签约前保存签约主体、保底工资、工时、奖惩条件、扣费及食宿安排。发生争议时，可以对照约定与实际待遇。
- **工厂与中介分别评价。** 工厂评价聚焦工作条件，中介评价聚焦收费与履约。计划提供入职经历核验、当事方回应、点评申诉和复核。
- **评价修改可核验。** 计划使用区块链存证，让读者能核验已留档的评价版本，发现未留痕的修改。评价是否属实仍需结合证据与人工复核判断。
- **平台签约后可申请纠纷协助。** 计划提供证据提交、核实、回应与申诉流程。保证金及赔付机制在落地前需明确适用规则、接受法律审查并建立可操作的申诉流程。

### 开发路线与运营

| 阶段 | 目标 |
| --- | --- |
| **1. 求职者试用** | 邀请小范围求职者比较岗位、操作投诉流程，找出最容易被忽略的待遇条款。 |
| **2. 核验与审核** | 建立岗位和中介核验、点评核验、隐私保护及申诉流程。 |
| **3. 签约与纠纷处理** | 建立签约留档、评价历史核验和纠纷处理流程，上线前评估保证金及赔付机制。 |

我们计划向劳动者免费提供岗位比较和投诉工具，并测试向发布标准化岗位的中介收取订阅费。是否付费与排名、点评展示、投诉处理结果保持独立。我们也计划试用 Grok API，从脱敏招聘文案中提取待遇条款，附上原文供人工核对。

### 本地运行与反馈

下载或克隆仓库，用浏览器打开 [index.html](index.html)。原型使用原生 HTML、CSS 和 JavaScript，无需安装依赖或构建。

欢迎反馈招聘信息哪里难懂、点评缺少什么维度、界面是否易用、维权入口是否好找。反馈示例请移除姓名、手机号等可识别个人的信息。 [提交反馈](https://github.com/sat1anwoo-Binancezh/changchangtong/issues/new)

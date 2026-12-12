# ♦ 方片 K · Diamond King

五个人各选一个数，谁最接近 **平均数 × 0.8**，谁就赢下这一轮。你猜全桌平均数会是 40，于是选了 32。可要是五个人都选了 32，目标值就变成了 **25.6**。

这是一款改编自《弥留之国的爱丽丝》的五人网页游戏。每人用自己的手机或电脑私密选数，服务器负责计时、结算和公布追加规则。**1～5 名真人都能开局**，空位可由策略机器人补齐。

[本地启动](#本地启动) · [远程部署](docs/DEPLOYMENT.md) · [玩法与计分](方片K/README.md) · [参与开发](#参与开发)

![五人回合结算，平均数 30，目标值 24，4 号玩家胜出](docs/screenshots/score-desktop.jpg)

**流程演示 · 第 1 轮**　五人选了 5、10、15、20 和 100。平均数是 30，目标值是 24，所以选 **20** 的 4 号获胜。演示局把 5 号的起始分设为 −9，方便第一轮就看到淘汰播报。正式对局全员从 0 分开始。

<details>
<summary><strong>知识拓展 · 美人投票</strong>　为什么第一个选 0 的人反而会输？</summary>

想象一场报纸选美比赛。你要从 100 张照片中选出 6 张，谁的选择最接近全体读者的共同偏好，谁就能得奖。你会挑自己最喜欢的，还是猜大家会挑哪几张？再想一步，其他读者也在猜大家的想法。

凯恩斯在 1936 年用这个比喻解释投资者如何揣摩市场预期。后来，经济学家用猜数字实验研究人们会往下推理几层。这类游戏常被称为「美人投票」或「选美博弈」（Beauty Contest Game）。

**把照片换成数字。** 假设你从 50 这个平均数出发，按方片 K 的系数算一遍，得到 40。你猜别人也会选 40，就把预估的平均数改成 40，得到 32。再往下推一层是 25.6。这串数表示你对同一轮的不同猜测。实际结算时，你自己的选数也占全桌的五分之一。

**如果上一轮五个人都选了 1，这一轮你敢改选 0 吗？** 假设还在五人局，追加规则尚未生效。

| 本轮选数 | 目标值 | 谁能免扣分 |
| --- | --- | --- |
| 1、1、1、1、1 | 0.80 | 五人并列 |
| 0、1、1、1、1 | 0.64 | 四个选 1 的人 |
| 0、0、1、1、1 | 0.48 | 两个选 0 的人 |

只有你改选 0 时，目标值离 1 更近，你独自扣 1 分。再有一个人也改选 0，目标值就跨过了 0 和 1 的中点，胜负随之反转。**这时你要猜的是，桌上还有没有第二个人愿意先走这一步。**

延伸阅读：[凯恩斯的选美比喻 · Chicago Booth Review](https://www.chicagobooth.edu/review/keyness-beauty-contest) · [Rosemarie Nagel（1995），《Unraveling in Guessing Games: An Experimental Study》](https://ideas.repec.org/a/aea/aecrev/v85y1995i5p1313-26.html)

</details>

## 本地启动

安装 [Node.js 22](https://nodejs.org/) 和 [Git](https://git-scm.com/)，在终端运行以下命令。项目只使用 Node.js 内置模块，无需安装 npm 依赖、配置数据库或申请模型 API 密钥。

```sh
git clone https://github.com/hola1amigo/diamond-king.git
cd diamond-king
node "方片K/server.js"
```

在这台电脑上打开 <http://localhost:3000>，选择 **单人挑战**，再点 **准备开始** 就能试玩。下载 ZIP 的玩家解压后，在含有 `render.yaml` 的目录运行最后一条命令即可。

**和朋友一起玩时，只需一人运行服务。** 同一 Wi-Fi 下，分享终端打印的局域网地址。异地游玩时，分享自己部署的 HTTPS 网址。各站点的房间相互独立，朋友们要打开同一个站点。[查看 Render 和自有服务器部署步骤](docs/DEPLOYMENT.md)

## 选一种玩法

| 想怎么玩 | 首页入口 | 如何开局 |
| --- | --- | --- |
| 一个人认真玩一局 | 单人挑战 | 与四名策略机器人对战，按正式规则计分 |
| 只和朋友同桌 | 好友房 | 分享 6 位房间码，房主选择 0～4 名机器人补满五席 |
| 凑齐五名真人 | 加入游戏 | 自动分配到未满的房间，五人准备后开局 |
| 先看看淘汰和结算 | 只看流程演示 | 点击「演示下一轮」，用四轮预设对局看完流程 |

| 手机端入口 | 好友房 · 两位朋友搭配三名机器人 |
| :---: | :---: |
| <img src="docs/screenshots/friends-home-mobile.jpg" alt="手机游戏首页" width="260"> | <img src="docs/screenshots/friends-roster-mobile.jpg" alt="房主勾选三名机器人，五席已满" width="260"> |

**两个人怎么玩？** 房主创建好友房，等朋友凭房间码加入，再勾选三名机器人并点击「保存机器人阵容」。两人都点击「准备开始」即可。机器人各自根据已公布的选数和积分推演，每轮开始时就锁定自己的选择。

## 一局如何决出胜负

每轮限时提交一个 0～100 的整数。离目标值最近的人免扣分，其他人通常扣 1 分。积分降至 −10 分或以下的玩家出局，最后留下的人获胜。

有人出局时，记分播报会先公布淘汰名单，再揭晓新规则。连续两轮全员同数也可能提前触发第一条规则。想保留悬念，可以等游戏内公布。想看具体判定，点击[完整规则与机器人策略](方片K/README.md)。

### 方片 K · 天平对局

[![苣屋坐在方片 K 天平游戏的参赛席上](https://image.idntimes.com/post/20250902/chishiya_wondering_why_the_king_of_diamonds_joined_the_beach-cropped_6bdc0fde-0e41-4552-b79c-702957534f8f.jpg)](https://www.idntimes.com/hype/entertainment/permainan-yang-pernah-dimainkan-chishiya-dalam-alice-in-borderland-c1c2-01-p9lb7-4xs6yx)

《弥留之国的爱丽丝》第二季第 6 集，苣屋与九头龙同桌选数。每个人都知道平均数要乘以 0.8，难的是猜到对手会算到哪一步。[剧照来源 · Netflix，经 IDN Times 刊载](https://www.idntimes.com/hype/entertainment/permainan-yang-pernah-dimainkan-chishiya-dalam-alice-in-borderland-c1c2-01-p9lb7-4xs6yx)

## 参与开发

前端使用原生 HTML、CSS 和 JavaScript，通过同源 HTTP 接口轮询状态。后端使用 Node.js，所有房间都保存在单个进程的内存里。重启或重新部署会清空对局。

| 想了解的部分 | 从这里开始 |
| --- | --- |
| 页面、选数和结算播报 | [public/](方片K/public/) |
| 房间分配、身份校验和倒计时 | [server.js](方片K/server.js) |
| 目标值、胜负和扣分 | [round.js](方片K/round.js) |
| 机器人预测与风险判断 | [bots.js](方片K/bots.js) |
| 对局测试与机器人回归测试 | [server.test.js](方片K/server.test.js) · [bots-randomness.test.js](方片K/bots-randomness.test.js) |
| Render 部署配置 | [render.yaml](render.yaml) |

在仓库根目录运行以下命令，测试入口会同时加载机器人回归测试。

```sh
node --test "方片K/server.test.js"
```

欢迎在 [Issues](https://github.com/hola1amigo/diamond-king/issues) 提交复现步骤、预期结果和实际结果。贡献代码时，请先 Fork 仓库，在自己的分支完成修改并运行测试，再向 `main` 提交 Pull Request。涉及界面的改动，请附上手机或桌面截图，并遮住私人信息。

## 许可与致谢

本项目为非官方同人作品。代码采用 [MIT 许可证](LICENSE)，允许自建、修改和分发，请保留版权和许可声明。剧照、扑克牌和背景图的使用范围见[素材说明](docs/ASSETS.md)。

文档结构参考了 [LAN Games](https://github.com/kbennett2000/lan-games) 和 [GameNight](https://github.com/abhijatchaturvedi/gamenight)。

# 自行部署方片 K

[返回首页](../README.md) · [游戏说明](../方片K/README.md)

**一桌只需一人运行服务。** 网页和游戏接口由同一个 Node.js 进程提供。玩家打开哪个站点，就连接到哪个站点的服务器。各自部署的服务之间没有共享大厅。

| 使用场景 | 该分享哪个地址 |
| --- | --- |
| 自己在电脑上试玩 | [本地启动](../README.md#本地启动)后打开 <http://localhost:3000> |
| 朋友在同一 Wi-Fi 下 | 分享服务器终端打印的「同 Wi-Fi」地址，保持电脑和服务运行 |
| 朋友在不同网络 | 部署到 [Render](#部署到-render) 或[自有服务器](#自有服务器)，分享该服务的 HTTPS 首页 |

好友房还需要把 6 位房间码发给朋友。请先确认大家打开的是同一个站点，再核对房间码。

## 部署到 Render

### 使用仓库里的配置

1. 在 GitHub 上 [Fork 本仓库](https://github.com/hola1amigo/diamond-king/fork)，保留根目录的 [render.yaml](../render.yaml) 和整个 `方片K` 文件夹。
2. 登录 [Render 控制台](https://dashboard.render.com/)，选择 **New → Blueprint**。首次连接 GitHub 时，授权访问自己的 Fork。
3. 选择自己的仓库和 `main` 分支。Render 会读取根目录下的 `render.yaml`。
4. 查看创建清单。配置只声明一个 Web Service，方案为 Free。确认账号可用的套餐和费用后，点击 **Deploy Blueprint**。
5. 等服务显示 **Live**，打开服务页面给出的 `https://…onrender.com` 地址。这个地址可以直接分享给朋友，无需另购域名。

[Render Blueprint 官方说明](https://render.com/docs/infrastructure-as-code) · [Web Service 网址与端口](https://render.com/docs/web-services)

<details>
<summary><strong>手动配置 Web Service</strong>（与 Blueprint 二选一）</summary>

在 Render 选择 **New → Web Service**，连接自己的 Fork，按下表填写。两条命令都从仓库根目录执行，保留路径中的引号。

| 字段 | 填写内容 |
| --- | --- |
| Runtime / Language | Node |
| Branch | main |
| Root Directory | **留空**，不要填写中文目录 |
| Build Command | `node --test "方片K/server.test.js"` |
| Start Command | `node "方片K/server.js"` |
| Instance Type | Free（如账号当前支持） |
| Environment Variable | `NODE_VERSION` = `22` |
| Health Check Path | `/health` |

构建阶段会运行自动化测试。应用启动时读取 Render 提供的 `PORT`。

</details>

### 休眠和更新

Free 服务连续 15 分钟没有收到请求时会休眠。下次访问通常需要约一分钟唤醒。玩家打开对局页面时，浏览器会定期请求游戏状态，对局可以持续超过 15 分钟。免费额度和平台限制见 [Render 免费服务说明](https://render.com/docs/free)。

更新前先等对局结束。在自己的 Fork 中选择 **Sync fork → Update branch**，同步上游提交。若启用了自动部署，分支更新后会触发部署。服务重启或实例被回收时，内存里的房间会清空。[GitHub 同步 Fork 指南](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/syncing-a-fork)

## 自有服务器

使用 Node.js 22，下载或克隆代码，在包含 `render.yaml` 的仓库根目录运行测试。测试通过后启动服务。

```sh
node --test "方片K/server.test.js"
node "方片K/server.js"
```

默认监听 `0.0.0.0:3000`。如需修改端口，在进程环境设置 `PORT`：

```powershell
# Windows PowerShell
$env:PORT = '8080'
node "方片K/server.js"
```

```sh
# Linux / macOS
PORT=8080 node "方片K/server.js"
```

公网部署时，使用托管平台或反向代理提供 HTTPS，把站点根路径 `/` 下的页面、静态资源、`/api/` 和 `/health` 都转发到同一个 Node 服务。请将 `PORT` 设置在进程环境中，应用默认不会读取 `.env` 文件。

房间保存在进程内存中，请保持**单进程、单实例**运行。长期运行可用进程管理器托管服务。GitHub Pages 只能托管静态内容，分配座位、计时和结算需要运行 Node.js 后端。[GitHub Pages 官方说明](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages)

## 部署后怎么验收

1. **服务响应**。打开站点的 `/health` 路径。正常响应为 HTTP 200，JSON 中包含 `"ok": true`。在本地运行时，`commit` 可以是 `null`。
2. **独自试玩**。进入单人挑战，准备后提交一个整数，确认能看到记分播报并进入下一轮。
3. **两人联机**。用手机和电脑打开同一首页。创建好友房，第二人凭房间码加入，房主保存三名机器人。两人准备后应进入同一轮。
4. **私密提交与恢复**。让一人先提交，另一人暂缓。结算前，后者应只能看到提交状态。先提交的人刷新页面，应能看到自己的原座位和已锁定的数字。

## 常见问题

| 现象 | 排查方法 |
| --- | --- |
| 电脑能打开，手机进不去 | 手机上的 `localhost` 指向手机自己。同一 Wi-Fi 下使用电脑打印的局域网地址，确认设备间可互访且防火墙允许访问该端口。异地请使用部署后的 HTTPS 地址。 |
| 两个标签页进了同一个座位 | 同一浏览器配置文件会共享身份。换一台设备或使用独立浏览器配置文件。 |
| 输入房间码仍找不到朋友 | 核对域名和房间码，从「好友房」入口加入。首页的「加入游戏」会进入自动匹配。 |
| 刷新能恢复，更新服务后却找不到房间 | 浏览器只保存玩家身份。服务器进程退出后，原有房间和积分一同清空，需要重新开局。 |

公开部署后，知道网址的人可以访问游戏首页。好友房通过房间码区分同桌玩家，站点本身没有账号登录或访问密码。

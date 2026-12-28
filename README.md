# Jitsi Brand Homepage

一个可独立部署的 Jitsi / JaaS 品牌会议首页模板。默认附带「蓝鲸 BMB」深海主题示例。

它的定位很简单：**只做一个好看的会议入口页**。用户打开首页，输入房间号，点击「开始会议 →」，就跳转到已有的 Jitsi 会议系统。

不包含 Jitsi 服务端，不修改原有会议系统，不保存私钥，也不要求你会写后端。

> 默认会议域名使用 Jitsi 官方公共实例 `https://meet.jit.si`，仅用于演示和测试。  
> 正式团队使用，请把 `meetingDomain` 改成你自己的 Jitsi 域名，或 JaaS 的带 AppID 地址。

---

## ✨ 功能特点

- 纯静态单页，HTML + CSS + JavaScript 全部写在 `index.html`
- 深海蓝、海面光束、蓝鲸 SVG 视觉
- 只保留一个会议房间号输入框和一个「开始会议」按钮
- 支持桌面端横向排列、手机端纵向排列
- 自动记住最近 5 个房间号，可一键填入或清空
- 右上角一键复制完整会议链接
- 右上角「添加到主屏幕」图标，针对 iPhone、华为、国产浏览器、微信等给出不同手动引导
- 支持 URL 参数自动填入房间号：`?room=bmb001`
- 可自定义会议域名、跳转参数、品牌名、标签页标题、主标题、副标题
- 点击左上角蓝鲸图标可打开本地配置预览，生成配置片段
- 适配手机刘海、状态栏、底部安全区
- 不依赖外部 CSS 框架或 JavaScript 库

---

## 📁 文件结构

建议同一目录放置：

```text
jitsi-brand-homepage/
├─ index.html          # 主页面，必须命名为 index.html
├─ manifest.json       # 可选但推荐：主屏幕图标、名称、主题色
├─ favicon.svg         # 浏览器标签页 SVG 图标
├─ favicon.png         # 256×256 PNG 图标，用于兼容旧浏览器和主屏幕
├─ README.md
└─ LICENSE

静态托管平台通常默认把根路径 / 指向 index.html，所以文件名不要改成 bmb-home.html 等。

---

## 🚀 快速预览

1. 下载仓库文件到同一个文件夹。
2. 双击 index.html，用浏览器打开。
3. 输入房间号，例如 bmb001。
4. 点击「开始会议 →」。
5. 默认会跳转到：

```text
https://meet.jit.si/bmb001#config.startWithAudioMuted=true&config.startWithVideoMuted=true
```

如果直接双击本地文件打开，跳转逻辑仍然可用，因为 meetingDomain 写的是完整网址，不依赖当前页面 origin。

---

## 🛠 如何修改代码

用文本编辑器打开 index.html，拉到 <script> 顶部，找到：

```javascript
const SITE_CONFIG = {
  meetingDomain: "https://meet.jit.si",
  meetingHash: "config.startWithAudioMuted=true&config.startWithVideoMuted=true",
  brandCn: "蓝鲸 BMB",
  brandEn: "BLUE WHALE MEETING",
  pageTitle: "蓝鲸BMB私密会议",
  heroTitle: "蓝鲸BMB私密会议",
  heroSubtitle: "深海般静谧的私有会议空间，数据由自己掌握，沟通更从容"
};
```

各项含义：

配置项 作用 示例
meetingDomain 会议系统基础地址 https://meet.jit.si
meetingHash 跳转链接 # 后的附加参数，可留空 config.startWithAudioMuted=true&config.startWithVideoMuted=true
brandCn 左上角中文品牌 蓝鲸 BMB
brandEn 左上角英文 / 标签页英文后缀，留空则隐藏 BLUE WHALE MEETING
pageTitle 浏览器标签页中文标题 蓝鲸BMB私密会议
heroTitle 页面中央主标题 蓝鲸BMB私密会议
heroSubtitle 页面中央副标题 深海般静谧的私有会议空间...

修改后保存，重新上传或刷新页面即可。

改成自己的 Jitsi 自托管地址

例如你的 Jitsi 部署在：

```text
https://meet.yourdomain.com
```

改成：

```javascript
meetingDomain: "https://meet.yourdomain.com",
```

输入 bmb001 后会跳转到：

```text
https://meet.yourdomain.com/bmb001#config.startWithAudioMuted=true&config.startWithVideoMuted=true
```

改成 JaaS 地址

JaaS 的房间路径需要带 AppID，不能只写 https://8x8.vc。
如果你的 AppID 是 vpaas-magic-cookie-xxxx，应写成：

```javascript
meetingDomain: "https://8x8.vc/vpaas-magic-cookie-xxxx",
```

这样输入 bmb001 会跳转到：

```text
https://8x8.vc/vpaas-magic-cookie-xxxx/bmb001
```

如果需要主持人 JWT，建议主持人使用单独的带 ?jwt=... 链接，首页只作为普通入口。

修改是否默认静音闭视频

默认参数：

```javascript
meetingHash: "config.startWithAudioMuted=true&config.startWithVideoMuted=true"
```

含义：进入会议后默认关闭麦克风和摄像头。

如果不需要，改成空字符串：

```javascript
meetingHash: "",
```

修改品牌名、标题

直接改 SITE_CONFIG 里的对应字段即可，页面、浏览器标签、英文后缀会一起联动。

修改浏览器标签页 <title>

<head> 里也有一个初始标题：

```html
<title id="docTitle">蓝鲸BMB私密会议 | BLUE WHALE MEETING</title>
```

JS 加载后会自动覆盖成 pageTitle | brandEn。为了让分享预览、源码查看也一致，建议同步修改。

---

## 🖱 页面功能说明

左上角蓝鲸图标

点击可打开「页面配置预览」弹窗。

· 可临时修改会议域名、标题、副标题、品牌名；
· 只保存在当前浏览器 localStorage；
· 不会修改服务器上的 index.html；
· 弹窗内会生成配置片段，复制回 SITE_CONFIG 才能让所有访问者生效。

房间号规则

只允许：

· 英文字母
· 数字
· 下划线 _
· 短横线 -
· 长度 1～64

非法输入会在页面底部弹出 Toast 提示，不跳转。

右上角复制图标

输入合法房间号后点亮，点击复制完整会议链接：

```text
会议域名/房间号#参数
```

复制成功后会加入“最近使用”。

最近使用

底部会显示最近 5 个房间号，点击自动填入，可一键清空。

添加到主屏幕

右上角安装图标不会强行弹系统安装，而是按设备类型显示手动引导：

· iPhone Safari：底部分享 → 添加到主屏幕
· 华为/鸿蒙/国产浏览器：浏览器菜单 → 添加到桌面
· Chrome / Edge：浏览器菜单 → 安装应用 / 添加到主屏幕
· 微信 / QQ 等内置浏览器：先点右上角 → 在浏览器中打开

是否以独立窗口打开取决于浏览器和机型，部分安卓浏览器仍会以普通快捷方式打开。

URL 自动填入房间号

支持：

```text
https://bmb.example.com/?room=bmb001
```

打开后自动填入 bmb001。

---

## ☁️ 部署方法

方案一：Cloudflare Pages / Workers（推荐）

1. 将 index.html、manifest.json、favicon.svg、favicon.png 放在根目录。
2. 上传到 Cloudflare Pages / Workers。
3. 确认首页文件名是 index.html。
4. 绑定自己的自定义子域名，例如：

```text
bmb.yourdomain.com
```

Cloudflare 默认的 *.workers.dev / *.pages.dev 在国内部分网络可能不稳定，绑定自定义域名更稳。

方案二：任意静态托管

也可部署到：

· Vercel
· Netlify
· GitHub Pages
· 腾讯云 COS 静态网站
· 阿里云 OSS 静态网站
· 自己的 Nginx 静态目录

方案三：独立于 Jitsi 首页

不要覆盖原 Jitsi 的 index.html。

推荐结构：

```text
bmb.yourdomain.com   -> 这个品牌首页
meet.yourdomain.com  -> 原来的 Jitsi 会议系统
```

品牌首页输入房间号后跳转到 meet.yourdomain.com/房间号。

---

## ⚠️ 注意事项

· 不要覆盖 Jitsi 原系统首页，这个项目应独立部署
· 公开仓库前替换真实域名，开源模板建议保留 meet.jit.si 或 meet.example.com
· 公共实例 meet.jit.si 有 95 分钟单场限制，且不适合私密会议，正式使用请换成自托管或 JaaS
· 首页不包含私钥和 JWT，适合公开托管
· 如果会议系统启用了强制 JWT 认证，普通短链接可能无法入会，需要主持人单独使用带 JWT 的链接
· 主持人和主讲人建议先进房开门，再让普通听众进入
· 添加到主屏幕依赖浏览器菜单，不同品牌机型文字可能略有差异
· 更新部署后如果图标或页面没变，记得刷新缓存或用无痕窗口测试

---

## 📄 许可证

建议使用 MIT License。

本项目默认附带「蓝鲸 BMB」主题示例，你可以自由修改品牌名、文案、配色和图标后用于自己的会议入口。

```

这份可以直接作为仓库根目录的 `README.md`。开源公开时记得确认 `index.html` 里没有你个人的真实私密域名、邮箱或服务器信息。

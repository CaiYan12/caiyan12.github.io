---
title: "《看懂 AI 写的网站》第十章：L9 交互框架——React 与 Svelte 为什么会出现在 Astro 中"
published: 2026-11-30 12:10:00
description: "《看懂 AI 写的网站：现代 Web 开发从底层到部署》第十章。L9 是「界面跟着状态走」的那一层：组件、props、state、事件、生命周期拼成声明式 UI，React 用 JSX 与 Hook 描述它，Svelte 把同一套模型挪到编译期。读完你应能看懂 `.tsx` 与 `.svelte` 为什么能被 Astro 收编、`client:load` 与 `client:visible` 让浏览器多下载了什么、hydration 之后那块界面才「活」过来，以及 AI 说「抽成组件」「把状态提上去」「加个 client:visible」时它在动哪一层——也包括 10.7 那节：哪些交互根本不需要框架。"
image: /images/posts/20261130121000/webapp-vibe-coding-ch10-cover.jpg
tags: [AI编程, Vibe Coding]
category: 技术
draft: false
private: false
views: 0
comments: 0
hotness: 0
series: "webapp-vibe-coding"
seriesOrder: 10
---

## 本章导读

你让 AI 给博客文章加一个「展开全文」的按钮。它回了一句 “I've extracted the post body into a React component and added `client:visible` so it hydrates when the section scrolls into view”，然后项目里第一次出现了一个 `.tsx` 文件，`package.json` 里多了 `react`、`react-dom`、`@astrojs/react` 三行（用 TypeScript 的话通常还有 `@types/react` 与 `@types/react-dom` 两行），页面文件里那一行变成了 `<ReadMore client:visible />`。你打开浏览器滚到文章底部，点一下，确实展开了。

这次改动里值得问的问题比第九章更多。Astro 不是已经在管这个网站了吗——路由、页面、构建都是它负责的（第六章和第七章讲过），为什么还要请一个 React 进来？`.astro` 文件里本来就能写 `<script>`，第九章的主题切换实测全程没有任何框架组件，照样能变外观，那这次为什么不行？AI 说的那两个词 `client:visible` 和 hydrate 到底对页面做了什么？还有那个后缀：你项目里其余的页面文件都是 `.astro`，为什么偏偏这一块是 `.tsx`，浏览器认识这个后缀吗？

这一章回答的就是这一类问题，它是全书第一次把「交互框架」当成一个对象来看，而不是当成你项目正在用的那个东西。所以先把范围划清：**这不是 React 教程，也不是 Svelte 教程。** 本章不教你写出一个能跑的 React 项目，不列 Hook 清单，不做两个框架的优劣排名。它要给你的是读法——看到 `.tsx`、`.svelte`、`useState`、`client:load` 这些名字时，知道它们站在技术栈的哪一层、各自负责什么、AI 说出这句话时打算对项目做什么。

还有一条边界要提前摆好，它决定本章的整个说法方向。第三章 3.6.1 末尾说过「后面框架那一层，会把这件事做得更成体系」，这句话常被听成「原生 JavaScript 做不了复杂界面」。不是的。第二章和第三章已经把 DOM、事件、模块、异步讲完了，你完全可以用它们写出一个能展开、能校验、能换内容的页面——第九章那次主题切换靠的是一段原生 `<script>` 把属性挂到元素上，全程没有用任何框架。框架要解决的不是「能不能」，而是「当界面部件多到几十块、状态之间的关系多到你记不住时，谁替你记住」。

## 本章在技术栈中的位置

```mermaid
flowchart TD
  C[L2 JavaScript<br/>能读写 DOM、能响应事件] --> G[L6 Astro<br/>页面、路由、构建、Islands]
  E[L4 Node.js 与包管理<br/>本章那几个包从这里装进项目：react、react-dom、@astrojs/react] --> F[L5 构建基础设施<br/>JSX 在这里被转成普通 JavaScript 模块]
  F --> G
  G --> I[L8 样式系统<br/>CSS 变成设计体系]
  I -.->|样式系统不依赖交互框架| J[L9 交互框架<br/>本章：界面跟着状态走]
  J -.->|这一格也不是依赖，是分工| K[L10 功能组件<br/>第三方库补具体能力]
```

这条线只画本章附近那几层（完整十三层在第〇章 0.5 已经列过一次）。本章在样式系统之后、第三方功能库之前。它上面的一切已经把「浏览器要读的那份 HTML、CSS、JavaScript」交到你手上了——L2 给了你能操作页面的语言，L6 给了你组织整站页面的框架，L8 给了你那批 CSS 从哪来、名字归谁。本章处理的是一件前面几层都刻意没碰的事：**页面上有一块区域的外观要随数据不断变化，而且跟着它一起变的不止它自己那一格。**

图里 `L8` 到 `L9` 这一格本章照第九章画成虚线（第九章那张位置图的原话是「样式系统不依赖交互框架，很多网站从来没有框架组件也照样有一整套设计体系」）。本章反过来接那句：页面里一旦有了框架组件，样式会多出两种新麻烦——组件的样式怎么带进去、状态变了外观怎么跟着改。第九章把这两笔明确交给了本章，所以 10.2.6、10.4.2、10.5.2 会各接一次。

`L9` 到 `L10` 这一格本章也画成虚线，理由与 0.5.1 那句「十三层不是严格依赖链」是同一句：再往上一层的那些现成能力（搜索、图片预览、动效库）本来就给普通页面用，不装交互框架照样能接。真正需要分清的是两件事的分工——本章管「界面跟着状态走这套模型是谁提供的」，第十一章管「某个具体功能怎么用别人做好的库补上」。

## 读完本章，你应该能看懂

- “Extract this into a React component.”
- “Pass the post data as a prop.”
- “Lift the state up to the parent.”
- “Add `client:load` so the counter works.”
- “Remove this unnecessary `useEffect`.”
- “Convert this JSX file to TSX.”
- “This component is server-rendered but not hydrated.”

这七句分三类。一类动的是页面组织：把一块界面连同它的数据搬进一个新文件。一类动的是数据流动：这份值由谁持有、往哪传、要不要重算。还有一类决定浏览器要不要为这块界面多下载一份框架运行时。本章要给你的就是这个判断能力——听到任何一句，先认得出它在动哪一类，也就知道它会改到哪些文件。

## 10.1 为什么还需要 UI Framework

第三章把 JavaScript 怎么操作页面讲完了：找到元素、改它、给它绑事件、异步拿数据再改一次。这一节要问的是另一件事——这套做法在什么规模上开始变得难维持，以及「难维持」的具体形状是什么。

先把一句话挡住：下面所有讨论都不意味着「原生写法是错的」。第九章实测的那个主题切换，全项目没有一行框架代码，产物里没有水合（7.8.3），也没有任何框架运行时——页面自己的脚本与样式照常存在。它需要的条件本章 10.7 会正面讲。

### 10.1.1 静态内容与动态交互

一个博客站点上绝大多数内容其实不「动」。一篇文章的标题、正文、发布时间、标签，在你写下的那一刻就定了：浏览器请求 `/posts/hello-astro/`，服务器或构建过程把 HTML 交出来（第七章 7.7.1 讲过 Build Time 这件事），浏览器照着排版，这块界面到此不再变化。这就是「静态内容」的意思——**它的外观只取决于你什么时候生成的，不取决于访问者在这页上做了什么。**

「动态交互」的分界也不在「有没有 JavaScript」。一个页面里可以有一大段 JavaScript，仍然是静态的：比如一段脚本把 `.scss` 编成了 CSS，那是构建阶段的事（第六章），页面拿到的是死掉的字节。真正让一块界面进入「动态」的判据是这条：**同一段界面，要不要因为访问者的行为，在浏览器里换一次样子。**

按这条判据看，几个常见的例子会自己分层：

| 页面上的事                                 | 谁在推动外观变化                                               | 属于哪一层                                                                                                  |
| ------------------------------------------ | -------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| 鼠标移到导航项上变色                       | CSS 的 `:hover`                                                | 样式（2.3.2 讲过这类选择器，怎么组织归第九章）                                                              |
| 深色 / 浅色主题切换                        | 一小段脚本改一个属性，CSS 变量跟着换值                         | 样式 + 极小段脚本（第九章 9.8 实测过）                                                                      |
| 点一下「展开全文」，正文换长度、按钮换文案 | 一次点击改变了一个「现在是什么状态」的事实，界面上两处要跟着改 | 最简版本 HTML 就能做（10.7.2 会算这笔账）；这份状态一旦要跨部件、或者摘要长度要从数据算出来，才落到交互框架 |
| 输入关键词，下面列表实时换成搜索结果       | 数据随输入变化，且这份数据不在服务器上                         | 落到框架那一层（列表要从输入现算，已过 10.7.2 那条「状态不需要计算」的边界），再加异步（第三章 3.9）        |
| 一张图点开成大图预览                       | 需要一套现成的交互与无障碍行为                                 | 功能库（第十一章）                                                                                          |

第三行和第四行是本章的对象。它们的共同点不是「复杂」，而是**界面里有了一份会变的、访问者现场产生的数据，而且这份数据不只影响它自己那一格**。先把话说在前面：第三行那个例子的最简版本（纯显示与隐藏）落在上面第一、二行那一层——样式与 HTML，10.7.2 会算这笔账；本章拿它当例子，是因为真实需求几乎总会多长出一步——摘要长度要从正文算、收藏按钮在摘要里、埋点要记一次。到那一步，要数的就不再是界面上的位置数，而是有几个部件需要同一份数据（10.6.1 把这条定死）。第五行的差别在于：你要的效果早有人做好了一个包，那是第十一章的判断。

### 10.1.2 手写 DOM 的局限

第二章 2.7 说过 DOM 是浏览器把 HTML 解析出来的那棵树，第三章 3.5 教了怎么用它：

```js
const button = document.querySelector("#more");
const body = document.querySelector("#body");
button.addEventListener("click", () => {
	body.classList.toggle("open");
	button.textContent = body.classList.contains("open") ? "收起" : "展开";
});
```

这段代码完全能工作，它需要看懂的只有两件事：`querySelector` 是在树上找元素，`addEventListener` 是登记「那件事发生时请回头调用这段函数」（第三章 3.6 讲的就是这个机制）。

现在把同一个需求加一点点难度：这个「展开/收起」用在一个列表里的 20 张卡片上。你手上这段代码立刻会遇到三个具体的麻烦。

**第一，状态住在哪里成了问题。** 上面那段代码里，「现在展开没有」这件事的真相住在 `body` 的 class 上——每次要判断，就回头问 DOM。这就是「把状态存在 DOM 里」：能跑，但界面上的数据只有一份，就是当前渲染出来的样子。第三章 3.6.1 末了给过一句概括：「事件把"用户做了什么"变成"数据变了"。处理器通常不直接画界面，而是去改状态（变量、数据）；界面再根据状态更新。」这里跳了一步：处理器直接画了界面，顺手把状态也记在界面上。

**第二，一个事实影响多处，就得每处都记得改。** 上面的代码已经改了两处（正文的 class、按钮的文案）。真实部件往往不止：展开时高度变了，要收起摘要；收藏按钮在摘要里，摘要没了按钮也得没；埋点要记一次「阅读到全文」。每多一处，就多一个「改了这个忘了那个」的位置。这类 bug 你大概已经见过形状——第三章 3.5.2 在改内容那一节说过「用 `innerHTML` 重建一块界面之后，原来绑好的点击可能就不灵了」，那是同一个根：手工维护的是「数据 ↔ 界面元素」的对应表，而这张表只写在你脑子里。

**第三，改很多次比改一次贵。** 2.7.7 讲修改 DOM 时给过这条推论，原文是：「框架存在的很大一部分理由就是替你做这件事：把多次修改攒起来，一次性地应用到 DOM 上。」这条说法在 React 那一侧是准确的，但它不是所有交互框架的共同定义——另一家走的是别的路，10.4.6 会把两条路线分开讲。

三个麻烦合起来，成本不写在代码行数上，而是写在「谁还记得全部要同步的地方」。这就是第三章 3.6.1 末尾那句「后面框架那一层，会把这件事做得更成体系」所指的缺口。

### 10.1.3 Declarative UI

框架补上这一环的思路只有一句话，而且它不是框架发明的：**你负责描述「数据是什么样时界面是什么样」，把「于是该改哪几个 DOM 节点」这件事交出去。**

React 官方对自己第一条特性的说法就是这句：

> Declarative: React makes it painless to create interactive UIs. Design simple views for each state in your application, and React will efficiently update and render just the right components when your data changes.

翻成人话：你要为每一种状态各写一份「界面长什么样」的说明，而不是写一份「状态变了要做哪几步」的操作手册。这两份东西的信息量差别，用刚才那个按钮写两遍就能看清：

```tsx
// 描述式：数据（expanded）决定界面，而不是界面自己记着数据
function ReadMore({
	expanded,
	children,
}: {
	expanded: boolean;
	children: string;
}) {
	return (
		<div>
			{expanded ? <p>{children}</p> : <p>{children.slice(0, 60)}…</p>}
			<button type="button" onClick={() => setExpanded(!expanded)}>
				{expanded ? "收起" : "展开"}
			</button>
		</div>
	);
}
```

（这段代码现在还不能跑，`setExpanded` 还没来路。而且此刻 `expanded` 还是外面给进来的 props，组件本不该自己改它——这正是要把它变成 state 的理由，10.2.3 讲这件事。它在这里只负责让你看见「描述式」的形状：界面上每一块都写成「数据是这样时它长这样」，没有一行在找元素。）

需要看懂的是差别在哪：手写 DOM 的版本里，「展开」这件事没有名字，它散在 class 和文案里；这里它有一个名字 `expanded`，界面上那两处都是它的函数。改动面也从「我改了几处」变成「数据变了，描述重新算一遍」。

声明式也不是框架的专利，你已经用过一次了。第九章讲的 CSS 就是声明式的——你写 `@media (width >= 48rem) { .card { padding: 2rem } }`，是在描述「宽屏时它长这样」，而不是写「监听视口宽度、变了之后去改 style 属性」。CSS 把这件工作交给了浏览器，交互框架把同样的分工建在 JavaScript 和 DOM 之间。

两条路线摆在一起看更清楚：

```mermaid
flowchart TD
  A[用户点了一下] -->|手写 DOM| B[找到元素 → 改 class → 改文案 → 还有第三处吗]
  B --> C[对不对，只有写代码的人知道]
  A -->|描述式| D[改一份数据]
  D --> E[界面按描述重算，各处自己对上]
```

左边那一条的负担不是代码行数，是那条「还有第三处吗」——它没有任何地方被写下来。右边那一条把这件事交给了一次数据变化。

> **AI 可能会说：**
>
> “Let's extract this into a React component.”
>
> **翻译成人话：**
>
> 页面上有一块区域自己带着会变的数据，它不想继续散在页面文件里。把这块区域和它的数据打包成一个可命名的部件，之后别处要用就直接引进来。
>
> **实际发生的是：**
>
> 新建一个 `.tsx` 或 `.jsx` 文件，把那段界面代码和它的数据搬进去，导出一个组件；原来那个页面文件改成 import 它并在原位写一个标签。如果你看到的不是「新建一个文件」而是「把一个 800 行的文件拆成 12 个」，那这次就不只是给数据找名字，而是在重排整个页面的所有权——值得先问一句为什么。

## 10.2 Component Model

10.3 讲 React，10.4 讲 Svelte，两家的写法不一样。但这一节先把六个词立起来，理由是：**这六个概念不是哪个框架的 API，而是所有交互框架都必须各自回答的六个问题。** 把它们先讲清，后面两节就只需要回答「这一家是怎么写的」，不用重复论证为什么需要。

第七章已经打过一次这个基础，而且立场比本章更早：

> 组件是前端界的通用想法，不是某一个框架的专利。Astro 有自己的组件（`.astro` 文件，见 7.4.5），React、Svelte、Vue 也各自有自己的组件，而 Astro 允许你把后者的组件放进自己的页面里。

本章接着那句话往下走一层：第七章管的是「这两类组件在页面里的位置关系」，本章管「一类组件内部怎么组织自己」。

### 10.2.1 Component

组件是「一块界面 + 它所负责的数据」打包成的单位。这个定义里没有「文件」，因为组件是不是一个文件、有几个文件，各家写法不同；不变的是**边界**。

边界带来两样东西，都在你已有的经验里。

第一样是复用，这是第七章 7.5.4 讲 `.astro` 组件时给过的用法：同一段界面写一次，在多个页面里引。本章不重复它的收益，只补一句：组件能被复用，前提不是「它长得通用」，而是「它需要外部告诉它的东西都收在那几个参数上」。这一点直接连着 10.2.2 的 props。

第二样是**状态的作用范围**。这是组件边界在交互层面才显出价值的地方。10.1.2 那张列表卡片的问题，用组件来表达是这样：每张卡片各有一份自己的「展开/收起」，第 3 张展开时第 5 张不应该跟着变。如果这段逻辑写在页面脚本里，你就要手工记住「这是第几张卡」；写进组件，每个被使用的实例自带一份互不相干的内部数据，这件事不再需要你记。

第五章 5.9 讲项目结构时留过一句——「`src` 下面通常还会有 `pages` 和 `components` 这样的子目录……它们的具体含义属于第七章和第十章」。Astro 那一半第七章 7.3.3 已经落了：`components` 是「可复用的小块」，`pages` 里的文件才被路由认领。本章补框架那一半：`components` 目录里放的经常是 `.astro`、`.tsx`、`.svelte` 三种后缀混着的状态。你打开一个真实项目的 `src/components/`，看见 `Header.astro`、`SearchPanel.svelte`、`LikeButton.tsx` 排在一起，是正常的：**它们都是组件，只是各用一种写法描述界面。** 这三种后缀在同一个项目里各扮演什么身份，是本章 10.5 的主问题。

### 10.2.2 Props

Props（属性）是组件从外部接收数据的一种方式。名字里的含义值得点出来：prop 是 property 的短形，它是「这个部件对外声明的几个可设字段」，不是「外面塞给它的私有变量」。

它和普通函数参数的关系最容易被误解，先把相似性摆平：一个组件在 React 里就是一个函数，props 就是那个函数的参数；你调用函数时传什么，你使用组件时就在标签上写什么。所以「父组件把数据传给子组件」这件事没有魔法——**它就是函数调用时的传参，只不过那次调用的时机和结果由框架安排。**

有三条边界要立住：

**第一，props 是外面给进来的，不是组件自己的状态。** 组件可以读 props，但「因为用户点了这里所以变一个值」这件事，变的那份数据应该住在组件自己那侧（10.2.3）。这条区分是本章后面一切讨论的地基，也是最常被 AI 一句“update the prop”混掉的地方——它到底要说的是改父组件传下来的那个值，还是改子组件自己的状态，两个动作改的是不同的文件。

**第二，方向是单向的。** 数据从使用处流向被使用的部件，不回流。第七章 7.5.2 讲 `.astro` 组件时说过这件事，还给了 `.astro` 组件没有水合（7.8.3）、因而不存在「组件自己改状态再通知父级」这条回路。框架组件有这条回路，但回路的两端仍然各归各：外部来的仍是 props，组件自己那份是 state。

**第三，跨边界传值有格式限制。** 这条只在 Astro 项目里成立，而且它是最容易在报错时看不懂的一条：你写进标签属性的那些值，要在 HTML 生成之后还活着交给浏览器里的组件，所以它们必须先被**序列化**成 JSON。React 官方 README 讲组件边界时那句 “keep the state out of the DOM” 说的是数据不住在界面里；而 Astro 的岛架构额外要求数据在跨那道边界时得是一段可搬运的文本。这个机制在 10.5.2 用实测讲。

### 10.2.3 State

State（状态）是本章最需要单独钉住的一个词，因为日常说「状态」太宽了：DOM 的 class 是状态，服务器的数据是状态，页面的加载进度也叫状态。框架术语里的 state 只指其中一种：

> **组件的 state，是那份「一变，界面就该跟着变」的数据。**

这句话的重点在「框架知道它变了」。普通局部变量也保存值，也可能影响界面，但改动它的那一刻没有任何人收到通知：

```js
let shown = 0; // 普通变量：改它，没人知道
shown = shown + 1; // 界面仍然是旧的

const [shown, setShown] = useState(0); // state：改的是 setShown
setShown(shown + 1); // 框架得知值变了，安排界面更新
```

（下面两行是 React 的形状——同一个变量名按两种写法各写一遍，它们不能一起跑；`useState` 在 10.3.5、10.3.7 讲。这里只需要看见区别：state 的使用方式里多了一个赋值方法（setter），就是那个第二项。）

于是 10.1.2 的「状态住在哪里」有了第三种答案：既不是住在 DOM 里（那份是渲染的结果），也不是住在某个全局变量里，而是住在组件里，并且**这份数据是框架的输入之一**。第三章 3.9.5 讲异步数据时提过的那个 `isLoading` 变量——「它本身不是数据，但决定了此刻页面上显示什么」——在框架语境里就不该是普通变量，它正是 state 的教科书形状。

有一条来自第九章的对照很管用。9.2.1 讲 CSS 自定义属性时说过，CSS 变量「活在层叠里」，没有「被赋值的那一刻」；改它的值靠的是选择器与继承，而不是某行代码执行了一次赋值。state 恰好相反：**它有明确的赋值时刻，而那个时刻正是界面更新的起点。** 把这两者混起来读，就会出现「我改了 CSS 变量为什么界面不动」和「我改了变量为什么界面没刷新」这两类看起来相反、其实同源的问题。

最后要挡住一句：说「框架知道它变了」是在讲职责，不是在讲实现。内部怎么记账、怎么比较新旧、用什么数据结构存，各框架各版本都不一样，而且会变。本章后面所有句子都停在这个层次：你改了这份数据，界面上的对应部分会重新对得上。

### 10.2.4 Event

第三章 3.6 已经把事件讲完了：浏览器知道「点击发生了」，靠的是有人用 `addEventListener` 把一段函数登记给某个元素上的某个事件类型。10.2 这里不需要再讲一遍机制，需要讲的是**框架里那个 `onClick` 不是另一套事件体系**。

你在框架代码里会看到这些东西：React 组件写 `onClick={() => ...}`，Svelte 组件写 `onclick={() => ...}`（旧写法是 `on:click={...}`）。它们看起来像新语法，因为它们确实不是 `addEventListener` 那一行的直接写法。但责任划分是清楚的：

- 事件仍然由浏览器发出，仍然按第二章和第三章讲的传播路径在树上走；
- 「在标签上写一个属性名，值是一个函数」这个形式，是框架提供的**声明式包装**——你在描述「这个元素的这个事件由这段函数处理」，而绑定动作由框架在合适的时机替你做掉；
- 因此排查事件问题时的判据不变：这个元素在 DOM 里存在吗（2.7）、这个事件类型对这类元素真的会触发吗（3.6）、监听者有没有因为元素被重建而丢掉了（3.5.2 讲过这个坑）。

这条分工后面会带来一个具体的困惑：同一种效果在不同层里的名字写法不一样。事件这一族两边其实同名——HTML 属性写 `onclick`，DOM 上也叫 `onclick`，而 React 组件里写 `onClick`、Svelte 组件里写 `onclick={...}`，那是框架的 prop，不是那个 HTML 属性（10.4.5 会讲 Svelte 这一侧大小写敏感）。真正换名的是另一族：`class` 与 `for` 在 HTML 里是这两个词，到了 DOM 上变成 `className` 与 `htmlFor`；JSX 里写的也正是 `className`、`htmlFor`——这套名字与 DOM 一致，而 `class` 与 `for` 恰好还是 JavaScript 的保留字，两件事是同一条线的两面（10.3.2）。看到属性名对不上时先问一句：这是事件那族，还是元素属性那族。

### 10.2.5 Lifecycle

组件的「生命周期」说的是它在这片页面上经历的几个阶段：被创建、被挂进界面（mount）、数据变了重新算出界面（update）、从页面上撤走（unmount）。这个概念存在的原因很实际：**有些工作只在进入或离开界面时才需要做一次**，典型是三种——向外部系统订阅了什么、起了一段定时任务、往真实 DOM 上做了什么框架不知道的动作。这些都必须有对应的「离开时清理」，否则界面上那块部件被撤走之后，它留下的定时器还在跑。

在早期前端教程里，生命周期常被列成一串要背的钩子名（哪个先跑、哪个后跑）。今天这两个框架都不再要求你按那个顺序记它：React 的函数组件把「进出」这两件事交还给 Effect 去做（10.3.8），Svelte 5 的 runes 写法把「更新前后要做什么」这一半交给 `$effect.pre` 与 `$effect`（10.4.4），旧的 `beforeUpdate` / `afterUpdate` 到了使用 runes 的组件里连编译都过不去（本章 lab 用本机编译器实测，错误码 `runes_mode_invalid_import`，消息是 `beforeUpdate cannot be used in runes mode`），而「进出」那一半仍然是 `onMount` / `onDestroy`，这两个没有被打上废弃标记。所以本章给的是概念位，不是钩子表：**「组件有进出，凡是绑了外面东西的就必须有对应解绑」**，这一句足够解释你将来遇到的绝大多数相关报错和警告。

为什么这个概念在本章仍然要说一句：AI 写出的清理代码经常长得很机械——`return () => {...}`、`onDestroy(() => {...})`。它们各自对应「组件离开界面时该干什么」。看不懂这一层时，那些 return 看起来像冗余代码，很容易被建议删掉。

### 10.2.6 Reactive UI

把前五节合起来就是这一个词。Reactive（响应式）在这里**不是** 2.6 和 9.7 说的那个「响应式」——那两处的 Responsive 讲的是界面根据视口宽度调整排布，和这里无关；本节的 reactive 说的是：**数据变了，界面自己会重新对得上。** 两个中文词撞在一起是翻译的锅，读的时候按上下文分清：说断点、媒体查询时是 Responsive，说 state 与更新时是 reactive。

合起来的闭环是这四步：

```mermaid
flowchart LR
  U[用户行为] -->|事件处理器| S[改 state]
  S -->|框架得知数据变了| D[重新算描述]
  D -->|界面与数据对齐| P[页面上出现新结果]
```

10.1.2 里那三个麻烦，前两个是在这条闭环下消掉的：状态有了名字和归属，不再是 DOM 的副产品；一处数据影响多处界面时你只写一份描述。第三个（改很多次比改一次贵）不是描述式这个想法本身解决的——它取决于各家怎么把这条闭环落地，10.4.6 会把两家各自怎么做这件事分开讲。

顺便兑现第九章留下的那笔。9.11 第六条认知写的是「这一层不需要交互框架」，同时留了一句「第十章会加进来的是『状态由数据驱动时样式怎么跟着变』，那是另一件事」。这件事在本节的具体形状是：当外观由状态决定时，你仍然不需要框架来让样式跟着变——你只需要让状态变成一个可判断的条件。第九章 9.8 用的条件是元素上的一个属性（`data-theme`），状态由一小段脚本挂在 DOM 上；框架那一侧的差别在于，那个条件现在来自组件内存着的 state，而且同一份 state 可以同时决定几个部件的外观。样式机制一点没变，变的只有「条件从哪来」。

> **AI 可能会说：**
>
> “Make this state reactive.”
>
> **翻译成人话：**
>
> 你现在存的这份值只是一个普通变量，改它的时候没有任何人收到通知，所以界面不动。要把它换成框架认的那种数据，改动走它的赋值方法。
>
> **实际发生的是：**
>
> 一行声明被换成框架提供的那种声明（React 里通常是一个 `useState` 调用，Svelte 的 runes 写法里是一个 `$state`），所有原本直接赋值的地方，改成调用那个赋值方法。判断这件事做对了没有，只看一个现象：改数据之后界面跟着变，而且不是你手动改 DOM 得到的。

## 10.3 React

10.2 那六个词在任何框架里都要各自落地一次，React 是这一层最常被 AI 提到的那一家。这一节不按 API 顺序讲它，按 10.2 的问题讲：React 怎么描述界面（10.3.2）、怎么成为组件（10.3.3）、怎么接数据（10.3.4）、怎么存状态（10.3.5、10.3.7）、用什么机制把前几件事接进函数组件（10.3.6）、什么时候该用 Effect（10.3.8），以及它到底怎么让界面跟着状态走（10.3.9）。

一句话预告范围：React 的官方文档很长，本章只讲到「你能看懂 AI 写的组件文件」这一层。Hook 清单、自定义 Hook 的写法、并发渲染的内部机制、渲染调优都在「这里理解到这一层即可，进一步内容属于进阶主题」那一类里。

### 10.3.1 React 是什么

React 官方对自己的一句话描述是：

> React is a JavaScript library for building user interfaces.

它接着给了三条特征，第一条你在 10.1.3 已经见过了（Declarative）。第二条值得再读一次，因为它就是组件边界那条思路：

> Component-Based: Build encapsulated components that manage their own state, then compose them to make complex UIs. Since component logic is written in JavaScript instead of templates, you can easily pass rich data through your app and keep the state out of the DOM.

“keep the state out of the DOM”这句话是 React 整套设计的重心，也是 10.1.2 那个麻烦的另一面说法：别让界面上渲染出来的样子兼任数据的唯一存放处。

版本号上，`npm view react version` 现在给出的是 **React 19.3.0**，官方博客里 React 19.3 发布于 September 9, 2026。版本对本章的意义只有一件事：判断 AI 给你的写法是不是当前写法。当前官方文档默认的教学形状是函数组件加 Hook；class 组件（`class extends React.Component`、`this.state`、`componentDidMount` 那一套）并没有被删掉，官方参考里还在讲它，但它已经不是新代码的默认写法。这条判断对读 AI 输出有用：看到 class 写法，它大概是从旧资料里来的，不代表项目坏了。

有一处措辞要提前挡平，否则很容易被读者顺手当成分类结论。React 官方自称 library，而它自己的文档同时建议：新建项目 "we recommend starting with a framework"（列的是 Next.js、React Router、Expo 这些）。这两句不矛盾：前者说的是 React 只负责界面这一件事，后者说的是完整的应用还需要路由、数据这些它不管的部分。**Library 和 Framework 这两个词到底怎么分，是第十一章 11.1 要回答的问题**，本章只按官方原话引用它们对自己的称呼。

最后把 Astro 项目里的位置钉住，这是第七章已经立过的认知，本章不重讲：一个 `.tsx` 文件在 Astro 项目里的身份是「一个可以被引入的框架组件」，而不是「这个项目的入口」。页面仍然是 `src/pages/` 里的 `.astro` 文件在被路由认领（7.6.1）。React 不在场，网站照样构建、照样发布；它在场，是为了某一两块界面。

### 10.3.2 JSX

JSX 要解决的问题很具体：既然组件是「用 JavaScript

```tsx
function Card({ title }: { title: string }) {
	return (
		<article className="card">
			<h2>{title}</h2>
		</article>
	);
}
```

需要看懂的是四件事，前两件是写法，后两件是工具链。

**第一，它长得像 HTML，但它不是 HTML。** 里面那些标签由 JSX 规定，最终变成 JavaScript 里的函数调用（下面第三件）。有几处差异会直接被你碰上：`class` 在 JavaScript 里是保留字，所以 JSX 写 `className`；`for` 同理，label 关联要写 `htmlFor`；属性值可以是表达式，所以 `{title}` 用花括号而不是 `title="${x}"`；单标签必须自己闭合。这几条差异的共同原因只有一个：**这段代码的宿主是 JavaScript，不是 HTML 解析器。** 事件属性也在这条线上：JSX 里的 `onClick` 是一个 prop，不是 HTML 那个 `onclick` 属性，绑定动作由框架替你做（10.2.4）。

**第二，`.tsx` 是 JSX 加上 TypeScript 的类型。** 4.2.1 讲文件后缀时说过 JSX 这种写法要留到本章展开，这里就是那次展开：同一个文件里既要能写类型，又要能写 JSX，所以需要一个同时认这两样语法的后缀。`.jsx` 是只有 JSX 的那一半。

> **AI 可能会说：**
>
> “Convert this JSX file to TSX.”
>
> **翻译成人话：**
>
> 把文件后缀从 `.jsx` 换成 `.tsx`，然后给组件的参数（也就是 props）标上类型。界面代码本身基本不动。
>
> **实际发生的是：**
>
> 一次改名，加上一个 `type` 或 `interface` 声明，把标签上要传的属性写成明确的形状。价值在下一节：标了类型之后，父组件那里少传一个属性或传错类型，编辑器与类型检查会当场提醒你。

**第三，JSX 由工具链转换，浏览器从不认识它。** 这句话在 Astro 项目里有一个具体归属：负责转换的是 React 集成。官方对它的说法是 "By default, `@astrojs/react` uses Oxc to compile your JSX and enable Fast Refresh."，并且写明 v7.0.0 replaces Babel with Oxc to compile JSX。这和第六章 6.6.2 那条链是同一个方向——Oxc 在构建里做的就是「读语法结构、转译」那一类工作，而它转出来的东西是普通 JavaScript 模块。

本章 lab 里能直接看到转换结果。输入的是 10.3.2 开头那种带标签的写法，产物里那个组件文件（`dist/_astro/CounterReact.*.js`，524 字节）里已经没有尖括号了：

```js
function o({ step: e }) {
	let [t, n] = (0, i.useState)(0);
	return (0, a.jsxs)(`button`, {
		type: `button`,
		onClick: () => n(t + e),
		children: [`count `, t],
	});
}
```

在这份产物里检索 `<button` 的命中数是 0，检索 `jsxs` 的命中数是 2。也就是说：JSX 是一种**写法**，`jsxs(...)` 才是浏览器真正读到的东西，中间那步转换由构建做。你在 `.tsx` 文件里看到的每一个标签，都在构建阶段变成了一次函数调用。

**第四，`tsconfig.json` 里那两项是给类型检查用的，不是给转换用的。** 官方 React 集成页让你往 `tsconfig.json` 里加 `"jsx": "react-jsx"` 与 `"jsxImportSource": "react"`，很多人会以为少了它 JSX 就编不出来。本章 lab 把这条测到底了：Astro 的基线配置 `astro/tsconfigs/base.json` 里本来就有 `"jsx": "preserve"`，所以把那两项整段删掉之后，`tsc --noEmit` 的退出码仍然是 0；把 `jsx` 顶成非法值（`none`）之后 `tsc` 才报出规范错误，而**同一份配置下 `astro build` 的退出码仍然是 0**——

```text
error TS17004: Cannot use JSX unless the '--jsx' flag is provided.
```

这条区分有实际用处：如果你或 AI 说「TSX 编不出来，要加 jsx 配置」，先分清是**类型检查在抱怨**（`tsc`、编辑器红线）还是**构建真的失败**（`astro build` 的退出码与非空 stderr）。两件事的证据在不同地方，修法也不同。

### 10.3.3 Component

React 里的组件就是一个函数，加上两条约定：名字首字母大写，返回值是 JSX（或者若干返回值之一）。

```tsx
export default function PostCard({ title, date }: PostCardProps) {
	return (
		<article>
			<h2>{title}</h2>
			<time>{date}</time>
		</article>
	);
}
```

这段代码要看懂的不是语法，而是三件事的对应：

- **函数体**是这个部件「每次被使用时要做一遍的计算」；
- **参数对象**是它对外要求的输入（props，10.3.4）；
- **返回的那段 JSX** 是它对界面的描述，不是它渲染完的结果。

第三点很容易被读反：组件返回的是一份描述，页面上的 DOM 节点是 React 之后按这份描述建出来的。所以你在组件里 `document.querySelector` 找东西经常找不到——那份描述还没变成 DOM（这正是 10.3.8 那个边界的一部分原因）。

「一个文件一个组件」的写法为什么普遍，第三章 3.7.5 讲默认导出时已经给过答案，这里兑现它：组件通常是一个整体、一个入口，`import PostCard from "./PostCard.js"` 这种一句到位的用法比具名导入更贴合「这个文件就是这个部件」。首字母大写在这里不只是风格：JSX 里 `<postCard />` 会被当成一个叫 postCard 的 HTML 标签，`<PostCard />` 才是引用你的函数。

组件与第七章的 `.astro` 组件的关系，用一句话摆平：两者都在描述一块界面、都收 props、都能被引进页面；差别在**这个函数什么时候被调用**。`.astro` 组件在构建或请求时被调用一次，输出 HTML，结束（7.4.1、7.11.2 讲过 frontmatter 里那段代码）；React 组件被调用多次——每次它的数据变化都要重新调用一遍（10.3.9）。这件事是本章后面一切讨论的支点。

### 10.3.4 Props

props 是那个函数的参数。React 官方在讲 state 时用的类比就是这个：组件像函数，props 像它的入参。

```tsx
type PostCardProps = {
	title: string;
	date?: string; // 可选：调用处可以不传
	tags?: string[];
};

export default function PostCard({ title, date, tags = [] }: PostCardProps) {
	return (
		<article>
			<h2>{title}</h2>
			{date && <time>{date}</time>}
			{tags.length > 0 && (
				<ul>
					{tags.map((t) => (
						<li key={t}>{t}</li>
					))}
				</ul>
			)}
		</article>
	);
}
```

这段代码要看懂的是「类型标注落在哪」。第四章 4.4 讲 interface 时给过一句：一个项目里 `interface` 往往描述那些反复出现的形状——一个用户、一篇文章的元数据、**一个组件的参数**。最后一项在这里落地了：那个 `type PostCardProps` 不是给运行时用的，JS 运行时不看类型；它是给类型检查和编辑器用的，价值体现在两处。一处是使用处：`<PostCard titel="...">` 会被标红，少传必需的 `title` 也会被拦下。另一处是定义处：函数体里 `tags.map` 之所以能确定 `t` 是 string，靠的是那行 `tags?: string[]`。这正是第四章 4.5 那条「函数的类型写在形状里」在组件上的用法。

props 的三条边界要立住，它们与 10.2.2 一致，但在 React 里有具体的形状：

**一、组件里不要改 props。** props 是外面给进来的输入：你在函数里给它赋值，既不会通知使用你的那一头，下一次这个函数被重新调用时又会被传进来的值盖掉。官方对组件纯度给的是同一个方向的要求，而且说得比「不要改 props」更宽：props、state、context 这三种渲染时能读到的输入，一律要当只读对待（“You should always treat these inputs as read-only.”），并且「组件在渲染时绝不该改动先前已存在的变量或对象」。

**二、传下去的值经过一次转换。** 在 Astro 里使用 React 组件时，属性值要序列化再进产物（10.5.2 有实测），所以「把一个函数或一个类实例当 props 传下去」这类想法在当前 Astro 里不成立。这一条与 React 自身的规则不同（React 组件之间传函数是完全正常的），是**跨框架边界**这条线带来的限制。

**三、组件的内容另走一路。** 上面例子里 `<h2>{title}</h2>` 走的是 props；而把一坨现成的界面塞进部件「里面」——像 Astro 的 `<slot />`（7.5.3）——在 React 里对应的是那个叫 `children` 的属性。10.1.3 那个 `ReadMore` 里父级标签之间写进去的正文，走的就是这一路：`{children}` 不是外面按名字传进来的值，而是使用处那一段界面本身。具体用法本章不展开。

### 10.3.5 State

React 的 state 是那个「数据变了，界面该重算」的信号源。它的官方定义很短：

> `useState` is a React Hook that lets you add a state variable to your component.

真正的区别不在「多了一个变量」，而在**赋值的方式**。这一节只看形状，把 `useState` 的细节留给 10.3.7：

```tsx
function ReadMore({ full }: { full: string }) {
	const [expanded, setExpanded] = useState(false);
	const shown = expanded ? full : full.slice(0, 60);
	return (
		<div>
			<p>{shown}</p>
			<button type="button" onClick={() => setExpanded(!expanded)}>
				{expanded ? "收起" : "展开"}
			</button>
		</div>
	);
}
```

要看懂的是这个组件里有两份数据，命运完全不同。`expanded` 是 state：改它必须走 `setExpanded`，一改整个函数会被重新调用一遍，于是 `<p>` 里的文字和按钮文案同时更新。`shown` 是普通变量：它每次调用都从 `expanded` 与 `full` 现算出来，没人需要「更新」它。

这条分工是 React 官方文档一条反复强调的原则的形状：**能算出来的就别存进 state**。官方在讲「你也许不需要 Effect」那一页给的原话是“When something can be calculated from the existing props or state, don't put it in state”，同一页的收束清单里又说了一次：“If you can calculate something during render, you don't need an Effect.”这条原则后面在 10.3.8 还会出现一次，它是理解 AI 那句 “Lift the state up” 与那句 “Remove this unnecessary effect” 的共同前提。

还有一条与第三章的接口。3.4.6 讲展开运算符时留过一句「这也是为什么很多框架要求"不要直接改状态，而是造一份新的"」。在 React 里它针对的是**对象与数组这类 state**：如果你把一个数组 state 就地 `push` 进去再交给 setter，setter 收到的是同一个引用，React 判断不出内容变了。正确做法是造一个新数组（`[...old, x]`）再 set。这不是 JSX 的规矩，也不是所有框架的规矩（Svelte 那边在 10.4.4），它是 React 判断「有没有变化」这件事的方式带来的要求。官方把这条写在 state 那一节里：In React, state is considered read-only, so you should replace it rather than mutate your existing objects（state 被视为只读，所以要用替换，而不是就地改原来那个对象）。至于 React 具体怎么判断变没变，属于本章要挡在外面的那一层。

### 10.3.6 Hook

Hook 是函数组件用来接上 React 能力的一种机制。这个定义听起来绕，绕的原因是它本来就是个语法层面的约定而不是某种运行时对象：React 的函数组件只是一个普通函数，它没有 `this`、没有实例，所以「组件要有一份自己的状态」这件事必须靠调用某个函数来接入——那个函数就叫 Hook。

官方文档把 Hook 分成六组：State、Context、Ref、Effect、Performance、Other，再加一类“Your own Hooks”。这份清单本章不逐个讲，只需要它给出两个信息。

**第一，Hook 的名字就是它的类型标记。** 官方直接给了命名这条规则：Functions whose names start with use are called Hooks in React。`use` 前缀不会让一个函数获得任何运行时待遇，它是留给人和检查工具的记号——React 自己记的是同一个组件每次渲染里那串调用的稳定顺序（stable call order on every render of the same component），名字和调用位置不合法由 lint 规则来抓。于是你在 AI 生成的文件里看到三种 `use` 开头的东西，身份不一样：

| 你在文件里看到                        | 它的身份                                                                        |
| ------------------------------------- | ------------------------------------------------------------------------------- |
| `useState`、`useEffect`、`useContext` | React 内置的 Hook，能在任何函数组件里用（官方明令不要在 class 组件里调用 Hook） |
| `useEffectEvent`、`useActionState`    | 同样内置，但较新，旧教程里查不到；出现它们不代表项目版本有问题                  |
| `useCounter`、`useFetchPosts`         | 项目自己写的 Hook（把可复用逻辑抽出去），名字是本地约定                         |

**第二，「Hook 顺序」这件事不需要你去背。** 官方那条规则最常被违反、也最容易被 AI 写错的一半是：只能在顶层调用，原话是 always use Hooks at the top level of your React function, before any early returns——不能在条件语句或循环里调用。你不需要理解它为什么成立，只需要在遇到「界面上某块时有时无、控制台提示 Hook 数量对不上」这类症状时，知道排查点是这个。

顺手挡一个撞名：第七章 7.9.1 引过官方那句 "hooks into the build process"，那里的 hooks 是英文动词「挂进」；本节的 Hook 是 React 的名词。两者只在语言表面上有关系。

### 10.3.7 useState

`useState` 是 state 那条形状的具体 API。它一次调用返回**两个**东西，官方说法是返回一个恰好有两项的数组：第一项是当前状态，第二项是那个会触发更新的 setter。

```tsx
const [count, setCount] = useState(0);
setCount(count + 1);
```

三个具体的易错点，都出自官方文档明写的行为：

**一、`useState(0)` 里那个初始值只在第一次生效。** 函数每次被重新调用都会重新执行到底，但那份状态不是每次从 `0` 重新开始——React 把它记在组件外面。这带来一个副作用：如果你把「从 props 算出来的初值」写进 `useState`，后面 prop 变了，state 不会跟着变。这类「我改了它为什么没跟着改」的报错，根常常在这一行。

**二、setter 是替换，不是修改。** 官方原话是 The set function only updates the state variable for the next render——setter 只更新「下一次渲染」的那份状态。于是两件事连着成立：调用 setter 之后紧接着读那个变量，读到的还是旧值（这在官方文档里专门被列成一个常见困惑）；而界面会在下一次渲染里用新值。

**三、连续多次更新会被合并。** React batches state updates——一次事件处理器里调用两次 setter，界面不会更新两次，而是这一轮跑完后统一更新。它解释了一件你大概见过的事：AI 在同一个处理器里连着 set 好几样东西，界面一次换成最终样子，没有中间闪烁。

### 10.3.8 useEffect

Effect 是本章最需要按官方口径讲的一个词，因为它是 AI 最容易顺手加进来的东西。React 给它的定义只有一句：

> `useEffect` is a React Hook that lets you synchronize a component with an external system.

同一页在注意事项里给了那条判据，原话：**If you're not trying to synchronize with some external system, you probably don't need an Effect.**

这里的外部系统有明确定义——不是「任何不在组件里的代码」，而是「不受 React 管的那段东西」：一个 WebSocket 连接、一个第三方图表库、浏览器的订阅接口、localStorage 这类。它给的形状是：

```tsx
useEffect(() => {
	const room = createConnection(roomId);
	room.connect();
	return () => room.disconnect(); // 清理：组件离开时把外部那头断开
}, [roomId]); // 依赖数组：这些值变了要重做一遍
```

这段代码需要看懂的是四个部件，其中两个是概念而不是 API 名：连接与断开成对出现，以及那个数组决定何时重来。官方的说法是：commit 时如果依赖变了，React 会先用旧值跑一遍 cleanup 再跑新的；组件从 DOM 上被移除时也会跑一次 cleanup。这就是 10.2.5 那条「凡是绑了外面东西的都必须有对应解绑」在 React 里的落地形状。

反过来，三类最常见的误用也是官方文档专门列出来反对的，值得先记住，因为 AI 生成的代码里它们出现频率很高：

| 误用形状                                                                | 它错在哪                                                                                                                                                                                                                                                               |
| ----------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 在 Effect 里 `setX` 只是想把某个值算出来（比如根据 props 得到一段文本） | 这该在渲染时直接算。官方原话是“If there is no external system involved … you shouldn't need an Effect.”，省略号处那句英文是 for example, if you want to update a component's state when some props or state change（比如你想在 props 或 state 变化时更新组件的 state） |
| 在 Effect 里响应用户动作（点击后写 localStorage、提交表单）             | 用户动作有对应的地方：事件处理器。官方那句边界很清楚：Code that runs because a component was _displayed_ should be in Effects, the rest should be in events                                                                                                            |
| 在 Effect 里做「组件一显示就跑一次」的动画库初始化，但没写清理          | Effect 的价值一半在返回的那个清理函数上；漏了它，那个部件被撤走之后外部对象还在跑                                                                                                                                                                                      |

> **AI 可能会说：**
>
> “Remove this unnecessary `useEffect`.”
>
> **翻译成人话：**
>
> 这段 Effect 干的活不需要「和外部系统同步」，它要么该在渲染时直接算出来，要么该挪进事件处理器。删掉它，行为不变，代码少一层。
>
> **实际发生的是：**
>
> 一次删除加一次搬家：`useEffect` 整块删掉，里面的表达式上移到函数体顶部（变成每次渲染现算的值），或者塞进那个 `onClick` 里。判断这句话是否成立，只需要问一句：这段代码要同步的对象是不是 React 之外的什么东西？如果不是，它就是可以删的那一类。

顺便一句旧口径：早期教程常写「页面加载时就用 useEffect」。这句话把「组件被显示」说成了「页面加载」，两者并不等价——组件可能因为界面上某个条件成立才出现，也可能带着不同的参数被反复更新。按现在的口径读，Effect 关心的是「这个部件与外部系统的同步」，与页面第一次加载没有必然关系。

### 10.3.9 React Rendering

这一节把 10.1.3 那句「描述界面」和 10.3.5 那句「数据变了」接起来，讲 React 到底按什么顺序做事。官方把它分成三步，本章 lab 那份代码对应的就是这三句：

```mermaid
flowchart LR
  A[触发渲染<br/>调用 setter] --> B[渲染：React 调用你的组件<br/>算出该显示什么]
  B --> C[提交：React 改动 DOM]
```

对应的官方原话是：Once the component has been initially rendered, you can trigger further renders by updating its state with the set function；After you trigger a render, React calls your components to figure out what to display on screen；After rendering (calling) your components, React will modify the DOM.

需要看懂的是中间那一步的**代价形状**：状态一变，React 重新调用那个函数，整个描述重新算一遍，然后才决定 DOM 上要动哪里。这就是「render（渲染）」在 React 语境里的准确含义——调用你的组件函数，而不是往页面上画东西。它也和你的直觉可能有出入的两处是：

- 函数重跑不等于界面重画。DOM 只在必要的地方改动；这一步（怎么比较、怎么改）的实现属于 React 内部，本章不进去。
- 函数重跑会把你函数体里的普通变量全部重新算一遍（10.3.5 里那个 `shown` 就是这样），所以「在渲染时算」不需要任何额外机制，而「在 Effect 里算然后再 setState」多绕了一圈——这就是上一节那条原则的来处。

在这个形状上还长出了两样你将在 AI 输出里遇到的东西。

一样是**优化类 Hook 的位置**。既然每次状态变化都要重跑函数，那么函数里那些昂贵计算就被反复执行，于是有了 `useMemo` / `useCallback` / `React.memo()` 这组「手动记住结果」的工具。React Compiler 是针对这组的自动化：官方说法是 React Compiler is now stable，automatically optimizes your React application at build time，作用是 eliminating the need for manual `useMemo`, `useCallback`, and `React.memo`；但它同时写着 While the compiler is still an optional addition to React today（编译器今天仍是可选的附加项）。这条对读代码的实际影响是：AI 少写 `useMemo` 不等于它忘了优化；反过来，一个项目里没有 `useMemo` 也不等于没做优化，可能只是编译器代做。顺带一条边界：Astro 的 React 集成里那个开关（`compiler: true`）在官方页面上仍被标为 experimental Oxc React Compiler，与 React 自己那句 stable 是两码事——两处措辞各自负责各自的产品。

另一样是**开发阶段的更新方式**。第六章 6.3.3 讲热替换时说过「改代码不丢状态需要框架那套集成配合」，第七章 7.9.2 落了「由集成提供」这条结论。本章补上它在 React 一侧的名字：官方 React 集成页那句 "uses Oxc to compile your JSX **and enable Fast Refresh**" 就是同一件事——Fast Refresh 的作用对象是组件的状态：你在输入框里打到一半，改了旁边的样式，界面更新但不把你打的字抹掉。这属于开发阶段的行为，与生产构建无关，也不改变 10.5 那条「有没有客户端 JS」的判断。

## 10.4 Svelte

Svelte 在 Astro 项目里出现的机会比 React 少一些，但它对本章那个问题回答得更干净：它把「框架层做的事发生在什么时候」这个问题摆到了明面上。而且它是本章断代问题最尖锐的一层——同一份 `.svelte` 后缀，里面可能装着两代完全不同的写法。

### 10.4.1 Svelte 是什么

官方文档给的定义是一句很长的话，值得整句读完，因为它同时交代了定位和方法：

> Svelte is a framework for building user interfaces on the web. It uses a compiler to turn declarative components written in HTML, CSS and JavaScript...into lean, tightly optimized JavaScript.
> （官方原文那个省略号处插着一段示例代码，这里按它省略号本身的写法接成一句。）

拆开看有三层意思。第一，它自称 framework，而不是 library——这与 10.3.1 引过的那句自我定位不一样。两个词各是官方对自己的说法，本章不替它们归类：怎么区分 Library 与 Framework 是 11.1 要回答的问题。第二，声明式（declarative）这个词与 React 那条特性讲的是同一件事（10.1.3）。第三，也是最实在的一层：**它把工作重点放在编译器上。** 官方对组件文件的说法是：They are written into `.svelte` files, using a superset of HTML——你写的是 HTML 的一个超集，编译器负责把它变成精简的 JavaScript。

版本上现在这条线是 Svelte 5，`npm view svelte version` 输出 svelte 5.57.1。在 Astro 里的当前事实要说准：官方 Svelte 集成的描述是 enables rendering and client-side hydration for your **Svelte 5** components，peer 依赖里收的是 `svelte ^5.43.6`；同一页还写着 For Svelte 3 and 4 support, install `@astrojs/svelte@5` instead。也就是说，装当前集成就是在用 Svelte 5 这条线，旧版本要用旧集成——这与 9.4.6 那张 Tailwind 断代表是同一种形状，只是这次的交叠范围在包与主版本的配对上——装当前集成就只能配 Svelte 5；组件文件里那一代旧写法仍然能跑，那是另一件事（10.4.3）。

有一句话本章要挡住，因为它是 AI 讲 Svelte 时最常用也最容易说过头的一句：**「Svelte 是零运行时的框架」不成立。** 官方自己称 Svelte 为 framework，而本章 lab 里那个加了客户端指令的 Svelte 岛，往浏览器发出的 JavaScript 有三块：组件自己 404 字节、Astro 侧的渲染器 884 字节、Svelte 运行时 27,869 字节。它确实比本章 React 那一组小得多——本章那个加了指令的 React 页面，三块载荷是 524 字节组件加 212,922 字节渲染器再加 7,899 字节共享块——但「小得多」和「没有」是两件事。可以稳妥说的是：Svelte 把更多工作放在编译阶段，运行时那部分承担得更少。

### 10.4.2 Svelte Component

一个 `.svelte` 文件就是一个组件，里面是三块东西拼在一起：脚本、标记、样式。官方 overview 给的第一段例子就是这个形状：

```svelte
<script>
	function greet() {
		alert("Welcome to Svelte!");
	}
</script>

<button onclick={greet}>click me</button>

<style>
	button {
		font-size: 2em;
	}
</style>
```

需要看懂的是这三块各自住在哪一层。`<script>` 是组件自己的逻辑（里面声明的东西怎么才算 state，要看这个文件处在哪一代写法里，10.4.3 与 10.4.4 分别讲）；标记那块写的是 HTML 的超集，`{greet}` 那种花括号里放的是一个 JavaScript 表达式；`<style>` 是**这个组件的样式，默认只在组件内部生效**。

第三块正是第九章交下来的那笔债，本章在这里兑现它。9.6.2 讲过 Astro 给 `.astro` 组件的样式加作用域标记（`data-astro-cid-*`，实测在 7.4.4），9.5 讲过 SCSS 在构建期把嵌套展平。Svelte 走的是同一家族里的第三条路：编译器给样式加一个基于组件样式哈希的类名。官方说法是：

> This works by adding a class to affected elements, which is based on a hash of the component styles (e.g. `svelte-123xyz`).

这一条在产物里看得很直白。那个没有加任何客户端指令的 Svelte 组件，服务端交出的那一页 HTML 全文只有两行（合计 294 字节）：

```html
<!DOCTYPE html>
<html lang="zh-CN">
	<head>
		<meta charset="utf-8" />
		<title>P3 无指令</title>
		<style>
			button.svelte-13olauf {
				padding: 2px 6px;
			}
		</style>
	</head>
	<body>
		<h1>P3 · 只出 HTML 的 Svelte 计数器</h1>
		<!--[--><button type="button" class="svelte-13olauf">count 0</button
		><!--]-->
	</body>
</html>
```

两件事同时成立：样式被带进了产物（9.6.3 讨论的「谁拥有这个类名」在这里由编译器代答），而页面里没有任何框架运行时——这一页只有 294 字节 HTML，`astro-island` 计数 0。按钮两侧的 `<!--[-->` 与 `<!--]-->` 是 Svelte 服务端渲染留下的注释，10.5.4 会用到它们。这就是本章位置图里那条虚线的另一侧：**组件的样式机制与组件是否被接管，是两件独立的事。** 顺带一句边界：这个作用域也有逃生口，官方给的是 `:global(.xxx)` 这种单选择器写法，和 `:global { ... }` 这一整块写法。它们与 Astro 那一套（9.6.2 实测过的 `:global()`）是同构的东西，机制本章不重讲。

`<style>` 之外还有两块内容本章刻意不进：模板里的控制结构（条件、循环、等待）与动画相关属性。它们属于「跟着 Svelte 教程写代码时才会需要」的那一层，读过一次就够了，理解 AI 输出不需要。

### 10.4.3 Props

Svelte 5 里，组件对外的输入用 `$props()` 声明：

```svelte
<script>
	let { step = 1 } = $props();
</script>

<p>每次加 {step}</p>
```

`let { step = 1 }` 这个写法没有任何魔法：它就是第三章 3.4.5 讲过的解构赋值，那个 `= 1` 是 3.3.5 讲的参数默认值。所谓 props 声明，其实是「把外面传进来的那个对象解构掉」，这与 10.3.4 里 React 的函数参数是同一个意思，只是宿主从函数参数换成了一个 rune 调用。第三章那条默认值规则在这里照旧成立：**默认值只在取到 `undefined` 时生效**，父级显式传 `null` 不会被 `1` 兜住（3.4.5 里就是这句）。

这里要处理本章最重要的一次断代，因为你在旧项目和旧教程里看到的不是这一行，而是：

```svelte
<script>
	export let step = 1;
</script>
```

`export let` 是 Svelte 3/4 的 props 写法。它今天处在哪，官方给的话很克制：Svelte 5 introduced some significant changes to Svelte's API, including runes, snippets and event attributes，紧接着是 some Svelte 3/4 features are **deprecated (though supported for now, unless otherwise specified) and will eventually be removed**。注意这句话的两个部分都被官方写上了：一边是 deprecated（官方确实用了这个词），一边是 supported for now（现在仍然能用）。两边都不能被省略掉，否则会得出两种错的结论：说「早删了」，读者会在旧项目里以为代码坏了；说「还能用所以没关系」，读者会一直照旧写法让 AI 生成新代码。

**这一代与上一代之间有一条硬线，本章实测到了它的位置。** Svelte 官方把两者称为 legacy mode 与 runes mode，并写明 Once a component is in runes mode (which you can opt into by using runes, or by explicitly setting the runes: true compiler option), legacy mode features are no longer available.——括号里那句是官方自己给的进入方式：组件里用到 runes，或者把编译器选项 `runes` 显式设成 true。本章 lab 按这句话做了一次正反两面的实验：

| 实验     | 输入                                                              | 结果                                                                                                                                                     |
| -------- | ----------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 纯旧写法 | `export let step` + `$: doubled = count * 2` + `on:click={...}`   | 构建成功，退出码 0；**stdout 与 stderr 里没有任何 deprecation 或 legacy 提示**（这两个词在两份日志里各命中 0 次）                                        |
| 新旧混写 | 同一个 `<script>` 里 `export let step` 与 `let count = $state(0)` | 构建失败，退出码 1，stderr 原文：Cannot use `export let` in runes mode — use `$props()` instead，并给出链接 `https://svelte.dev/e/legacy_export_invalid` |

这张表对读 AI 输出的意义比它看起来大。第一行说明：**旧写法不会自己报警。** 你或 AI 沿用 `export let`、`$:`、`on:click`，页面照样构建、照样跑，构建过程不会提醒你这是上一代的写法，也不会告诉你它已经和 `$state` 不能共处。第二行说明：混用是会被当场拦下的，报错原文里那句“use `$props()` instead”已经告诉你该怎么改。

> **AI 可能会说：**
>
> “This Svelte component still uses `export let` — let's migrate it to runes.”
>
> **翻译成人话：**
>
> 这个文件的 props 和状态还是按 Svelte 3/4 的方式声明的。改成官方现在的那套写法：`$props()` 拿输入，`$state()` 拿内部可变数据。
>
> **实际发生的是：**
>
> 同一个 `.svelte` 文件里的声明被换掉，所有赋值改成走 runes，可能还要顺带把 `on:click` 改成 `onclick`、`<slot>` 改成 snippet。这是一次语法代际的迁移，不是给变量换个名字：改动会波及整个文件，而且改完这个文件就不能再混用上一代写法。所以值得先问一句：为什么要现在改——是有别的东西要接进来，还是只是风格？前一个是理由，后一个不是。

### 10.4.4 Reactive State

Svelte 5 里，一个变量「可变且界面会跟着变」这件事由 runes 显式标出来。官方对 `$state` 的定义是：

> The `$state` rune allows you to create reactive state, which means that your UI reacts when it changes.

参考条目里更短：`$state` — Declares reactive state。派生的值用 `$derived`，与 10.3.5 里那个 `shown` 对应：它不存数据，只从别的数据算出来。要跑一次和外部系统同步的动作时用 `$effect`。于是 10.2 那六个概念位在 Svelte 各有落点：三个直接对应到一个 rune——props 是 `$props()`，state 是 `$state()`，Reactive UI 就是 runes 本身；Component 是一个 `.svelte` 文件（10.4.2），Event 是一个普通属性（10.4.5），这两个走的是文件与语法的形状；Lifecycle 这一位由 `$effect` 与 `$effect.pre` 承担，旧的 `beforeUpdate` / `afterUpdate` 到了 runes 模式会被编译器直接拒收，而「进出」那一半仍然有 `onMount` / `onDestroy`。

这里有一处与 React 的实质差别，它正好落在本章的判据上。React 那边，官方把 state 视为只读、要求你替换而不是就地修改（10.3.5 末尾那条）；Svelte 这边，官方对数组与对象的说明是：when `$state` is used with an array or a simple object, the result is a **deeply reactive state proxy**——它给你的是一个可变的代理对象，`items.push(x)` 这种写法在这一侧是正常工作的。**同一条「改数据」的动作，在两家的要求相反。** 这不是谁对谁错，是两条实现路线的必然差别，也是「AI 把 React 的写法照搬进 `.svelte` 文件」时最容易露馅的地方。

`$effect` 的官方告诫与 React 那句是同向的：Generally speaking, you should not update state inside effects, as it will make code more convoluted and will often lead to never-ending update cycles。两家都在说同一件事：Effect 不是数据的来源，它是与外部系统同步的地方。

最后补一句模式切换，因为它会在真实项目里被碰上：一个文件到底算哪一代，可以显式指定——官方的 `<svelte:options>` 里有 `runes={true}`（强制进 runes 模式）与 `runes={false}`（强制 legacy 模式）两个取值。你在旧项目里看到这一行，读法是：这个文件被钉死在某一代写法上，不是随手写的。

### 10.4.5 Event

Svelte 组件里的事件写法是 `onclick={greet}`——10.4.2 那个官方例子里就有它。这一行的身份，10.2.4 那条判据同样适用：它不是新的浏览器事件体系，而是框架提供的声明式写法，事件仍由浏览器发出、仍按第二章与第三章讲的传播路径走。

Svelte 这边的事件属性写法有一条明确的方向。官方对 runes 模式的说法是：In runes mode, event handlers are just like any other attribute or prop。正因为它是普通属性，大小写就真的有意义——官方明写 Event attributes are case sensitive：`onclick` 听的是 `click` 事件，而 `onClick` 听的是一个叫 `Click` 的自定义事件，「这样才能听那些名字里带大写字母的自定义事件」。这一处与 React 正好错位：React 组件里的点击处理器写的就是 `onClick`，而且那边会提醒——开发版的 react-dom 会当场指出来，原文里那个 `%s` 会被填成你写的属性名：Invalid event handler property `%s`. React events use the camelCase naming convention, for example `onClick`.（两句同族的告警都能在该项目实际装的 react-dom 开发版文件里原样检索到，只是分别出自渲染的两侧：上面那句出自服务端那一步，也就是 Astro 的岛先在服务器上出 HTML 的那一步；浏览器挂载那一步打的是另一句，Invalid event handler property `%s`. Did you mean `%s`?——两句都以 Invalid event handler property 开头，差在后半句给的是命名约定还是候选名字。）Svelte 这一侧则是安静地不响：`onClick={handler}` 编译出来的是给一个叫 `Click` 的自定义事件挂监听（`$.event('Click', ...)`），构建阶段一声不吭。也就是说 `onclick={...}` 在语法上就是一个普通属性，而不是一个带命名空间的指令。旧写法 `on:click={...}`（以及带修饰符的 `on:click|once|capture={...}`）属于上一代；官方迁移指南给的对应动作是把冒号去掉、改成事件属性。这条与 10.4.3 那张表同属一次断代，读旧文件时按同一把尺子判。

有一处容易看错的地方值得点出来：`onclick={greet}` 传的是**函数本身**，`onclick={greet()}` 传的才是**当场调用的结果**；包一层写成 `onclick={() => greet()}` 传的仍然是函数，只是为了带上事件对象或多带几个参数——这正是第三章 3.3.4 那句「函数本身与调用函数是两件事」在这一层的用法。它和 `onclick="greet()"` 那种 HTML 属性字符串写法不是一回事，后者是第二章 2.7.5 讲的 attribute，浏览器要把它当代码解析。这一处本章只按语法讲：两种写法在产物层面的差别不在本章的检索范围内。

### 10.4.6 Svelte 与 React 的基本区别

这一节的差别可以画成两件事各自发生在什么时候：

```mermaid
flowchart LR
  subgraph R[React]
    R1[声明界面的函数] --> R2[运行时被调用] --> R3[按结果改动 DOM]
  end
  subgraph S[Svelte]
    S1[声明界面的组件文件] --> S2[编译期翻成精简 JS] --> S3[运行时只做剩下的活]
  end
```

两张子图各自到 DOM 为止：左边那条把力气花在运行时反复调用你的函数，右边那条把力气花在构建阶段的一次翻译。这张图不表示谁更快——它只把「工作发生在什么时候」这个差别画出来，量出来的差别在下面的表格里。

先把一句话挡在前面：这一节不排名。「哪个更先进、哪个更快、哪个更流行」都不是本章能回答的问题，也不是理解一段代码需要的问题。要看的是两家的**默认思路**分别把工作放在哪。

| 要看的是                                  | React                                                                      | Svelte                                                                           |
| ----------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| 数据住在哪                                | `useState` 之类的 Hook，官方要求按只读处理、变化靠替换；派生值在渲染时现算 | `$state()` 造出的响应式状态（对象与数组是深度可变的代理）；派生值用 `$derived()` |
| 事件属性                                  | `onClick={...}`（驼峰）                                                    | `onclick={...}`（runes 模式下与普通属性无异；旧写法是 `on:click`）               |
| 样式                                      | 组件模型里没有内建样式，样式靠外部方案                                     | 单文件里 `<style>` 是组件的一部分，编译器加哈希类名作用域（10.4.2）              |
| 运行时体量（本章 lab 两个接管页各测一次） | 组件 524 + 渲染器 212,922 + 共享块 7,899 字节                              | 组件 404 + 渲染器 884 + 运行时 27,869 字节                                       |

表格最后一行的正确读法要多说一句，因为它连着 2.7.7 留下的那条伏笔。那一节讲修改 DOM 时说过「框架存在的很大一部分理由就是替你做这件事：把多次修改攒起来，一次性地应用到 DOM 上」——那是**一条路线**的说法：React 官方对渲染过程的描述就是「先调用组件算出结果，再改 DOM」，攒起来一次改是这个过程中的现象。Svelte 的官方描述里没有这一步：它把力气花在编译阶段，让生成的代码更直接。两条路线都真的往浏览器发 JavaScript（表格最后一行是证据），差别在**谁承担更多工作**：一个偏向运行时，一个偏向编译期。

这就是「看到 `.tsx` 和 `.svelte` 时，知道它们都属于交互组件层，但表达方式不同」的具体含义。两种后缀里你都会找到 10.2 立的那六个概念位——组件、props、state、事件、Lifecycle、Reactive UI——但每一样的拼法不一样，而且各自还有内部的语法代际。在这六位之外，两家还各带一件自己的样式安排方式：React 那一族没有内建样式，Svelte 把它写进组件文件（10.4.2）。读的时候先问三个问题，其中只有「哪种写法」这一问在这节之前答过，另两问分别在 10.5 与 10.6：这个文件属于哪一层（10.5）、它用的是这一家的哪一代写法（10.3.1、10.4.3）、这份数据该住在哪（10.2.3、10.6）。

## 10.5 React、Svelte 与 Astro

10.3 和 10.4 讲的是两个框架自己那一层。这一节把它们放回 Astro 项目里——这也是本章最容易被读歪的一段：一个 `.astro` 文件里同时出现一个 `.tsx` 组件和一个 `.svelte` 组件时，页面上到底有几种「组件」。

第七章已经把这条线画过一次，立场很明确（7.1.4 那句「组件是前端界的通用想法，不是某一个框架的专利」）。本节不重画那张图，只把三种身份钉牢，然后回答 10.2 留下的那个问题：这些部件各自的数据从哪来、活多久。

### 10.5.1 Astro Component

`.astro` 组件的身份第七章 7.4.5 已经定义过：一个 frontmatter（构建或请求时执行的那段代码）加一段模板。它在这里只需要被记成一种东西——**只在服务器上被调用一次、产出 HTML 的部件**。

由此带出两条与本章直接相关的性质。第一条：它没有水合（7.8.3 讲过这件事的判据），所以也不存在「组件内部有一份数据、变了之后要通知别人」这条回路。7.5.2 讲 Astro props 时给的就是这句：props 只从使用处流向被使用的组件，而且 `.astro` 组件没有水合，也就不存在「组件自己改状态、再通知父级」这条回路。第二条：它的 props 在服务端就被消费掉了。第七章 7.11 那条链里，`.astro` 组件的参数不需要变成产物里的什么东西，因为函数执行完，HTML 就写死了。

这两条合起来给了一个非常好用的读法：**如果一个部件需要在浏览器里维护一份会变、而且变了要推动界面更新的内部数据，它就不该是 `.astro` 文件。** 注意判据是那份数据的性质，不是「有没有数据」——`.astro` 的 frontmatter 也算值，只是那份值随这一次调用一起结束（7.4.1、7.11.2）。这不是限制，是分工——7.8.8 已经论证过「不是所有组件都需要 Hydration」，那里那个只需 `addEventListener` 的卡片高亮就是正面例子：一段 140 字节的 `<script>` 足够，不需要 state，也就不需要框架。

### 10.5.2 Framework Component

Framework Component（框架组件）指 React、Svelte 这类框架写的组件被引进 Astro 页面时的身份。第七章给过这个认知，本章原样接过：这个 `.tsx` 文件在 Astro 项目里的身份是「一个可以被引入的框架组件」，而不是「这个项目的入口」。

它和 10.5.1 那条身份的差异，全部集中在**跨边界那一次交接**上。框架组件的 props 不会在服务端被消费掉就结束——它要活着到浏览器，因为接管之后组件还要靠它继续算。第七章 7.11 讲岛时看过这件事的形状（props 被序列化进产物，作为接管时的输入），本章 lab 把这条测到了具体的字节。这是一个 React 岛标签上的 `props` 属性原文：

```html
props="{&quot;label&quot;:[0,&quot;点了也不知道&quot;],&quot;onGo&quot;:[0,null],&quot;lookup&quot;:[0,{&quot;a&quot;:[0,&quot;普通对象&quot;]}]}"
```

三个信息在这一行里。第一，props 真的变成了一段 JSON 文本挂在 HTML 上（`&quot;` 是属性值里的引号转义）。第二，每个值都被包成一个两项数组 `[类型标签, 值]`，标签 `0` 表示「原样」。第三，也是最要留意的一条：**`onGo` 那一格是 `null`。** 我在页面文件里传给它的明明是一个函数，到这里变成了 `null`——函数没有被序列化，也没有任何报错：构建退出码 0，stdout 与 stderr 里 `serializ`、`function`、`warn` 这些词的命中数各为 0。

这与官方的限制句正面对上：Props that are passed to interactive framework components using a `client:*` directive must be serialized（能被序列化才能传），并且 Astro does not serialize every type of data structure；官方还专门举了这个例子——passing functions to hydrated components is not supported because Astro cannot pass functions from the server in a way that makes them executable on the client。

但「哪些类型能过这道门」不是玄学：同一页另一个岛的 `lookup` 传的是一个 Map，那一行的原文是——

```html
props="{&quot;label&quot;:[0,&quot;Map
这一份&quot;],&quot;onGo&quot;:[0,null],&quot;lookup&quot;:[4,[[1,[[0,&quot;a&quot;],[0,&quot;Map
里的值&quot;]]]]]}"
```

`4` 这一格是类型标签。页面里那段固定内联的接管脚本带着完整的解码表，`4:t=>new Map(c(t))`、`3:t=>new Date(t)`、`2:t=>new RegExp(t)`、`5:t=>new Set(c(t))` 都在表里。也就是说：**能过去的类型是有清单的，Map 与 Date 这类过得去，函数过不去，而且过不去的时候是静默的。** 这条读法在很多报错上都用得上——「组件里那个回调是 undefined」这类问题，根常常就在这道边界上，而不在组件代码里。

样式那件事也落在这一节。框架组件的样式怎么带进来，是第九章明确交给本章的两个麻烦之一，答案分两半：

- Svelte 组件自带这一格。它的 `<style>` 是组件文件的组成部分，编译器给它加哈希类名做作用域（10.4.2 的实测就是一份产物证据）。
- React 组件模型里没有内建样式。它的界面描述只负责结构，样式要靠外面那套（第九章讲过的哪一路都行），本章不列方案名。

9.5 那句「框架组件里的 `<style lang="scss">` 同样成立」在这里有了准确的落点：那个说法针对的是 Svelte 这一侧的 `<style>` 块——它会经过 Svelte 编译器处理，`lang` 属性交给谁处理、按什么顺序处理，属于第六、九章已经讲过的那条链，本章不重讲。

### 10.5.3 Island

岛（Island）这个概念是第七章 7.8.1 建立的，本节不重复它的定义，只补一句本章视角的性质：**岛是「一段 HTML + 一份可序列化的输入 + 一个加载时机」的组合**。

三份信息都在产物里看得见。同一次构建里那一页并着两个岛，下面两行是它们的标签原文，逐字符照抄：

```html
<astro-island
	uid="Z1pHOsi"
	prefix="r2"
	component-url="/_astro/CounterReact.BqH75p79.js"
	component-export="default"
	renderer-url="/_astro/client.CLhIxG29.js"
	props='{"step":[0,2]}'
	ssr
	client="visible"
	opts='{"name":"CounterReact","value":true}'
	await-children
>
	<astro-island
		uid="Z12H8pU"
		component-url="/_astro/CounterSvelte.DwQ7Rva9.js"
		component-export="default"
		renderer-url="/_astro/client.svelte.CvVQiAQo.js"
		props='{"step":[0,3]}'
		ssr
		client="idle"
		opts='{"name":"CounterSvelte","value":true}'
		await-children
	></astro-island
></astro-island>
```

要看懂的是每个岛**各自带着自己的加载时机与自己的渲染器**：`client="visible"` 那个（进入视口才接管）和 `client="idle"` 那个（首屏忙完再接管）在同一页上互不打扰，各自的 `renderer-url` 指向各自框架的适配代码。这就是 7.8.1 那句「每个岛独立渲染、独立接管」在产物里的样子。

由此能纠正一个常见的读错：客户端指令选的是**这份 JS 什么时候加载并接管**，它不改变组件本身怎么写。同一个 React 组件，你给它 `client:load` 还是 `client:visible`，它的 `.tsx` 文件一行都不用动；反过来，把组件从 React 换成 Svelte，指令照写不误，但整个文件要重写。前一件事发生在页面文件的那一行标签上，后一件事发生在组件文件里。

### 10.5.4 Hydration

水合的定义在 7.8.3 已经给过，本章不重讲——那里的判据也照用：「这一层只讲到哪个部件被接管、什么时候接管」，接管之后组件内部怎么维护状态、怎么复用 DOM，是交互框架那一层的事。7.8.3 那句话现在可以补完：**它同名，问的是不同层。** 这一节说的是框架那一层的「接管之后」。

接管之后发生的三件事，本章 lab 与官方文档能对上：

1. **浏览器读那份 HTML，然后加载组件与渲染器。** 这是页面多出来的那些 JS 的全部来路。本章实测的代价：React 那一组是组件 524 字节 + 渲染器 212,922 字节 + 被前两块共同引用的共享块 7,899 字节，Svelte 那一组是 404 + 884 + 27,869。那两个各自只装一个岛、都用 `client:load` 的页面，另外都带着同样的两段内联脚本（130 与 4,380 字符），那是 Astro 自己的接管装置。
2. **框架用它拿到的 props 建立自己的第一份 state。** 10.3.7 那条在这里第一次生效：`useState` 的初始值只在第一次渲染起作用——而「第一次」正是接管那一刻。所以接管前 HTML 里显示的值和接管后组件算出的值可能不是同一份来源：前者是服务端渲染时算出来的，后者是 state 的初值。这类「接管的一瞬间界面跳了一下」的现象，根在这两处数据各算各的。
3. **组件从此刻起开始响应数据变化。** 之前那一段 HTML 是结果，之后它有了自己的、会变的内部数据（10.2.3）。

整条链的形状：

```mermaid
flowchart TD
  A[构建：Astro 渲染页面] --> B[HTML 里已经放好部件渲染出来的结果]
  B --> C{标签上写了 client:* 吗}
  C -->|没有| D[到此为止：浏览器只拿到 HTML]
  C -->|有| E[浏览器取组件 JS 与框架运行时]
  E --> F[用 props 建第一份 state]
  F --> G[此后数据一变，框架重算界面]
```

中间那个分岔是这一节的重点：同一段界面，走左边还是走右边，差别只在标签上那一个属性；一旦走右边，浏览器要多下载的东西就由不得你了（上面第 1 条那组数字）。

React 与 Svelte 在这一步上有一处差别，本章只能给到边界这一层：React 官方描述的接管是「调用组件算出要显示什么，然后改动 DOM」；Svelte 侧的说法不一样：官方迁移指南有一节就叫 Hydration works differently，正文是 Svelte 5 makes use of comments during server-side rendering which are used for more robust and efficient hydration on the client——它靠服务端渲染时留下的注释标记来找回界面对应的部件。你在 10.4.2 那段产物里看到的 `<!--[-->` 与 `<!--]-->` 就是这些注释。两者的共同点是同一件事：**接管需要组件的代码在浏览器里再执行一次。** 这也是 7.8.8 那条判断的依据来源——不需要交互的部件，就不该为它付这份 JS。

> **AI 可能会说：**
>
> “Add `client:load` so the counter works.”
>
> **翻译成人话：**
>
> 那个组件现在只输出了 HTML，浏览器里没有它的代码，所以点它没反应。给它一条指令，让 Astro 把组件的 JavaScript 也发给浏览器并接管这块区域。
>
> **实际发生的是：**
>
> 页面文件里那个标签多了一个属性，构建产物多出两三块 JS。值得同时问一句的是时机：`load` 是首屏就加载，`visible` 是滚到才加载，`idle` 是等页面闲下来。同一份代码，选错了时机会把开销压到首屏上——这三个词之间的取舍是 7.8.4 到 7.8.7 讲过的事，本章只负责让你确认：**加指令这个动作改的是加载时机，不是组件写法。**

### 10.5.5 一个项目为什么可以同时存在多种组件

这一节回答那个第一眼就会让人不安的问题：一个网站用 Astro 就好了，为什么我的项目里有 `.astro`、有 `.tsx`、还有 `.svelte`？

答案不是「什么都能混着写」，而是一条结构上的因果：岛架构让每个部件独立渲染、独立接管（7.8.1），所以它们**不需要共用同一套渲染机制**。官方的说法与此一致：You can import and render components from multiple frameworks in the same Astro component。10.5.3 那段产物就是证据——两个岛各指各的 `renderer-url`。

于是这三种后缀的并存有了清楚的读法：

| 后缀            | 它负责的事                                           | 它在浏览器里有没有代码                    |
| --------------- | ---------------------------------------------------- | ----------------------------------------- |
| `.astro`        | 页面结构、布局、内容组织、构建时或请求时算出来的数据 | 只有你显式写的 `<script>`；组件本身不接管 |
| `.tsx` / `.jsx` | 一块需要自己维护数据、要随交互反复变化的界面         | 有指令就有；没指令就只出 HTML             |
| `.svelte`       | 同上，只是用另一种写法描述                           | 同上                                      |

这张表也顺带把 10.3.1 那句第七章立的认知具体化：一个框架组件文件不会因为它是 `.tsx` 就成了「项目入口」。反过来说也成立——如果一个项目里几乎全是 `.tsx`、只有零星几个 `.astro`，那更可能是 Astro 被当成外壳在用（7.9.3 讲过这种读法），那是另一种选择，不是配置错误。

有一组词要在这一节挡平，否则很容易在两处资料之间串线：React 那边有 Server Components 与 `"use client"` 这套东西，官方定义是 Server Components are a new type of Component that renders ahead of time, before bundling, in an environment separate from your client app or SSR server；Astro 这边有一个也叫「服务端」的机制，`server:defer` 的 server islands，官方说法是 Server islands allow you to on-demand render dynamic or personalized "islands" individually。它们解决的问题有重叠（都是「这块内容在服务器上算」），但**是两套不同的东西**：前者的支持方式取决于 React 那侧的框架，后者是 Astro 的岛架构的一部分。本章不展开任何一者的写法。你只需要知道：看到 `"use client"` 说明这个文件的写法来自 React 生态里那条路线，看到 `server:defer` 说明它用的是 Astro 的指令。

最后一条边界值得单独摆一下：**多框架共存成立，但它的范围是页面级的。** 官方明确写了单个框架的组件文件里不能混着别的框架（一个 `.svelte` 文件里的内容仍然是 Svelte 的写法），而且岛要求 props 可序列化（10.5.2）。所以「同时存在多种组件」是真的，「一块界面里几种框架的语法随便拼」不是。

## 10.6 客户端状态

10.2.3 给 state 下过定义，10.3 和 10.4 给了两家的写法。这一节问的是最后一个判断题：**这份数据应该住在哪。** 它没有 API 表可查，也正是 AI 说 “Lift the state up” 或 “Store this in a global state” 时你需要拦一下的地方。

先立三条判据：这份数据会变吗？它变的时候界面要不要跟着变？需要它的是几个部件？三个答案组合起来决定它的住处，不需要任何框架知识。

```mermaid
flowchart TD
  A[这份数据在浏览器里会变吗] -->|不会| B[不进 state：内容 / 构建期算好的 / URL 已记着的]
  A -->|会| C[几个部件要同时看到它]
  C -->|只有这一个部件| D[Local State]
  C -->|相邻的几个部件| E[提到共同上层，用 props 传下去]
  C -->|散落在整页的多个部件| F[订阅式的对象：Store]
```

这张图不给答案在哪一档，只给分岔的问法。四档各对应本节一小节；同一份数据在不同项目里可能落在不同档，判据看的是它被几个部件需要，不是它有多重要。

### 10.6.1 Local State

只有一个部件用得着的数据，就留在这个部件内部。这是默认位置，也是最常见的正确位置。

第三章 3.9.5 讲异步数据时留的那个例子在这里能兑现：那时 `isLoading` 只是一个普通变量，用来决定此刻页面上显示什么——「它本身不是数据，但决定了此刻页面上显示什么」。在框架组件里它就是 Local State 的教科书形状：请求发出时置为 true，数据回来时置为 false，界面在两次赋值之后各自换一个样子。它不需要被别的部件知道，所以不需要往上抬。

一个部件内部的数据有几个，是可以问的；这份数据被几个部件需要，才是决定它住在哪的问题。10.2.1 讲的组件边界在这里显出第二个作用：边界内是私有数据，边界外是别人给进来的输入（props）。这两者的区别不在「重要程度」，只在这一句：**改动它的代码归谁写。** 组件自己那部分逻辑改它，是 state；外面那个使用处改它，是 props。

### 10.6.2 Shared State

当两个部件要同一份数据时，问题就不是「怎么写」而是「住在谁的里面」。两条路在这里分岔。

第一条是把这份数据提到它们共同的上一层，再往下传。它的代价与收益都具体：数据有了唯一的住处，两个部件看到的一定是同一份；代价是那层组件多了一份它自己不用的数据，并且任何改动都要经过它。这条路线在 React 里有专门的名字，AI 说的那句 “Lift the state up” 就是在说它（这一节的黑话框放在下面）。

第二条路是让它不住在任何组件里，而是住在组件外面被各处共用。这一档今天有两种装置：一份模块级的响应式数据（在 Svelte 那边就是一个 `$state` 对象），以及前一代需要订阅的 Store——两者各自的位置在 10.6.3。

先只做一件事：把两条路的名字对上。第一条的判据是「谁使用它，谁负责它」；第二条的判据是「它不属于任何部件，它属于这个应用」。当你分不清该走哪条时，这个问题通常更管用：**这份数据在界面上出现的地方，是相邻的几块，还是散落在整页？** 前者往上抬一层就够，后者才值得考虑第二条路。React 侧还有个跳过逐层传递的机制叫 Context，本章只给它一个位置：它是「不用一层层往下传」的机制，不是「所有共享数据都该放进去」的地方。

> **AI 可能会说：**
>
> “Lift the state up to the parent component.”
>
> **翻译成人话：**
>
> 现在有两个部件各自存了一份本应是同一个值的数据（于是它们会不一致，也就会互相看不见对方的变化）。把这份数据挪到它们共同的上一层，由那层持有它，两个部件改成从外面接收。
>
> **实际发生的是：**
>
> 三个文件的改动：那个 state 的声明从两个子组件里删掉，在父组件里加一份；两个子组件各自多一个 props 用来接收它，以及一个用来把改动传回去的回调；父组件里那个回调要写。**这是一次数据所有权的搬家**，不是给变量换个名字。所以看到这句话时值得确认：那两个部件确实需要同一份值吗？如果只是长得像的两份数据，搬完你会得到一个更难的组件。

### 10.6.3 Store 的基本概念

Store 是「不住在组件里的状态」的说法。Svelte 官方给了这个概念一个定义，它同时是判据：

> A store is an object that allows reactive access to a value via a simple store contract.

那句「契约」指的是：订阅（订阅当下就会把当前值回调给你）、取消订阅，以及只有可写 store 才有的赋值方法。官方还补了一条用法：变量名前面加 `$` 就是在「订阅这个 store」，而对 `$` 前缀变量赋值，要求它是一个可写 store。任何部件想要这份数据，不是去问某个组件，而是订阅这个对象；数据变了，订阅者各自收到通知。React 那边也是同一套想法，官方甚至专门留了一个 Hook 用来接「外部 store」（`useSyncExternalStore`），但本章不需要它的用法。

这一节要处理一件更实际的事：这个词在本书里已经出现过一次，而且意思完全不同。第五章 5.5 讲 pnpm 时说的**全局存储（global store）**是磁盘上一份包文件的缓存；这里的 store 是内存里一份会通知别人的数据。两者除了都叫 store 没有任何关系，撞名纯粹因为英文是同一个词。读的时候按上下文分：谈安装、`node_modules`、磁盘时是前者；谈组件、订阅、界面更新时是后者。

第二件要处理的事是当前定位。Svelte 在 runes 之后，官方对 store 的说法是 With runes, these use cases have greatly diminished——大量原本要靠 store 解决的场景，现在可以直接用一个 `$state` 的对象（在 `.svelte.js` / `.svelte.ts` 文件里也能用 runes）。这一句给的不是「store 该淘汰」，而是**它承担的职责变小了**：它不再是唯一能让数据活在组件外面的办法，而「多个部件共享同一份值」「比某个部件活得久」这两件事，上面那个 `$state` 对象同样做得到。官方仍然推荐用 store 的是另外几种形状：一份复杂的异步数据流，或者需要更手动地控制赋值与监听变化的过程。所以今天常见 store 的项目有两类，一类是旧代码沿用（10.4.3 那张表说的正是这种事），一类是确实落在上面这几种形状里。这条边界要说清：不管是 store 还是模块级的那份 `$state`，它们都活在内存里，整页导航会把它们清零——「换个页面回来还在」不是它们管的事，那是 URL 与 `localStorage` 的活（10.6.4 第二类讲的正是这一种）。所以看到 store 别急着改；它可能是旧写法，也可能正承担上面这几种职责，而迁移会波及整个文件（10.4.3），值得先问一句它在做的到底是哪件事。

### 10.6.4 为什么不是所有数据都需要状态管理

10.6 到这里收尾，它也是这一层最容易出问题的地方：一份数据被放进 state，没有任何成本提示，但它会变贵——贵在这份数据从此有了「两个真相」。

有三类数据不该进 state，各自有一个具体的判断理由。

**第一类：能从别的数据算出来的。** 官方给这条的话很干脆：When something can be calculated from the existing props or state, don't put it in state。10.3.5 里那个 `shown` 就是这个位置：每次重新算的成本极低，而一旦存进 state，它就成了第二个真相——原来的值变了，它不会自己跟着变，你得再写一遍同步它的代码。写这段同步代码通常就是那个「不必要的 Effect」（10.3.8）的由来，两条原则是同一件事的两面。

**第二类：住在浏览器或 URL 里的。** `localStorage`

**第三类：构建期就定下来的。** 一个断点数值、一篇文章的正文、一段被编译成 CSS 的 SCSS（第九章 9.5 的那条链），它们的数据住在源码里，产出住在产物里，运行时没有一份还能被改写的副本——东西在页面上，只是不再是一份数据。第二章 2.7.7 那条「改很多次 DOM 攒起来一次改」的讨论与它们无关，因为没有任何东西在浏览器里变。这三类的共同判据只有一句：**这份东西在浏览器里会不会因为访问者的行为变一次。** 不会，就别给它一个 state。

最后回到本章开头的那个例子。「展开全文」的 `expanded` 该住哪？三个判据各答一次：它会变（点了就变）；它变的时候界面要跟着变（正文长度和按钮文案两个位置，但都在同一个部件里）；需要它的只有那一个部件。三个答案合起来是 Local State，就住在那个组件里。如果这份「展开状态」要让页面上十几个部件同时看见，那答案会往 10.6.2 或 10.6.3 走；如果它要「换个页面回来还在」，答案就不在这一节了——记录处得搬到 URL 或 `localStorage`（本节的第二类），框架那一侧至多与它同步。**变的是判据，不是框架。**

## 10.7 什么时候不需要 React 或 Svelte

这一节是本章的落点。前面六节建立的是「框架解决什么问题」，这一节要把它反过来用：**遇到一块要动的界面，先判断它属不属于那个问题域。** 这件事在 AI 辅助开发里格外值钱，因为「要不要引入框架」这句话通常是 AI 先说出口的，而它说的时候不一定有判据。

四条判据先摆出来，后面每一小节都用它们：

| 要判断的事                         | 不需要框架的答案                          | 需要框架的信号                     |
| ---------------------------------- | ----------------------------------------- | ---------------------------------- |
| 这块界面会随访问者的行为变吗       | 不会——它是内容                            | 会                                 |
| 变化的条件能不能写成元素自身的状态 | 能——CSS 的选择器就够                      | 不能，条件在数据里                 |
| 这份数据需要几个部件同时看到它     | 一个都不需要（DOM 或 URL 自己就是记录处） | 至少两个部件要同时看到，而且要同步 |
| 这个效果的代码量与知识量           | 二十行以内、第三章的东西                  | 你在手写一个状态同步表             |

第三条要单独交代一句边界，否则中间那一格容易被读成「只有一个部件就该用框架」或「只有一个部件就不用框架」。它数的是**几个部件需要这份数据**，不是界面上有几处要跟着改（10.7.2 拿章首那个例子算这笔账）：恰好一个部件需要它时，本条不产生任何一侧的信号，用不用框架由第二条和第四条决定；而这块界面如果本来就在框架组件里，那份数据就落成那个部件自己的 state（10.6.1）。

### 10.7.1 纯内容页面

一个博客、一份文档站、一个作品集、一个营销页，绝大部分区域满足第一条判据：它们的外观只取决于写作时定了什么。这就是 6.2 与 7.11 反复讲的那条分工：Astro 在构建时把内容变成 HTML，浏览器读到就是最终样子。

代价差得非常具体，用本章 lab 的数字看最直观。同一段 JSX 界面，不加指令时那一页的 HTML 是 234 字节，里面没有任何 `<script>`、没有任何 `astro-island`；加上 `client:load` 之后那一页变成 5,159 字节 HTML，另要浏览器再取三块 JavaScript：组件 524 字节、渲染器 212,922 字节、共享块 7,899 字节。**内容本身一行没变，变的是这块内容此后有没有一份活着的、会变的内部数据。**

所以纯内容页面「不需要框架」不是因为框架不好，而是因为没有东西要它管。10.2.3 那句定义在这里反向成立：没有会变且要推动界面更新的数据，就没有 state 可管，也就没有承载它的那份运行时。

这一节也要挡住一个反向的误读：内容页面不需要框架，不等于内容页面不能有交互。第九章整章讲的就是没有框架的交互——主题切换靠一小段脚本挂一个属性、再加一组 CSS 变量，动效靠 `transition`，实测项目里一个框架组件都没有。下面两节把这条界线讲细。

### 10.7.2 CSS 可以解决的交互

这一节回答的是第九章让给本章的那个问题（9.9 留过一句「能交给 CSS 的动效不要交给 JS」），判据是那条：**变化的条件能不能写成元素自身的状态。**

CSS 的选择器天然带着一批「访问者的行为」：`hover`（鼠标在上面）、`focus-within`（它或它内部某处拿到焦点）、`active`、`checked`（复选框被勾上）、`target`（地址的 Fragment 指到它）。这些状态由浏览器维护，不需要你写一行 JavaScript，也不需要框架——浏览器自己会重新算样式。第九章里那些「不改数据、只换外观」的做法就建在这条性质上；三处限定要留住：9.8 那一族还配了一小段脚本负责把属性挂上去（9.11 第六条的原话是「主题切换、响应式、动效全部由 CSS 与一小段脚本完成」），而 9.9.5 讲的 JavaScript 动效本来就不在这一层，9.7 的媒体查询判的是视口宽度而不是访问者的行为。

常见的能被这一层接住的交互：

- **折叠与展开**：`<details>` 与 `<summary>` 是 HTML 自带的展开结构，浏览器负责开合，一个字节 JS 都不用。章首那个「展开全文」的例子，最简版本就落在这一格。
- **焦点态的样式**：一个搜索框获焦时整块区域高亮，用 `:focus-within` 描述就行。
- **切换类效果**：暗色/亮色、显示/隐藏某一块，只要状态能挂在元素的一个属性或一个被勾上的复选框上，样式就能跟着走（第九章 9.8 用的正是这一族的做法，那一小段脚本只负责把属性挂上去）。
- **动效本身**：过渡与关键帧动画在第九章 9.9 讲过；滚动平滑这类由浏览器代管的滚动行为也留在同一层，本章不展开。性能敏感的动画优先用 `transform` 与 `opacity`，因为它们跳过重新布局（2.9.6 讲的是代价排序，不是只能用这两个）。

这一节不许写成「CSS 什么都能做」：它成立的前提是**状态不需要计算，也不需要被别处看到**。单位也要在这里定死——判据问的是「几个部件需要这份数据」，不是「界面上有几处要跟着改」：单个部件内部的多处联动，`details` 与 `:checked` 就接得住；一旦这份数据要跨部件，或者像摘要长度那样得从数据算出来，就出了这一层（10.6.1 用的是同一条判据）。一旦「展开的是哪一篇」这种事实要同时决定三块界面、或者要根据数据算出来，选择器就不够了——因为选择器判断的是元素与元素之间的关系，而那个事实不住在元素上。这就是从 10.7.2 滑到 10.2.3 的那条线。

### 10.7.3 原生 JavaScript 可以解决的交互

第二条分界在 JavaScript 这一侧，判据是那个「谁需要同时看到这份数据」。

有一类交互需要行为，但界面里那份数据**只有一份，而且它本来就住在 DOM 里**：点击后把一段文本复制到剪贴板、图片点开成一个遮罩预览、把滚动位置记下来、给某个元素加一个「已读过」类名。这些的共同形状是：改完之后的事实仍然能从 DOM 本身读出来（第三章 3.5 教的那套读法照旧有效）。既然没有第二处要同步，也就没有 10.1.2 那张「手工维护对应表」的成本。不过同一个例子里藏着一条分界：遮罩本身是原生够用的形状；一旦要键盘焦点管理、焦点圈闭、屏幕阅读器语义这些无障碍行为，它就不是「自己写二十行」的事了，而落到 10.1.1 那张表最后一行的判据——别人已经做好了一个包。

本章 lab 里有一个正好合适的对照物。那个 Astro 组件带的脚本是产物里的一段内联 JavaScript，一共 **99 个字符**：

```js
var e = document.querySelector(`.hint`);
e?.addEventListener(`mouseenter`, () => e.classList.add(`hot`));
```

这段脚本没有独立文件——`dist/_astro` 的全量文件名清单里没有为它生成的任何条目（检索范围就是那份清单），它以 99 个字符留在页面内联脚本里。同一次构建里那两个岛，一个拉了 212,922 字节一个拉了 27,869 字节——这不是用来嘲笑哪一方，只是把「这份交互需要多少东西」量出来。

所以第三章那一层不是「过渡阶段的知识」，它是本章判据的其中一条腿：读得懂这段代码，你才知道它在不在够用的范围内。这一节也要挡住另一个方向的误读：**「能用原生」不等于「应该用原生」。** 当同一份行为要在十几个部件里各记一份状态、而且彼此要同步时，手写 DOM 的成本不在实现动作上，在你得记住全部要同步的地方。10.1.2 那三个麻烦就是那时候冒出来的。

### 10.7.4 过度工程化

过度工程化在这一层有一个可识别的形状：**它要解决的问题本来有更便宜的层次能解决，而它带来的成本不会报错。** 10.7 开头那四条判据反过来读，就是它常见的五种样子。

| 现象                                                            | 违反了哪条判据 | 更可能的正确层次                                           |
| --------------------------------------------------------------- | -------------- | ---------------------------------------------------------- |
| 给一个静态博客整站套上 React，页面里唯一的交互是一个 hover 效果 | 第一、二条     | 样式（10.7.2）                                             |
| 为「点一下复制」引入框架组件                                    | 第三条         | 一段原生脚本（10.7.3）                                     |
| 把当前页面路径、筛选条件存进一份全局 state                      | 第三条         | URL 自己就是那份记录处（1.5.7 讲过 Fragment 的另一种用法） |
| 把断点值、构建期算出的常量放进 state                            | 第一条         | 构建期的事（9.7.1 那条区分）                               |
| 一个只有两个部件用的数据，先装了状态库                          | 第三条         | 往上抬一层（10.6.2）                                       |

这些动作有一个共同点：它们都不是「做错了」，而是**用一层更贵的机制解决了一层更便宜就能解决的事**。而它们的代价不像 bug 那样会报错——页面照常工作，只是每个人多下载一些东西、多维护一份可能不一致的数据。这类代价没人提醒你，所以本章把判据放在这里。

读到 AI 的这类提议时，两个问题就够用：**这一层要解决的是界面上哪一块会动的东西？不引入它，最坏会发生什么？** 第一个问题把讨论从「要不要用框架」拉回「这份数据归谁」，第二个问题把成本摆出来。如果答案里说不清是哪块界面在变、或者「不引入」的那一格其实填不出内容，那大概是一次不必要的引入。反过来说，如果它说得出「这三块界面要同一份会变的值」，那引入是有理由的，你的下一句应该是问时机（10.5.4 那段：`load` 还是 `visible`）。

> **AI 可能会说：**
>
> “Let's add a global store so all components can access the theme.”
>
> **翻译成人话：**
>
> 我们要把主题这件事挪到一个组件外面、所有人都能读的地方。
>
> **实际发生的是：**
>
> 新建一份状态对象，多个部件订阅它，页面从此多了一个「真相来源」需要维护。可主题这件事在第九章已经解决过一次了：一小段脚本把属性挂到元素上，再配一组 CSS 变量，不需要谁去订阅。所以这句话值得回问一句：现在有几个部件需要同步这份数据、它们在页面上是相邻的还是散开的？

## 10.8 L9 知识地图

本章的关系图有四条支线，分别挂在图里那四格上：`为什么要它`（10.1、10.2）、`两家写法与三种组件文件`（10.3–10.5）、`这份数据住哪儿`（10.6）、`什么时候不需要`（10.7）。中间那一格往下还接出一条链：框架组件怎么变成岛、有没有那条指令决定它走哪一边。

```mermaid
flowchart TD
  A[L9 交互框架] --> B[为什么要它<br/>10.1、10.2]
  A --> C[两家写法与三种组件文件<br/>10.3–10.5]
  A --> D[这份数据住哪儿<br/>10.6]
  A --> E[什么时候不需要<br/>10.7]

  B --> B1[数据变了界面要跟着变]
  B1 --> B2[手写要记全部同步点]
  B2 --> B3[描述式：数据决定界面]

  C --> C1[React：函数组件 + Hook<br/>Effect 只用于同步外部系统]
  C --> C2[Svelte：编译器 + runes<br/>旧写法属 legacy 模式，不与 runes 混用]
  C --> C3[Astro：.astro 组件出 HTML，不被接管]
  C1 -.-> I[岛 = HTML + 可序列化的 props + 加载时机]
  C2 -.-> I
  I -->|没有 client:*| N[只出 HTML，不被接管<br/>身份仍是 .tsx / .svelte]
  I -->|有 client:*| R[浏览器取组件 JS 与运行时<br/>props 建起第一份 state]

  D --> D1[一个部件用：Local State]
  D --> D2[相邻几个部件：提到共同上层]
  D --> D3[散落在整页的多个部件：订阅式的 Store]
  D --> D4[不进 state：能算的 / URL 里的 / 构建期的]

  E --> E1[会因访问者而变吗]
  E --> E2[条件写得进选择器吗]
  E --> E3[要同步几个部件]
  E --> E4[代码量与知识量]
```

这张图有四处要读对。第一，**「为什么要它」那条支线是框架中立的**：10.2 那六个概念位在哪一家都要各自落地，而描述式这个想法不是 React 的专利——你在 CSS 上已经用过一次。第二，C1、C2 两格往下汇到岛节点 `I`，`I` 再分出两条边，这就是本章的主问题：同一块界面可以在「只出 HTML」与「被接管」之间切换，开关是标签上那条指令；一旦走被接管那条边，浏览器就要多取组件代码与框架运行时，而 props 必须先过序列化那一关（10.5.2 里那个 `[0,null]` 正是这一关的失败样本）。第三，`D` 那条支线给的是数据的四个住处，判据是「几个部件需要它」而不是它重不重要；`E` 那条是 10.7 的四条问法（图里 E1–E4；第四条「代码量与知识量」那一面的代价账，在 10.7.1 用字节数给过），本章最后要你带走的就是它。第四，React 那一格与 Svelte 那一格**不能互相套写法**：一边要求把 state 当只读、变化靠替换，另一边 `$state` 给的是可变的深度代理——同一条「改数据」的动作在两家要求相反。

## 10.9 本章小结

读者现在应该形成的整体认知是一句话：**Astro 管这个网站怎么被组织成页面，交互框架管某一块界面怎么跟着它自己的数据变。** 这两件事不是竞争关系，也不是「大框架吃掉小框架」——岛架构之所以能让它们共处，是因为它们各自处理不同性质的东西：一个在构建和请求时出 HTML，一个在浏览器里维护会变的内部数据。

往下推一层，本章要建立的不是任何 API，而是 10.7 开头那四条判据。第一条「会不会因访问者的行为变一次」：不会变的（内容、构建期算出的常量、URL 已经记着的条件）不需要 state，也就不需要框架。第二条「条件写得进选择器吗」把 CSS 那一层能接的活挑出来，剩下的才轮到 JavaScript。第三条「要同步几个部件」给的是两头的信号：一个部件都不需要、或者 DOM 与 URL 本身就是记录处，连框架都不必请进来；两个以上且要互相看见，才是框架那套描述式机制在替你省下的东西。夹在中间的情形要分开说：恰好一个部件需要它时，这一条本身不产生信号——章首那个「展开全文」就是靠 `details` 与 `:checked` 接住的（10.7.2 算过这笔账）；只有当这块界面已经在框架组件里，那份数据才落成它自己的 Local State（10.6.1）；相邻的几个部件都要同一份值，才提到它们的共同上层（10.6.2）。第三章 3.6.1 那句「事件把用户做了什么变成数据变了」在这里补完。第四条问的是代码量与知识量：二十行以内的原生脚本解决得了，就不必请框架；这一条的代价那一面有数字——同一块界面无指令时那一页是 234 字节 HTML，加上 `client:load` 之后是 5,159 字节 HTML，再另要浏览器取约 221 KB 的 JavaScript（那组对照出自 10.7.1，挂在第一条判据下），它正是 7.8.8 那条判断在框架一侧的依据。

最后关于读代码。看到 `.tsx`、`.svelte` 时值得先问的三个问题，本章各答过一次：它属于哪一层（10.5 的三种组件文件），它用的是这一家的哪一代写法（10.3.1 的函数组件与 class、10.4.3 的 runes 与 legacy），这份数据该住在哪（10.6）。这三个问题都不需要你会写对应框架的代码。分工要说清：10.7 那四条判据用来拦过度工程化（那节末尾的表把每种形状都挂在某条判据上），这三个问题用来读一个已经存在的文件——先认它属于哪一层，再认它是哪一家的哪一代写法，最后认那份数据归谁。

## 10.10 AI 黑话速查

| AI 常说的话                               | 实际意思                                                                                                  |
| ----------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| “Extract this into a React component.”    | 把一块界面和它自己那份会变的数据打包成一个 `.tsx` 部件，页面改成引用它                                    |
| “Add `client:load` so it works.”          | 那个组件现在只出了 HTML；加指令，让浏览器也下载它的 JS 并接管这块区域                                     |
| “Remove this unnecessary `useEffect`.”    | 这段 Effect 没在同步任何外部系统，该在渲染时直接算，或该挪进事件处理器                                    |
| “Lift the state up to the parent.”        | 两个部件各存了同一份值；把这份值搬到共同的上一层，改由 props 传下去                                       |
| “Migrate this Svelte component to runes.” | 这个文件还在用 Svelte 3/4 那一代的 `export let` / `$:` 写法，换成 `$props()` / `$state()`，整代语法都要动 |

页面上一块区域开始需要根据数据不断变化，而且这份数据要么得好几个部件一起看见、要么得从别的数据现算——这就到了一小段脚本和一堆选择器管不住的范围。接下来的问题是：那些不是界面本身、而是给界面加能力的东西，比如搜索、图片预览、页面切换动画，是怎么被装进一个网站的。

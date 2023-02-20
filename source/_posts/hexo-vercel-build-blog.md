---
title: Hexo+Vercel搭建个人博客
tags: [hexo]
categories:
  - hexo
mathjax: true
comment: true
date: 2023-01-05 16:26:25
---


## 注意

本文默认为Windows操作系统，且会去安装主题，如果不需要安装主题，可以直接到[hexo官方文档-建站](https://hexo.io/zh-cn/docs/setup)

## 安装Hexo

> 前提：
> 1.Node.js	[Node.js版本限制](https://hexo.io/zh-cn/docs/#Node-js-%E7%89%88%E6%9C%AC%E9%99%90%E5%88%B6)
> 2.Git
> 没有的话百度安装一下这两个东西，最好直接下载最新版本的

首先安装 hexo-cli

```powershell
npm install -g hexo-cli
```

上面的代码为全局安装，如果对npm比较熟悉，可以把-g删掉，使用局部安装



安装以后，可以使用以下两种方式执行hexo：

1. `npm hexo <command>`

2. 将 Hexo 添加到环境变量之中即可直接使用 `hexo <command>`
   1. 首先在命令行中输入`npm root -g`查看全局安装的目录
   2. 然后将该目录下的`node_modules\hexo-cli\bin`目录添加到环境变量PATH中
   3. 之后使用`hexo version`检查是否成功
   

## 建站

执行下面的命令，会自动创建`<folder>`目录并下载代码，我们假定目录为blog

```powershell
hexo init <folder>
cd <folder>
npm i
```

执行后的指定文件夹目录

```
blog
├── _config.yml
├── package.json
├── scaffolds
├── source
|   ├── _drafts
|   └── _posts
└── themes
```

介绍下几个目录的作用，现在还不需要修改


1. config.yml：网站的配置信息，可以在这里配置大部分的参数，如果使用主题，根据主题去修改

2. package.json：应用程序的信息。EJS, Stylus和 Markdown renderer 已默认安装，您可以自由移除

3. scaffolds：模板文件夹，当您新建文章时，Hexo 会根据 scaffold 来建立文件。

   Hexo的模板是指在新建的文章文件中默认填充的内容。例如，如果您修改scaffold/post.md中的Front-matter内容，那么每次新建一篇文章时都会包含这个修改。

4. source：资源文件夹是存放用户资源的地方。除 `_posts` 文件夹之外，开头命名为 `_` (下划线)的文件 / 文件夹和隐藏的文件将会被忽略。Markdown 和 HTML 文件会被解析并放到 `public` 文件夹，而其他文件会被拷贝过去。

5. themes：主题文件夹。Hexo 会根据主题来生成静态页面。



安装主题

```powershell
# 请保证当前命令窗口在blog目录下

# 如果你的 Hexo 版本在 5.0 及以上，推荐通过 npm 安装
npm install hexo-theme-redefine@latest

# 或者使用git克隆
git clone https://github.com/EvanNotFound/hexo-theme-redefine.git themes/redefine
```

安装完成后，打开`blog/_config.yml`文件，翻到最下面，找到`theme`，然后修改一下主题名，上面安装的主题名字就是`redefine`

```yaml
theme: redefine
```

最后执行

```powershell
hexo clean	# 清除缓存文件 (db.json) 和已生成的静态文件 (public)。第一次建站可以不执行
hexo generate # 生成静态文件。
hexo server # 启动本地服务器。默认情况下，访问网址为： http://localhost:4000/。
```

打开 http://localhost:4000/ 便可查看博客当前的效果了



之后配置方面的操作就参考[redefine主题的文档](https://redefine-docs.ohevan.com/docs/quick-start/)进行操作

如果你想使用其他主题，可以到[hexo 主题](https://hexo.io/themes/)中寻找喜欢的主题，根据主题提供的文档进行后续配置操作

## 部署到Vercel

首先到Github创建一个仓库，public和private都可以，对仓库没有任何要求

然后到`blog/_config.yml`中，找到deploy，修改一下

```yaml
deploy:
  type: git
  repo: 仓库地址，https或者ssh地址都可以
  branch: main
```

安装 hexo-deployer-git

```powershell
npm install hexo-deployer-git --save
```

执行以下命令，将生成的静态文件上传到GitHub上

```powershell
hexo clean	# 清除缓存文件 (db.json) 和已生成的静态文件 (public)
hexo generate # 生成静态文件
hexo deploy # 部署网站
```

此时，我们刷新下GitHub该仓库的页面，便可发现仓库里已经上传好了文件



接下来便是Vercel部分

首先需要注册一个Vercel账号，可以直接通过GitHub账号登录

登录后，便可发现，右边有一个按钮`Add New...`，点击后选择`Project`

![添加项目](https://s1.ax1x.com/2023/01/05/pSk55IP.png)

跳转到新页面后，我们需要导入一下自己的仓库

这一步时，新用户会被提示选择允许Vercel访问所有仓库或者访问指定仓库，两个都可以

![选择仓库](https://s1.ax1x.com/2023/01/05/pSk5jZn.png)

选择自己刚才建立的仓库，Import

![导入仓库](https://s1.ax1x.com/2023/01/05/pSk5xI0.png)

ProjectName取个好听的名字，之后给的域名中包含着项目名称

其他的不用管，直接点Deploy即可

![部署](https://s1.ax1x.com/2023/01/05/pSkI9RU.png)

![部署成功](https://s1.ax1x.com/2023/01/05/pSkInJK.png)

部署成功！

现在便可点击左边的网站预览图去访问自己的博客了！

也可以点击右上角的 Continue to Dashboard 回到控制台，去查看这个项目的其他访问链接

![访问链接](https://s1.ax1x.com/2023/01/05/pSkIres.png)



## 添加域名

这一步的话，如果个人没有域名，直接跳过就好

默认给的几个链接，没有代理都访问不了，我们可以添加自己的域名

上面图片中，点击右上角 View Domains 按钮，去添加自己的域名，添加时，要选择第三个

而且添加时，可以将`www.域名`与`域名`两个都添加进去

![添加域名](https://s1.ax1x.com/2023/01/05/pSkIbY6.png)

添加后，根据下面红框中的内容，到自己的域名那边，添加一下解析记录

我这边用阿里云做展示(rzzy.online并非本人域名，仅仅做展示用)

Type对应记录类型

Name对应主机记录

Value对应记录值

将三部分内容填写后直接确定即可，其它默认

![recordinfo](https://s1.ax1x.com/2023/01/05/pSko8cF.png)

![添加记录](https://s1.ax1x.com/2023/01/05/pSkoRAI.png)

添加后，稍微等个几分钟，便可使用我们自己域名来访问博客了！

![域名添加成功](https://s1.ax1x.com/2023/01/05/pSkTuKe.png)



## 写作

这一部分建议直接看：[官方文档](https://hexo.io/zh-cn/docs/writing)



写完一篇博客后，我们可以先预览一下效果

```powershell
hexo server # 启动本地服务器。默认情况下，访问网址为： http://localhost:4000/。
```

没问题了，我们就需要重新部署下我们的博客

在blog文件夹下，执行

```powershell
hexo clean	# 清理静态文件
hexo g	# 生成静态文件
hexo d	# 一键部署
```

新的静态文件就会直接上传到GitHub上，大概10~20秒，Vercel便会给你发邮件，提醒你网站重新部署成功！



关于标签和分类的用法可以参考我的另一篇文章：[hexo中tags与categories的使用方法](https://rzzy.fun/2023/01/04/hexo-tags-categories/)



## 其它

### Vercel合理使用政策（从官网机翻而来）

所有订阅计划都包括受此合理使用政策约束的带宽、构建和无服务器功能执行。以下是确定哪些项目属于我们的“合理使用”定义，哪些不属于的经验法则。

合理使用的例子

- 静态站点
- 混合应用
- 前端
- SPA
- 查询数据库或 API 的函数
- 博客、电子商务、营销

不合理使用

- 代理和 VPN
- 用于热链接的媒体托管
- 刮刀
- 加密矿业
- CPU 密集型 API（例如：机器学习）
- 负载测试

### Vercel每月使用指南

我们免费的属于Hobby用户

|                                  | Hobby                       | Pro                         |
| :------------------------------- | :-------------------------- | --------------------------- |
| Bandwidth                        | Up to 100 GB                | Up to 1 TB                  |
| Serverless Function Execution    | Up to 100 GB-Hrs            | Up to 1000 GB-Hrs           |
| Edge Middleware Invocations      | Up to 1,000,000 Invocations | Up to 1,000,000 Invocations |
| Build Execution                  | Up to 100 Hrs               | Up to 400 Hrs               |
| Image Optimization Source Images | Up to 1000 Images           | Up to 5000 Images           |

### 更新Hexo版本

如果发现自己的Hexo的版本并不是最新版的，可以参考这篇文章进行更新：[更新hexo版本](https://rzzy.fun/2023/01/05/update-hexo/)

主题的更新还是建议到主题的文档那里查找

## 结尾

如果是刚接触Hexo，强烈建议去读一下Hexo的官方文档！

如果发现本文有什么错误，欢迎在评论区指出！




> 参考内容:
> 1.[Hexo官方文档](https://hexo.io/zh-cn/docs/)
> 2.[redefine 主题文档](https://redefine-docs.ohevan.com/docs/intro)
> 3.[Vercel官方文档](https://vercel.com/docs)

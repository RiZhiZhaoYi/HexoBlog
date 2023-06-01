---
title: IDEA2023.1右键创建Servlet文件
tags: [tools]
categories:
  - default
mathjax: true
comment: true
date: 2023-06-01 10:42:20
---
IDEA从2023.1版本开始，创建web应用程序元素如Servlet、Listener、Filter这些模板需要自己定义，
官方文档链接:https://www.jetbrains.com/help/idea/creating-and-configuring-web-application-elements.html#elements-templates
操作方式如下

1. 按下以打开 IDE 设置，然后选择“编辑器 |文件和代码模板。`Ctrl+Alt+S`

2. 在“文件”选项卡上，单击以`+`创建新的文件模板。

3. 命名新模板并指定为文件名。确保扩展名为 。`.Servlet` `Servlet` `java`

4. 将以下代码粘贴为模板正文：
   Servlet：

   ```java
   #if (${PACKAGE_NAME} && ${PACKAGE_NAME} != "")package ${PACKAGE_NAME};#end
   #parse("File Header.java")
   
   import javax.servlet.*;
   import javax.servlet.http.*;
   import javax.servlet.annotation.*;
   import java.io.IOException;
   
   @WebServlet(name = "${Class_Name}", value = "/${Class_Name}")
   public class ${Class_Name} extends HttpServlet {
       @Override
       protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
   
       }
   
       @Override
       protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
   
       }
   }
   ```

5. 应用更改并关闭对话框。

![设置Servlet模板](https://s2.loli.net/2023/06/01/GC1m3nWvpM5Dh8l.png)

之后右击便有了创建Servlet的选项
---
author: Mengyang Yang
pubDatetime: 2026-11-25T06:45:04.000Z
modDatetime: 2026-11-26T03:02:15.000Z
title: "LearnReact(1) -- Your First Components"
featured: false
draft: false
tags:
  - learn
  - React
description: 'After learning "Your First Components", I wrote this article to summarize what I have learned.'
---

>[!TIP] 总结
> 英语部分，我们学习了 reusable component，component，markup，sprinkle，capital letter。<br>
> 代码部分：我知道如何去定义一个 component，然后去复用它，把几个喜欢的图片加了上去，最终实现了效果。<br>
> 我觉得我在第一章花费的时间有点长，而且思维有点跳跃，因为什么都不懂，一切都还在熟悉的过程，我觉得后面我需要加快脚步，不会的先把问题留下，争取一天学一章。


# English Part

## reusable component

- Chinese Meaning: 可复用的、可嵌套的组件。

>[!NOTE]
> 你在 React 中只写了一次 `function Profile` 的定义，但在下面却用了三次来展示 "League Of Legends"，所以说是 reusable component。

```jsx
function Profile() {
  return <img src="/spirit-blossom_ashe_icon.jpg" alt="spirit-blossom ashe" />;
}

export default function Gallery() {
  return (
    <section>
      <h1>League Of Legends</h1>
      <Profile />
      <Profile />
      <Profile />
    </section>
  );
}
```

## component

Chinese Meaning: 组件（元素）

>[!QUOTE]
> React applications are built from isolated pieces of UI called **components**. <br>
> **翻译**：React 应用是由一块块被称为**组件（components）**的独立 UI 片段构建而成的。

## markup

Chinese Meaning: 标签代码（标记）

>[!QUESTION]
> markup是动词？还是名词？
> **回答：**是名词，做动词的时候是**mark up**。

>[!NOTE]
> Traditionally when creating web pages, web developers marked up their content and then added interaction by sprinkling on some JavaScript.<br>
> **翻译**：过去制作网页时，网页开发者会先给内容做标记，然后再点缀一些 JavaScript 来添加交互。

>[!NOTE]
> 这句话也正好解释了什么是 markup，就是 mark up their content 的意思。像 `<h1>`、`<div></div>`、`<section>`、`<img />` 等这类包起来的 HTML（HyperText Markup Language）标签。

我看官方 Define a component 那一段时候，一直没懂为什么过去的时候 HTML、CSS、JS 分开写，这样不挺好的？在我问 AI 之后，AI 给我的答案，我觉得挺对的。AI 的回答 - [Why Use React? The Pain of Traditional Web Development](https://www.mengyangblog.page/posts/learnreact/why-use-react---the-pain-of-traditional-web-dev/)

## sprinkle

  Chinese Meaning: 撒、点缀

> [!QUOTE]
> A React component is a JavaScript function that you can sprinkle with markup.<br>
> **翻译**： React 组件是一个可以点缀标记语言的 JavaScript 函数

按照句子来理解

A React component is a JavaScript function:

```javascript
function add() {
  return 1 + 1;
}
```

这是 JavaScript

That you can sprinkle with markup:

```jsx
function Profile() {
  // The following <h3> and <img /> are the markup (tags) that are "sprinkled" into JS functions.
  return (
    <>
      <h3>Learning English</h3>
      <img src="/English.jpg" alt="English" />
      {/* 这些用尖括号的都是属于 markup */}
    </>
  );
}
```

## capital letter

Chinese Meaning: 大写字母

同样的，lowercase 指的就是小写字母，是 capital 的反义词。

> [!QUOTE]
> Their names must start with a capital letter or they won't work.<br>
> **翻译**： 它们的名字必须以大写字母开头，否则将无法正常工作。

>[!NOTE]
>React 是靠“首字母是大写还是小写”，来区分你写的是“浏览器自带的原生 HTML 标签”还是“你自己写的 React 组件”的。
所以，**Their names must start with a capital letter or they won't work.**


# Code Part

```jsx
// Displays a profile name and image.
function Profile({ name, imageURL }) {
  return (
    <div style={{ textAlign: "center" }}>
      <h3>{name}</h3>
      <img
        src={imageURL}
        alt={name}
        width={200}
        style={{ borderRadius: "16px" }}
      />
    </div>
  );
}

// Displays profiles in a centered horizontal gallery.
export default function Gallery() {
  return (
    <section
      style={{
        display: "flex",
        justifyContent: "center",
        alignItems: "center",
        gap: "40px",
        height: "100vh",
      }}
    >
      <Profile
        name="star-guardian_morgana-nemesis_icon"
        imageURL="/star-guardian_morgana-nemesis_icon.jpg"
      />
      <Profile
        name="star-guardian_akali_icon"
        imageURL="/star-guardian_akali_icon.jpg"
      />
      <Profile
        name="spirit-blossom_ashe_icon"
        imageURL="/spirit-blossom_ashe_icon.jpg"
      />
    </section>
  );
}
```
## 其他

官方文档提供了一些好用的**React open source community**:

- [Material UI](https://mui.com/material-ui/)
- [Chakra UI](https://chakra-ui.com)

还有一个

- [Beautiful & consistent icons](https://lucide.dev)

# 参考资料

- [Your First Component](https://react.dev/learn/your-first-component)







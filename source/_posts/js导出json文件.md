---
title: js导出json文件
date: 2022-09-06 22:29:56
tags:
- JavaScript
- 前端
categories:
- 编程
cover: https://s2.loli.net/2022/09/06/tJcFiS5mzdERBak.png
poster: # 海报（可选，全图封面卡片）
  topic: # 标题上方的小字 # 可选
  headline: js导出json文件 # 必选
  caption: # 可选
---

```javascript
function saveJSON(data, filename) {
    if (!data) {
        alert("保存的数据为空");
        return;
    }
    if (!filename) filename = "json.json";
    if (typeof data === "object") {
        data = JSON.stringify(data, undefined, 4);
    }
    var blob = new Blob([data], { type: "text/json" }),
        e = document.createEvent("MouseEvents"),
        a = document.createElement("a");
    a.download = filename;
    a.href = window.URL.createObjectURL(blob);
    a.dataset.downloadurl = ["text/json", a.download, a.href].join(":");
    e.initMouseEvent(
        "click",
        true,
        false,
        window,
        0,
        0,
        0,
        0,
        0,
        false,
        false,
        false,
        false,
        0,
        null
    );
    a.dispatchEvent(e);
}
```

# Blob

Blob，Binary Large Object的缩写，代表二进制类型的大对象。通俗点说，就是Blob对象是二进制数据，但它是类似文件对象的二进制数据，因此可以像操作File对象一样操作Blob对象，实际上，File继承自Blob。

## 从字符串创建 Blob

```javascript
let myBlobParts = ['<html><h2>Hello Semlinker</h2></html>']; // an array consisting of a single DOMString
let myBlob = new Blob(myBlobParts, {type : 'text/html', endings: "transparent"}); // the blob
```

## 从类型化数组和字符串创建 Blob

```javascript
let hello = new Uint8Array([72, 101, 108, 108, 111]); // 二进制格式的 "hello"
let blob = new Blob([hello, ' ', 'semlinker'], {type: 'text/plain'});
```



# 鼠标事件

## Document.createEvent()

创建一个指定类型的事件。其返回的对象必须先初始化并可以被传递给`element.dispatchEvent`

### 语法

```javascript
var event = document.createEvent(type);
```

- `event` 就是被创建的 Event 对象。
- `type` 是一个字符串，表示要创建的事件类型。事件类型可能包括`"UIEvents"`, `"MouseEvents"`, `"MutationEvents"`, 或者 `"HTMLEvents"`。



## MouseEvent.initMouseEvent()

已弃用的特性，建议查阅相关文档改进

[MouseEvent.initMouseEvent() - Web API 接口参考 | MDN (mozilla.org)](https://developer.mozilla.org/zh-CN/docs/Web/API/MouseEvent/initMouseEvent)



## EventTarget.dispatchEvent

向一个指定的事件目标派发一个事件, 并以合适的顺序**同步调用**目标元素相关的事件处理函数。标准事件处理规则 (包括事件捕获和可选的冒泡过程) 同样适用于通过手动的使用`dispatchEvent()`方法派发的事件。

### 语法

```javascript
cancelled = !target.dispatchEvent(event)
```

### 参数

- `event` 是要被派发的事件对象。
- `target` 被用来初始化事件和决定将会触发目标。

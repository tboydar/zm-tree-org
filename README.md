# zm-tree-org

> **繁中右鍵選單**　這個分支以 [sangtian152/zm-tree-org](https://github.com/sangtian152/zm-tree-org) 為基礎，將[預設選單](src/components/contextmenu/menus.js)改成「複製」、「新增」、「編輯」和「刪除」，保留原本的指令名稱。可對照[選單元件](src/components/contextmenu/index.vue)與[建置範例](lib/demo.html)。下方 npm 指令安裝的是上游套件。

## 繁中選單的顯示條件與事件

閱讀[選單元件](src/components/contextmenu/index.vue)時，可以用同一個節點核對三種狀態。下表只適用於[預設選單](src/components/contextmenu/menus.js)。

| 元件 `disabled` | 節點 `disabled` | 選單展開時會渲染的項目 |
| --- | --- | --- |
| `false` | `false` | 複製、新增、編輯、刪除 |
| `true` | `false` | 複製 |
| `false` | `true` | 複製 |

`editable` 要求兩個旗標都關閉。若在可編輯節點點選「新增」，`handleMenu` 從 `action` 取得 `add`，呼叫處理函式後發出 `contextmenu` 事件，內容為 `{ command: 'add', node }`，接著發出 `update:visible` 並傳入 `false`。修改中文標籤時，可以依 [Vue 2 自訂事件文件](https://v2.vuejs.org/v2/guide/components-custom-events.html)核對事件名稱和資料是否維持不變。

## 介绍
一个简易版组织架构图，组件依赖于vue-org-tree， 在此基础上将部分源代码进行优化修改。可鼠标拖动拖拽，以及鼠标滚轮缩放，并且支持拖动节点改变树结构。
- 架构图支持拖拽和通过鼠标滚轮缩放
- 支持新增/删除节点
- 支持编辑节点名称
- 支持拖动节点改变树结构
- 支持自定义右键菜单
- 支持slot自定义节点渲染内容
- 支持slot自定义展开按钮渲染内容

#### vue3.x版本请访问 [vue3-tree-org](https://sangtian152.github.io/vue3-tree-org/)

### 安装
```
npm install zm-tree-org --save
# or 
yarn add zm-tree-org
```

### 引入
```
import Vue from 'vue';
import ZmTreeOrg from 'zm-tree-org';
import "zm-tree-org/lib/zm-tree-org.css";

Vue.use(ZmTreeOrg);
```
### 使用示例
![](https://oscimg.oschina.net/oscnet/up-84b0329b0dff74d87da1252248deb5aab5e.png)

[示例代码](https://sangtian152.gitee.io/zm-tree-org/)

### 最新版本

[![NPM version](https://img.shields.io/npm/v/zm-tree-org)](https://www.npmjs.com/package/zm-tree-org)

### 文档

[说明文档](https://sangtian152.gitee.io/zm-tree-org/).


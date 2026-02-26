# 族谱管理系统 · ZuPu

> 一个专为海外华人家族设计的云端族谱管理工具，支持多人实时协作编辑。

![预览](https://img.shields.io/badge/语言-中文-red) ![Firebase](https://img.shields.io/badge/后端-Firebase-orange) ![免费](https://img.shields.io/badge/托管-免费-green)

---

## ✨ 功能特色

- 📖 **世系图** — 按世代排列，同支族人自动归组，按生年排序
- 👤 **族人详情** — 记录生卒年、配偶、祖籍、出生地、现居地、备注等
- ☁️ **云端实时协作** — 家族成员打开同一链接即可共同编辑，实时同步
- 🔍 **族人搜索** — 快速按姓名查找
- 📝 **可编辑标题** — 点击标题即可修改，适合各姓氏家族使用
- 🌳 **世代批量调整** — 发现更早祖先时，一键将所有族人世代往后移
- ⚠️ **智能提示** — 选择父亲后自动填入世代，世代不符时显示警告
- 🏷️ **字辈支持** — 内置字辈排行功能（可隐藏）

---

## 🚀 快速开始

### 第一步：创建 Firebase 项目

1. 前往 [Firebase Console](https://console.firebase.google.com)，创建新项目
2. 在左侧菜单选择 **Firestore Database** → **创建数据库**
   - 模式选择：**测试模式**
   - 地区建议：`asia-southeast1`（新加坡）
3. 进入 **项目设置 → 你的应用**，注册一个网页应用，获取 `firebaseConfig`

### 第二步：填入配置

打开 `index.html`，找到以下区域（搜索 `YOUR_API_KEY`），替换成你的配置：

```javascript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT_ID.firebasestorage.app",
  messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
  appId: "YOUR_APP_ID",
};
```

### 第三步：部署到 Netlify（免费）

1. 前往 [netlify.com](https://netlify.com) 注册免费账号
2. 将 `index.html` 拖入部署区域
3. 获得网址后分享给家族成员，所有人打开同一链接即可协作

---

## 📁 文件说明

| 文件 | 说明 |
|------|------|
| `index.html` | 完整族谱应用（单文件，填入 Firebase 配置即可使用） |
| `README.md` | 使用说明 |

---

## ⚠️ 注意事项

- Firebase 测试模式安全规则默认 **30天到期**，到期后需在 Firebase Console → Firestore → Rules 更新规则延长访问
- 所有数据存储在你自己的 Firebase 项目中，不经过任何第三方服务器
- 建议定期在 Firebase Console 备份数据

---

## 🔒 延长 Firebase 安全规则

30天后前往 Firebase Console → Firestore Database → Rules，将规则改为：

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if true;
    }
  }
}
```

> 如需更严格的权限控制（如登录验证），可在 Rules 中加入身份验证条件。

---

## 🛠️ 本地开发

由于使用 Firebase ES Module，需要通过 HTTP 服务器打开（不能直接双击 HTML 文件）：

```bash
# 使用 Python
python3 -m http.server 8080

# 或使用 Node.js
npx serve .
```

然后打开 `http://localhost:8080`

---

*由 Claude (Anthropic) 协助开发 · 专为海外华人家族设计*

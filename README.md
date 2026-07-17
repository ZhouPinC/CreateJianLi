# CreateJianLi

一个浏览器端可视化简历编辑器，支持直接编辑个人信息与经历、切换模板和主题，并生成适合打印的简历版式。

## 功能

- 编辑个人信息、联系方式、教育经历、技能和项目经历。
- 上传头像并在简历中预览。
- 添加、删除和调整项目等条目的顺序。
- 切换简历模板与主题颜色。
- 提供响应式编辑界面和打印样式。

## 技术栈

- React 19
- TypeScript 5.8
- Vite 6
- Lucide React

## 本地运行

要求 Node.js 18 或更高版本。

```powershell
npm install
npm run dev
```

生产构建与本地预览：

```powershell
npm run build
npm run preview
```

## 目录结构

```text
CreateJianLi/
|-- index.tsx       # 编辑器状态、模板和主要界面
|-- index.html      # Vite 页面入口
|-- package.json    # 依赖与命令
|-- tsconfig.json   # TypeScript 配置
`-- vite.config.ts  # Vite 配置
```

## 数据与隐私

当前应用主要在浏览器中处理简历内容。简历通常包含真实姓名、电话、邮箱等敏感信息，提交示例数据、截图或导出文件前应先脱敏。

## 状态

可运行的前端原型。建议后续补充持久化、导出格式测试、表单校验和自动化测试。

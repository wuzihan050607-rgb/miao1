# Galaxy Bites 🪐

一个以星际美食为主题的虚构餐厅菜单网站。页面使用原生 HTML 和 CSS 构建，无需安装依赖，可以直接发布到 GitHub Pages。

## 页面特色

- 星空渐变背景与玻璃质感导航栏
- 四个完整菜单分类：开胃菜、主菜、甜点和饮品
- 菜品价格、描述与招牌标签
- 菜单项目悬停交互动效
- 响应式设计，适配电脑与手机
- 订位宣传区域与页脚联系信息

## 项目结构

```text
galaxy-bites/
├── index.html       # 网页主体内容
├── style.css        # 页面样式与响应式布局
└── README.md        # 项目说明
```

## 本地预览

下载并解压项目后，直接用浏览器打开 `index.html` 即可浏览网站。

也可以在项目文件夹中启动本地服务器：

```bash
python -m http.server 8000
```

然后在浏览器访问 `http://localhost:8000`。

## 上传到 GitHub

1. 登录 GitHub，点击 **New repository**。
2. 仓库名称可填写 `galaxy-bites`。
3. 创建仓库后，点击 **uploading an existing file**。
4. 上传本项目中的 `index.html`、`style.css` 和 `README.md`。
5. 点击 **Commit changes** 完成上传。

## 使用 GitHub Pages 发布网站

1. 进入 GitHub 仓库的 **Settings**。
2. 在左侧选择 **Pages**。
3. 在 **Build and deployment** 中选择 **Deploy from a branch**。
4. Branch 选择 `main`，文件夹选择 `/ (root)`，然后保存。
5. 发布完成后，GitHub 会在 Pages 页面显示网站访问地址。

## 技术栈

- HTML5
- CSS3
- Responsive Web Design

## 声明

`Galaxy Bites` 为展示用途的虚构餐厅品牌，页面中的地址、邮箱、电话与菜单内容均为示例信息。

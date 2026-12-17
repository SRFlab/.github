# SRFlab (Smart Ruminant Farming Lab) @ NWAFU — Organization Profile Repository (`.github`)

本仓库用于配置 **SRFlab (Smart Ruminant Farming Lab · 智慧反刍动物养殖实验室)** 的 GitHub 组织主页。

## 目录结构

```text
.github/
├── .github/
│   └── workflows/
│       └── snake.yml               # 每日自动生成贡献贪吃蛇 SVG 并推送至 output 分支
├── assets/
│   ├── logo.png                    # 课题组纯白底 Logo（512×512，可直接上传为 Organization 头像）
│   ├── logo-transparent.png        # 课题组透明底高清 Logo（1024×1024，适合 PPT、海报、文档）
│   ├── hero-banner.svg             # 主页视觉横幅（矢量高清，亮/暗主题均清晰）
│   ├── research-framework.svg      # 感知—解析—决策—执行研究闭环矢量图
│   ├── mascot.png                  # 司牧智能助手透明底原图
│   └── mascot-banner.png           # 主页底部吉祥物收尾横幅（Ocean Intelligence 风格）
├── profile/
│   └── README.md                   # 组织主页核心渲染文件（GitHub Overview 自动展示）
└── README.md                       # 本说明文档
```

## 上线操作清单

1. **创建 GitHub Organization**
   - 点击 GitHub 右上角 `+` → **New organization** → 选择免费版（Free）。
   - Organization 名称建议填写 `sail-nwafu`（已确认当前未被占用）。
   - 进入组织 **Settings → Profile**，填写：
     - **Display name**: `SRFlab @ NWAFU`
     - **Description**: `Smart Ruminant Farming Lab · AI for Animal Science · Digital Twins`
     - **Email**: `limanfei@nwafu.edu.cn`
     - **Location**: `Yangling, Shaanxi, China`
     - **Profile picture**: 上传本仓库 `assets/logo.png`
2. **创建特殊仓库 `.github`**
   - 在 `sail-nwafu` 组织下新建一个 **Public** 仓库，仓库名严格设为 `.github`。
3. **修改待确认占位符**
   - 在 `.github/workflows/snake.yml` 中，把 `YOUR_GITHUB_USERNAME` 改为负责维护的**个人 GitHub 用户名**（如暂不需要贪吃蛇，也可删除该段及工作流）。
   - 在 `profile/README.md` 中，按需补充 `Selected Publications` 论文清单，以及（如有）课题组独立官网链接。
   - 若组织名未用 `sail-nwafu`，请在 `profile/README.md` 中全局替换为实际组织名。
4. **推送代码到 GitHub**
   ```bash
   git init -b main
   git add .
   git commit -m "feat: initialize SRFlab organization profile"
   git remote add origin https://github.com/sail-nwafu/.github.git
   git push -u origin main
   ```
5. **开启 Actions 权限并生成贪吃蛇动画**
   - 进入 `.github` 仓库 → **Settings → Actions → General → Workflow permissions** → 勾选 **Read and write permissions** → 点击 **Save**。
   - 切到 **Actions** 标签页 → 选择 `Generate Contribution Snake` → 点击 **Run workflow**。等待约 1 分钟生成 `output` 分支后，刷新组织主页即可看到动画。

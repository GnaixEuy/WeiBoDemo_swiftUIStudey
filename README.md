<div align="center">

# WeiboDemo · SwiftUI 仿微博

学习 SwiftUI 时写的微博首页练习：推荐 / 热门双栏信息流、多图排版和微博详情页。

![Swift](https://img.shields.io/badge/Swift-5-F05138?logo=swift&logoColor=white)
![SwiftUI](https://img.shields.io/badge/UI-SwiftUI-0A84FF?logo=swift&logoColor=white)
![iOS](https://img.shields.io/badge/iOS-15.0%2B-000000?logo=apple&logoColor=white)

<img src="docs/screenshots/01-recommend.jpg" width="240" alt="推荐页信息流">
&nbsp;
<img src="docs/screenshots/02-hot.jpg" width="240" alt="热门页信息流">
&nbsp;
<img src="docs/screenshots/03-detail.jpg" width="240" alt="微博详情页">

</div>

> [!NOTE]
> 仅供学习交流，不是正式项目，与微博官方无关。项目始于 2021 年 7 月 23 日。

截图来自 iPhone 18 Pro 模拟器（iOS 27.3），依次为推荐、热门和微博详情。

## 功能

- **双栏信息流**：「推荐」和「热门」两页，左右滑动或点顶部标签切换，标签透明度和下划线随之变化。
- **微博卡片**：头像、VIP 角标、昵称、时间、正文、评论数和点赞数。
- **多图排版**：支持 1 到 6 张图，按数量自动分行，例如 5 张排成 2 + 3。
- **微博详情**：展示完整微博，下方是 10 条占位评论。

数据来自仓库内的 JSON 和图片，不需要联网。关注、评论、点赞和相机按钮只在控制台打印文字，「+」按钮没有功能。

## 运行项目

需要 macOS 和 Xcode，最低支持 iOS 15.0，没有第三方依赖。已在 Xcode 27.3 上编译运行。

```bash
git clone https://github.com/GnaixEuy/WeiBoDemo_swiftUIStudey.git
```

```bash
open WeiBoDemo_swiftUIStudey/WeiboDemo.xcodeproj
```

选择 `WeiboDemo` 和一个 iPhone 模拟器，按 <kbd>⌘</kbd> <kbd>R</kbd> 运行。

在真机运行时，在「Signing & Capabilities」中换成自己的开发团队和 Bundle Identifier。

## 项目结构

```text
WeiboDemo/
├── WeiboDemoApp.swift           # 应用入口
├── HomeView.swift               # 首页，组合导航栏和两个列表
├── HomeNavigationBar.swift      # 顶部「推荐 / 热门」标签与按钮
├── HScrollViewController.swift  # 封装 UIScrollView，实现左右分页
├── PostListView.swift           # 微博列表
├── PostCell.swift               # 微博卡片
├── PostImageCell.swift          # 1 到 6 张图的排版
├── PostCellToolbarButton.swift  # 评论、点赞按钮
├── PostVipBadge.swift           # VIP 角标
├── PostDetailView.swift         # 微博详情页
├── Post.swift                   # 数据模型与 JSON、图片加载
├── UserData.swift               # 列表分类枚举
└── Resources/                   # 示例 JSON 与图片
```

## 练习的知识点

- 用 `UIViewControllerRepresentable` 和 `Coordinator` 把 UIKit 的 `UIScrollView` 接入 SwiftUI
- 用 `@State` 和 `@Binding` 让顶部标签与分页位置保持同步
- 用 `Codable` 解析本地 JSON，用 `Identifiable` 驱动列表
- 拆分可复用的小视图，并用 `PreviewProvider` 预览

## 已知问题

- 评论数和点赞数超过 1000 时直接舍去零头，例如 1999 显示为 `1.0k`。
- 超过 6 张图的微博不显示图片。
- 工程里有单元测试和 UI 测试 Target，但测试文件没有提交，无法运行测试。
- 没有提供应用图标，编译时会出现图标缺失的警告。

## 声明

示例数据中的微博文字、头像和图片，权利归原作者所有，仅用于演示界面。如有侵权，请提 Issue 联系删除。

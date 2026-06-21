# 安心Go - Android购物应用

<div align="center">

![Android](https://img.shields.io/badge/Android-3.2+-green.svg)
![Java](https://img.shields.io/badge/Java-1.8-orange.svg)
![Min SDK](https://img.shields.io/badge/Min%20SDK-28-blue.svg)
![Target SDK](https://img.shields.io/badge/Target%20SDK-32-blue.svg)

一个简洁实用的Android购物应用，提供商品浏览、购物车管理和订单支付功能。

</div>

## 📱 项目简介

**安心Go** 是一款基于Android平台的购物应用，采用现代化的蓝绿色主题设计，为用户提供流畅的购物体验。应用包含商品分类浏览、商品详情查看、购物车管理、地址管理和支付等核心功能。

### ✨ 主要特性

- 🎨 **现代化UI设计** - 采用Material Design风格的蓝绿色主题
- 🛒 **完整的购物流程** - 从浏览到支付的一站式体验
- 📦 **商品分类管理** - 8大商品类别，40+精选商品
- 🗂️ **多种展示方式** - 支持列表和网格两种展示模式
- 💰 **智能购物车** - 实时计算总价，支持数量调整
- 📍 **地址管理** - SQLite数据库存储，支持增删改查
- 🔍 **搜索与排序** - 快速查找商品，按价格排序

## 🖼️ 界面预览

| 首页 | 商品详情 | 购物车 | 支付页面 |
|------|---------|--------|---------|
| 商品分类浏览 | 商品详细信息 | 购物车管理 | 订单确认 |

## 🏗️ 技术架构

### 核心技术栈

- **开发语言**: Java
- **最低SDK**: API 28 (Android 9.0)
- **目标SDK**: API 32 (Android 12L)
- **编译SDK**: API 32
- **构建工具**: Gradle 7.5

### 主要依赖

```gradle
- androidx.appcompat:appcompat:1.4.1
- com.google.android.material:material:1.5.0
- androidx.constraintlayout:constraintlayout:2.1.3
- com.squareup.picasso:picasso:2.5.2  // 图片加载
```

### 架构特点

- **MVC架构模式** - 清晰的代码分层
- **SQLite数据库** - 本地数据持久化
- **ViewBinding** - 类型安全的视图绑定
- **适配器模式** - ListView数据绑定

## 📂 项目结构

```
AnXinGo-master/
├── app/
│   ├── src/main/
│   │   ├── java/com/animee/rf_week02/
│   │   │   ├── adapter/              # 适配器层
│   │   │   │   ├── AddressAdapter.java      # 地址列表适配器
│   │   │   │   ├── CartAdapter.java         # 购物车适配器
│   │   │   │   ├── DetailGVAdapter.java     # 商品网格适配器
│   │   │   │   └── DetailLVAdapter.java     # 商品列表适配器
│   │   │   ├── bean/                 # 数据模型层
│   │   │   │   ├── ContentDatas.java        # 商品数据源
│   │   │   │   └── InfoBean.java            # 商品信息实体
│   │   │   ├── db/                   # 数据库层
│   │   │   │   ├── AddressDao.java          # 地址数据访问对象
│   │   │   │   ├── DBManager.java           # 数据库管理器
│   │   │   │   └── DBOpenHelper.java        # 数据库帮助类
│   │   │   ├── view/                 # 自定义视图层
│   │   │   │   ├── AlertDialogUtils.java    # 对话框工具类
│   │   │   │   ├── AmountView.java          # 数量选择器
│   │   │   │   ├── SaveAddressDialog.java   # 保存地址对话框
│   │   │   │   ├── TitleView.java           # 自定义标题栏
│   │   │   │   └── ToastUtils.java          # Toast工具类
│   │   │   ├── MainActivity.java           # 主页 - 商品分类
│   │   │   ├── DetailTypeActivity.java     # 商品详情页
│   │   │   ├── CartActivity.java           # 购物车页
│   │   │   ├── AddressActivity.java        # 地址管理页
│   │   │   ├── PayActivity.java            # 支付页
│   │   │   └── UniteApp.java               # 应用入口
│   │   ├── res/                    # 资源文件
│   │   │   ├── layout/               # 布局文件
│   │   │   ├── drawable/             # 图形资源
│   │   │   ├── values/               # 颜色、字符串、主题
│   │   │   └── mipmap-*/             # 应用图标
│   │   └── AndroidManifest.xml       # 应用配置清单
│   └── build.gradle                  # 模块构建配置
├── build.gradle                      # 项目构建配置
├── settings.gradle                   # 项目设置
└── README.md                         # 项目说明文档
```

## 🚀 快速开始

### 环境要求

- **JDK**: 1.8 (推荐使用JDK 11或更低版本)
- **Android Studio**: Arctic Fox (2020.3.1) 或更高版本
- **Gradle**: 7.5
- **Android SDK**: API 28-32

### 安装步骤

1. **克隆项目**
   ```bash
   git clone https://github.com/your-repo/AnXinGo-master.git
   cd AnXinGo-master
   ```

2. **使用Android Studio打开项目**
   - 启动Android Studio
   - 选择 "Open an Existing Project"
   - 选择项目根目录

3. **同步Gradle**
   - 等待Android Studio自动同步Gradle
   - 或手动点击 "Sync Project with Gradle Files"

4. **运行应用**
   - 连接Android设备或启动模拟器（API 28+）
   - 点击 "Run" 按钮或按 `Shift + F10`

### 构建命令

```bash
# 清理项目
./gradlew clean

# 构建Debug版本
./gradlew assembleDebug

# 构建Release版本
./gradlew assembleRelease

# 运行测试
./gradlew test
```

## 📋 功能说明

### 1. 商品浏览 (MainActivity)

- 展示8个商品分类：调料干货、零食、饮料、烟酒、厨房用品、日用品、清洁用品、洗化用品
- 点击分类进入商品详情页

### 2. 商品详情 (DetailTypeActivity)

- **双模式展示**: 支持列表(ListView)和网格(GridView)两种展示方式
- **搜索功能**: 快速查找商品
- **价格排序**: 按价格升序/降序排列
- **商品操作**: 
  - 查看商品图片和详细信息
  - 调整购买数量
  - 加入购物车

### 3. 购物车 (CartActivity)

- 显示已添加的商品列表
- 实时计算总价
- 支持修改商品数量
- 一键跳转支付页面

### 4. 地址管理 (AddressActivity)

- **数据库存储**: 使用SQLite本地存储收货地址
- **CRUD操作**: 
  - 添加新地址
  - 编辑现有地址
  - 删除地址
  - 设置默认地址
- **置顶功能**: 常用地址可置顶显示

### 5. 支付页面 (PayActivity)

- 显示订单总金额
- 选择收货地址
- 确认支付信息

## 🎨 UI设计规范

### 颜色方案

```xml
<!-- 主色调 - 蓝绿色系 -->
primary: #2196F3          <!-- 明亮的蓝色 -->
primary_dark: #1976D2     <!-- 深蓝色 -->
primary_light: #BBDEFB    <!-- 浅蓝色 -->
accent: #FF5722           <!-- 橙红色（强调色）-->

<!-- 辅助颜色 -->
text_primary: #212121     <!-- 主要文字 -->
text_secondary: #757575   <!-- 次要文字 -->
divider: #BDBDBD          <!-- 分割线 -->
background: #F5F5F5       <!-- 背景色 -->
card_background: #FFFFFF  <!-- 卡片背景 -->
success: #4CAF50          <!-- 成功/绿色 -->
warning: #FF9800          <!-- 警告/橙色 -->
```

### 设计特点

- ✅ Material Design风格
- ✅ 圆角设计（8dp）
- ✅ 阴影效果增强层次感
- ✅ 统一的配色方案
- ✅ 响应式交互反馈

详细UI变更记录请查看 [UI_STYLE_CHANGES.md](UI_STYLE_CHANGES.md)

## 💾 数据库设计

### 地址表 (address)

| 字段 | 类型 | 说明 |
|------|------|------|
| id | INTEGER | 主键，自增 |
| name | TEXT | 收货人姓名 |
| phone | TEXT | 手机号码 |
| region | TEXT | 地区（省市） |
| address | TEXT | 详细地址 |
| isDefault | INTEGER | 是否默认地址 (0/1) |
| createTime | TEXT | 创建时间 |

## 🔧 开发指南

### 添加新商品

在 `ContentDatas.java` 中添加新的商品信息：

```java
new InfoBean(
    "图片URL",      // 商品图片链接
    "商品名称",      // 商品标题
    "商品分类",      // 所属分类
    库存数量,        // 库存
    商品价格         // 单价
)
```

### 自定义主题颜色

修改 `res/values/colors.xml` 中的颜色值：

```xml
<color name="primary">#2196F3</color>
<color name="accent">#FF5722</color>
```

### 扩展功能建议

1. **用户系统** - 添加登录注册功能
2. **网络请求** - 集成Retrofit获取在线数据
3. **支付集成** - 接入支付宝/微信支付SDK
4. **订单管理** - 添加订单历史记录
5. **收藏功能** - 商品收藏夹
6. **评价系统** - 用户评论和评分
7. **推送通知** - 订单状态提醒
8. **深色模式** - 支持夜间主题

## 🐛 常见问题

### 1. Gradle同步失败

**问题**: Gradle同步时出现错误

**解决方案**:
- 检查JDK版本是否为1.8或11
- 确保网络连接正常
- 清除Gradle缓存: `File → Invalidate Caches / Restart`

### 2. 图片加载失败

**问题**: 商品图片无法显示

**解决方案**:
- 检查网络权限是否添加 (`INTERNET`)
- 确认图片URL是否有效
- 部分旧链接可能已失效，建议替换为新链接

### 3. 模拟器运行缓慢

**建议**:
- 使用真机调试
- 增加模拟器RAM分配
- 启用GPU加速

### 4. 数据库相关问题

**问题**: 地址保存失败

**解决方案**:
- 检查存储空间是否充足
- 查看Logcat日志定位具体错误
- 确保数据库版本正确

## 📝 更新日志

### v1.0.0 (2026-06-17)

**新增功能**
- ✅ 商品分类浏览
- ✅ 商品详情展示（列表/网格）
- ✅ 购物车管理
- ✅ 地址管理（SQLite）
- ✅ 支付页面

**UI优化**
- ✅ 采用蓝绿色主题
- ✅ Material Design风格
- ✅ 圆角和阴影效果
- ✅ 统一配色方案

**技术改进**
- ✅ ViewBinding支持
- ✅ 代码结构优化
- ✅ 数据库持久化

## 📄 许可证

本项目仅供学习和参考使用。

## 👥 贡献指南

欢迎提交Issue和Pull Request！

1. Fork 本项目
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启Pull Request

## 📞 联系方式

如有问题或建议，请通过以下方式联系：

- 提交Issue
- 发送邮件

## 🙏 致谢

感谢以下开源项目：

- [Android Open Source Project](https://source.android.com/)
- [Picasso](https://square.github.io/picasso/) - 图片加载库
- [Material Design](https://material.io/) - 设计规范

---

<div align="center">

**Made with ❤️ by Android Developer**

⭐ 如果这个项目对你有帮助，请给个Star！

</div>

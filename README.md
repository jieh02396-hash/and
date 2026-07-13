# 网上订餐 Android 示例项目

这是一个按照图片中第 15 章要求搭建的 Android 综合项目示例，覆盖了以下业务流程：

- 店铺列表展示
- 店铺详情展示
- 菜品详情展示
- 购物车加减与汇总
- 订单确认
- 支付结果展示
- 本地模拟服务器数据准备

## 项目结构

- `app/src/main/java/com/example/foodorder/MainActivity.kt`
  - 应用入口
- `app/src/main/java/com/example/foodorder/ui/FoodOrderApp.kt`
  - 页面导航、购物车状态、订单流程
- `app/src/main/java/com/example/foodorder/data/Models.kt`
  - 数据模型
- `app/src/main/java/com/example/foodorder/data/SampleData.kt`
  - 本地模拟数据
- `app/src/main/assets/mock_server_data.json`
  - 供后续替换真实接口时参考的模拟服务器数据

## 技术说明

- 开发语言：Kotlin
- UI 方案：Jetpack Compose
- 导航：Navigation Compose
- 数据来源：本地 Mock 数据

## 如何打开

当前仓库中已经补齐 Android 工程主要文件，但这台环境没有安装 Java 和 Gradle，所以我无法本地编译验证。

建议你在 Android Studio 中：

1. 直接打开当前目录 `andorid`
2. 若提示选择 Gradle，优先使用 Android Studio 自带 JDK / Gradle 同步
3. 同步完成后运行 `app`

## 与图片要求的对应关系

### 1. 店铺功能业务实现

- 已完成店铺列表
- 已展示月售、起送价、配送费、配送时长、福利信息

### 2. 店铺详情功能业务实现

- 已完成店铺详情页
- 已展示公告、福利、推荐菜品

### 3. 菜品详情功能业务实现

- 已完成菜品详情页
- 支持加入购物车

### 4. 订单功能业务实现

- 已完成购物车汇总
- 已完成订单确认页
- 已完成支付结果页

### 5. 服务器数据准备

- 已提供 `SampleData.kt`
- 已提供 `mock_server_data.json`

## 后续建议

- 接入 RecyclerView/XML 版本，便于贴合传统教材章节
- 将 `mock_server_data.json` 改为 Retrofit + Spring Boot / Node 接口
- 增加地址编辑、订单列表、搜索与分类筛选

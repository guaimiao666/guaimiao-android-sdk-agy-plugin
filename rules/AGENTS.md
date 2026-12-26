# Android SDK 开发全局规范

当用户要求创建或开发 Android SDK 项目时，除非用户在该次任务中明确指定其他配置，否则必须严格遵循以下约定：

## 1. 平台与开发语言
- **目标平台**：Android 应用（Android App + Android Library）。
- **开发语言**：统一使用 **Java**（不要使用 Kotlin 源码或默认引入 Kotlin Gradle 插件，除非用户明确要求）。

## 2. 构建工具链与 SDK 版本（严格固定）
- **Android Gradle Plugin (AGP)**：`3.5.4`（`com.android.tools.build:gradle:3.5.4`）
- **Gradle 版本**：`5.4.1`（`gradle/wrapper/gradle-wrapper.properties` 使用 Gradle `5.4.1`）
- **Gradle 与 Maven 国内镜像源（自动配置/替换）**：
  - **Gradle Wrapper 分发包**：无论新建还是构建已有 Android 项目，在执行 Gradle 构建前若发现 `gradle/wrapper/gradle-wrapper.properties` 中的 `distributionUrl` 指向官方 `services.gradle.org`，应**自动替换为国内镜像源**（除非用户在该次任务中明确要求使用官方源）：
    - 首选阿里云镜像：`distributionUrl=https\://mirrors.aliyun.com/gradle/gradle-<version>-<type>.zip`（例如 `https\://mirrors.aliyun.com/gradle/gradle-5.4.1-bin.zip`）
    - 备选腾讯云镜像：`distributionUrl=https\://mirrors.cloud.tencent.com/gradle/gradle-<version>-<type>.zip`（当阿里云镜像不可用或缺少对应版本时回退使用）
  - **Maven 依赖仓库镜像**：在根 `build.gradle` 的 `buildscript.repositories` 和 `allprojects.repositories` 中优先配置阿里云镜像，并保留 `google()` 与 `mavenCentral()` 作为兜底：
    - `maven { url 'https://maven.aliyun.com/repository/google' }`
    - `maven { url 'https://maven.aliyun.com/repository/public' }`
    - `maven { url 'https://maven.aliyun.com/repository/gradle-plugin' }`（`buildscript.repositories` 中按需补充）
- **SDK 版本配置**：
  - `compileSdkVersion`: `30`
  - `minSdkVersion`: `21`
  - `targetSdkVersion`: `30`
- **不使用 AndroidX**：
  - 禁止启用 `android.useAndroidX=true` 或 `android.enableJetifier=true`。
  - 禁止引入任何 `androidx.*` 依赖；优先使用 Android 原生 Framework API，必要时使用传统 Android Support Library（如 `com.android.support:appcompat-v7:28.0.0`）。
- **旧版工具链兼容性要求**：
  - 使用 Groovy DSL（`build.gradle` / `settings.gradle`），不要使用 Kotlin DSL（`.kts`）或新版 `dependencyResolutionManagement` / Version Catalog 语法。
  - 使用传统插件声明方式（`apply plugin: 'com.android.application'` / `apply plugin: 'com.android.library'`）。
  - 不要在 `build.gradle` 中使用 AGP 7+/8+ 的 `namespace` 字段，改为在各模块的 `AndroidManifest.xml` 中声明 `package`。
  - 选型第三方依赖库时，确保其兼容 **Java 8**、**非 AndroidX 环境** 与 **AGP 3.5.4 / Gradle 5.4.1**（避免引入强依赖 `androidx.*`、高版本 AGP、高版本 `compileSdk` 或高版本 Kotlin 元数据的依赖）。

## 3. 默认包名规范
- 默认采用 `com.smarteye.<xxx>` 格式（`<xxx>` 为对应项目或功能的简短小写标识），除非用户在任务中自行指定了其他包名。

## 4. 模块划分与 Demo 要求
- **SDK 独立模块**：将全部 SDK 核心代码封装在独立的 Android Library 模块中（例如 `:sdk` 或 `:<feature>-sdk`），配置好混淆规则（`consumerProguardFiles`），确保可直接编译打包输出 `.aar` 文件（如 `assembleRelease`）。
- **App 主模块（Demo）**：在 `:app` 主模块中通过 `implementation project(':<sdk-module>')` 引入该 SDK 模块，并在 `:app` 中编写完整可运行的 Demo 界面，演示和验证 SDK 的主要功能；后续每次新增或修改 SDK 功能时，必须同步迭代 Demo 界面与测试入口，确保可直接端到端验证。
- **SDK 接口通用性原则（严禁按 Demo 结构设计接口）**：每次新增或修改需求时，必须从通用 SDK 复用与任意宿主 App 接入的视角抽象和设计公开 API、参数模型与回调协议，**严禁仅根据现有 `:app` Demo 的页面结构、表单字段、交互逻辑或缓存方式来设计、裁剪或修改 SDK 接口**；始终遵循“先设计高内聚、解耦、可扩展的通用 SDK 接口，再由 Demo 去适配调用 SDK”的原则，禁止 SDK 反向耦合 Demo。

## 5. 开发流程与文档交付规范
- **先选型调研、确认后再实现（禁止直接开工）**：
  - 接到 SDK 开发需求后，除非用户明确指定了最终方案或要求跳过选型，否则**不得直接创建工程或编写代码**。
  - 必须先调研并列出可用的成熟开源框架或三方库（如无完全匹配项或需对比自研，也一并列出对比方案），清晰说明每个方案的**详情**（定位、核心能力、维护状态、包体大小，以及与 Java 8 / AGP 3.5.4 / Gradle 5.4.1 / 非 AndroidX / `minSdkVersion 21` 的兼容性）和**优缺点**。
  - 给出选型建议后暂停，等待用户明确确认方案，再开始动手实现。
- **实现完成后必须交付详细文档**：
  - 每次 SDK 开发完成后，必须同步编写结构清晰的 `README.md` 与 `docs/` 详细文档，至少完整覆盖以下三部分：
    1. **如何集成**：AAR 打包与引入方式（模块依赖 / 本地 `.aar` 及传递依赖）、权限与网络配置、混淆规则、不同平台或环境的参数配置与常见问题排查。
    2. **如何使用接口**：完整的对外 API 文档（每个对外类、方法签名、参数含义与默认值、回调与线程模型、状态机/错误码说明，以及可直接复制运行的 Java 调用示例）。
    3. **怎么实现的**：底层协议或核心原理解析、模块分层架构与关键类职责说明、核心难点（如并发、断点续传、内存控制、安全与兼容处理等）的具体实现逻辑。
- **每次新增或修改 SDK 功能后，必须同步更新 Demo、文档（含 `README.md`）与代码注释（不可遗漏）**：
  - **同步更新 Demo 以便测试**：凡是新增、调整或扩展任何 SDK 功能或公开能力，改完 SDK 代码后**无需等待用户提醒**，必须主动同步修改 `:app` Demo 的界面与交互逻辑，补充或调整对应的可操作测试入口（如按钮、输入项、列表/弹窗与日志输出），确保该功能可直接在 Demo 中进行端到端实测验证。
  - **同步更新文档（含 `README.md`）**：凡是更新 `docs/` 下的文档，或新增、调整、废弃任何 SDK 能力、公开 API、错误码、状态机、依赖/AAR 产物或 Demo 功能，**无需等待用户提醒**，必须同时同步更新 `docs/` 下所有受影响的文档**以及项目根目录的 `README.md`**（特性概览、快速开始、目录结构、Demo 功能说明、AAR 规格/徽章等），清理不再准确的旧表述，严禁只更新 `docs/` 而漏更 `README.md`。
  - **同步更新代码注释**：新增的公开类、接口、枚举、方法及关键内部逻辑必须补齐清晰的中文 Javadoc / 注释；修改既有类或方法行为时（例如从单向能力扩展为双向能力、参数/返回值或异常语义变化），必须一并修正原有类注释、方法注释及关键行内注释，避免注释与实际实现脱节。

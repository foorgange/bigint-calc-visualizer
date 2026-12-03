# BigInt Calc Visualizer

> 通过动态数组、指针与 C++ 代码行同步展示高精度运算，帮助理解每一次进位、借位和余数变化。

<p align="center">
  <a href="https://react.dev/"><img src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&amp;logo=react&amp;logoColor=000000" alt="React 19"></a>
  <a href="https://www.typescriptlang.org/"><img src="https://img.shields.io/badge/TypeScript-5.8-3178C6?style=flat-square&amp;logo=typescript&amp;logoColor=ffffff" alt="TypeScript 5.8"></a>
  <a href="https://vite.dev/"><img src="https://img.shields.io/badge/Vite-6-646CFF?style=flat-square&amp;logo=vite&amp;logoColor=ffffff" alt="Vite 6"></a>
  <a href="https://ai.google.dev/gemini-api/docs"><img src="https://img.shields.io/badge/Gemini-2.5_Flash-8E44AD?style=flat-square&amp;logo=google&amp;logoColor=ffffff" alt="Gemini 2.5 Flash"></a>
</p>

<p align="center">
  <a href="#快速开始">快速开始</a> ·
  <a href="#支持算法">支持算法</a> ·
  <a href="#ai-配置">AI 配置</a> ·
  <a href="#构建">构建</a>
</p>

## 简介

BigInt Calc Visualizer 是一个基于 React 与 TypeScript 的 C++ 高精度算法教学工具。输入两个操作数后，可以逐步观察数组存储、循环指针、进位、借位、余数以及当前执行的源码行。

项目覆盖高精度加法、减法、乘法和除法，并接入 Gemini 2.5 Flash 为当前步骤生成中文解释。未配置 API Key 时，算法可视化仍可正常使用。

## 核心功能

| 能力 | 说明 |
|---|---|
| 六种运算模式 | 高精度与低精度整数的加、减、乘、除组合 |
| 数组状态可视化 | 同步展示操作数、结果、临时变量与余数向量 |
| 指针与中间量高亮 | 标记 `i`、`j`、进位、借位和当前计算值 |
| 源码执行同步 | 右侧 C++ 代码随步骤高亮当前行 |
| 播放与单步控制 | 支持上一步、下一步、自动播放、暂停和速度调整 |
| AI 步骤讲解 | 根据当前数组与变量状态生成通俗解释 |

## 快速开始

### 环境要求

| 项目 | 要求 |
|---|---|
| Node.js | 18+，建议使用 Vite 6 支持的 LTS 版本 |
| npm | 随 Node.js 安装 |
| Gemini API Key | 可选，仅 AI 解释功能需要 |

### 安装与启动

```bash
git clone https://github.com/foorgange/bigint-calc-visualizer.git
cd bigint-calc-visualizer
npm install
npm run dev
```

浏览器访问 `http://localhost:3000`。开发服务器端口由 `vite.config.ts` 配置。

### 第一次使用

1. 选择运算类型。
2. 输入两个操作数；低精度运算的第二个操作数使用普通整数。
3. 使用单步按钮或自动播放查看数组变化。
4. 点击 `AI Explain` 获取当前步骤解释。

## AI 配置

在项目根目录创建或更新 `.env`：

```env
GEMINI_API_KEY=your_google_gemini_api_key_here
```

修改环境变量后重启开发服务器。密钥只保存在本地，不要提交真实 API Key。未配置密钥时，AI 面板会提示需要配置。

## 支持算法

| 算法 | 可视化重点 |
|---|---|
| 高精度加法 | `A[i] + B[i] + k`，展示进位产生与传递 |
| 高精度减法 | 比较操作数大小；结果为负时交换操作数并标记负号，展示借位 |
| 高精度 × 低精度 | 逐位相乘并处理剩余进位 |
| 高精度 × 高精度 | 双重循环展示 `C[i+j] += A[i] * B[j]` 与内层指针 `j` |
| 高精度 ÷ 低精度 | 逐位试除，展示余数 `r = r * 10 + A[i]` |
| 高精度 ÷ 高精度 | 用减法模拟除法，展示余数向量与商位计数 |

## 构建

```bash
npm run build
npm run preview
```

构建产物默认输出到 `dist/`。

## 项目结构

```text
bigint-calc-visualizer/
├── components/
│   ├── ArrayVisualizer.tsx  # 数组、指针与中间量
│   └── CodeViewer.tsx       # C++ 源码与当前行
├── services/
│   └── geminiService.ts     # Gemini 步骤解释
├── App.tsx                  # 算法步骤生成与播放控制
├── constants.ts             # C++ 示例代码
├── types.ts                 # 算法与步骤状态类型
└── vite.config.ts           # 开发服务器与环境变量
```

## 许可证

仓库未提供独立 `LICENSE` 文件，GitHub 未识别仓库级许可证。使用、修改或再分发前请向作者确认授权。

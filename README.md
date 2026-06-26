# Robot Platform

机器人平台代码仓库 —— 人形机器人全栈软件系统。

## 架构

```
robot-platform/
├── modules/
│   ├── frontend/       # 前端 (TypeScript + React/Vue)
│   ├── vision/          # 视觉 (Python + PyTorch)
│   ├── kinematics/      # 机械臂运动学 (C++17)
│   └── navigation/      # 机器人导航 (C++17 + ROS 2)
├── shared/              # 共享类型、Proto、工具
├── docs/                # 架构文档 & ADR
├── tools/               # 开发工具脚本
├── docker/              # Docker 编排
└── .github/workflows/   # CI/CD 流水线
```

## 技术栈

| 模块        | 语言             | 框架/库                      | 代码风格                    |
| ----------- | ---------------- | ---------------------------- | --------------------------- |
| frontend    | TypeScript 5     | React 18+ / Vue 3+, Vite     | ESLint + Prettier           |
| vision      | Python 3.10+     | PyTorch, ONNX, OpenCV        | Ruff + Black, mypy strict   |
| kinematics  | C++17            | Pinocchio, CMake             | clang-format (Google)       |
| navigation  | C++17 / Python   | ROS 2 Humble, Navigation2    | clang-format (Google)       |

## 快速开始

### 前置条件

| 模块        | 依赖工具                           |
| ----------- | ---------------------------------- |
| frontend    | pnpm 9+, Node.js 20+               |
| vision      | uv 0.5+, Python 3.10+              |
| kinematics  | CMake 3.20+, Eigen3, C++17 compiler|
| navigation  | ROS 2 Humble, CMake 3.20+          |

### 初始化

```bash
# 克隆仓库
git clone https://github.com/zred863-wq/robot-platform.git
cd robot-platform

# 安装 pre-commit hooks
pip install pre-commit
pre-commit install

# 各模块依赖安装见对应 README
```

## Git 工作流

```
main ← develop ← feat|fix|perf/<module>/<short-desc>
```

- `main` 保护分支，squash merge 仅通过 CI + Code Review 后
- 分支存活不超过 3 天
- Conventional Commits: `<type>(<scope>): <subject>`
  - scope: `fe`, `vis`, `kin`, `nav`, `shared`

## CI/CD

| 触发条件       | 内容                             |
| -------------- | -------------------------------- |
| PR             | Lint → Build → Test → Coverage   |
| Push main/dev  | 同上                             |
| Nightly (2AM)  | 集成测试 + 仿真 + Benchmark + 安全扫描 |

## 测试覆盖率要求

| 模块        | 行覆盖率 | 分支覆盖率 |
| ----------- | -------- | ---------- |
| frontend    | ≥ 75%    | ≥ 65%      |
| vision      | ≥ 80%    | ≥ 70%      |
| kinematics  | ≥ 90%    | ≥ 85%      |
| navigation  | ≥ 85%    | ≥ 75%      |

## 参考标准

- 仓库标准详见: `CODE_REPO_STANDARDS.md`
- ROS 2 Quality Levels: REP-2004
- 安全: ISO 10218, IEC 61508, MISRA C++

## 许可

[待定]

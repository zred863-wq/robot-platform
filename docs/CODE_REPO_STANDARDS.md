# 代码仓库标准规范

> **适用范围**：前端、视觉、机械臂运动学控制、机器人导航控制
> **版本**：v1.0
> **最后更新**：2026-06-03

---

## 一、仓库架构：Monorepo 方案

```
robot-platform/
├── .github/                    # CI/CD 配置
│   ├── workflows/
│   │   ├── ci-frontend.yml
│   │   ├── ci-vision.yml
│   │   ├── ci-kinematics.yml
│   │   └── ci-navigation.yml
│   └── CODEOWNERS              # 模块负责人
├── docs/                       # 全局文档
│   ├── architecture.md
│   ├── api-protocols.md        # 模块间通信协议
│   └── decisions/              # ADR (Architecture Decision Records)
├── shared/                     # 共享库
│   ├── types/                  # 共享类型定义 (Protobuf/JSON Schema)
│   ├── utils/                  # 通用工具 (日志、配置、数学)
│   └── proto/                  # gRPC/Protobuf 定义
├── modules/
│   ├── frontend/               # 前端模块
│   ├── vision/                 # 视觉模块
│   ├── kinematics/             # 机械臂运动学模块
│   └── navigation/             # 机器人导航模块
├── tools/                      # 开发/部署工具脚本
├── docker/                     # Docker 编排
├── .gitignore
├── .editorconfig
├── .pre-commit-config.yaml
├── Makefile / Taskfile.yml     # 顶层构建入口
└── README.md
```

### 模块内部结构（以 `kinematics` 为例）

```
modules/kinematics/
├── CMakeLists.txt / setup.py / Cargo.toml   # 构建入口
├── include/                    # C++ 头文件（如适用）
├── src/                        # 源码
│   ├── forward_kinematics/
│   ├── inverse_kinematics/
│   ├── trajectory_planner/
│   └── main.cpp / __init__.py
├── tests/                      # 测试
│   ├── unit/
│   ├── integration/
│   └── fixtures/               # 测试数据
├── config/                     # 模块配置
│   └── robot_params.yaml
├── docs/                       # 模块文档
│   └── kinematics.md
├── docker/
│   └── Dockerfile
└── README.md                   # 模块概览
```

---

## 二、各模块技术栈与编码规范

### 2.1 前端模块 (`frontend`)

| 项目       | 标准                           |
| ---------- | ------------------------------ |
| 语言       | TypeScript (strict mode)       |
| 框架       | React 18+ / Vue 3+             |
| 状态管理   | Zustand / Pinia                |
| 构建工具   | Vite                           |
| 包管理器   | pnpm                           |
| 代码风格   | ESLint + Prettier              |
| 测试       | Vitest + Playwright (E2E)      |
| 组件库     | 统一使用项目内组件库，禁止随意引入第三方 |

**强制规则**：

1. **组件单一职责**：每个组件不超过 300 行；超过则拆分。
2. **Props 类型必须显式声明**：禁止 `any`，除非有充分理由并注释。
3. **状态管理分层**：
   - 局部状态 → `useState` / `ref`
   - 跨组件状态 → store
   - 服务端缓存 → React Query / SWR
4. **API 调用统一封装**：所有 HTTP/gRPC 调用走 `src/api/` 下的封装层，禁止组件内直接 `fetch`。
5. **错误边界**：每个页面模块必须有 ErrorBoundary。
6. **性能底线**：
   - 首屏加载 < 2s (LCP)
   - 交互响应 < 100ms (INP)
   - 包体积：单页面 chunk < 200KB (gzip)

**目录规范**：
```
src/
├── api/          # API 调用封装
├── components/   # 通用组件
├── features/     # 按功能域组织的页面模块
├── hooks/        # 自定义 hooks
├── stores/       # 全局状态
├── types/        # 类型定义
└── utils/        # 工具函数
```

---

### 2.2 视觉模块 (`vision`)

| 项目     | 标准                                     |
| -------- | ---------------------------------------- |
| 语言     | Python 3.10+                             |
| 包管理   | uv / poetry                              |
| 推理框架 | PyTorch / ONNX Runtime / TensorRT        |
| 图像处理 | OpenCV, PIL                              |
| 代码风格 | Ruff (替代 flake8/isort) + Black (line-length=100) |
| 类型检查 | mypy (strict mode)                       |
| 测试     | pytest + pytest-cov (覆盖率 ≥ 80%)        |

**强制规则**：

1. **模型与业务逻辑解耦**：模型加载、预处理、推理、后处理分别独立模块。
2. **输入/输出 Schema 化**：所有视觉服务接口使用 Pydantic 定义输入输出。
3. **性能约束**：
   - 图像预处理在 GPU 上完成（优先使用 DALI / torchvision transforms）
   - 推理 pipeline 必须有 benchmark，写入 README
   - 单帧推理延迟 < 目标帧率的 80%（如 30fps → < 26ms）
4. **模型版本管理**：使用 DVC 或 Git LFS 管理模型权重，代码与模型版本解耦。
5. **确定性测试**：视觉算法测试必须使用固定随机种子 + 已知输出的 fixture。

**目录规范**：
```
src/
├── models/         # 模型定义
├── pipelines/      # 推理流水线
├── preprocess/     # 预处理
├── postprocess/    # 后处理
├── services/       # gRPC/HTTP 服务
├── utils/          # 工具（图像 I/O、可视化）
└── benchmarks/     # 性能测试
```

---

### 2.3 机械臂运动学控制模块 (`kinematics`)

| 项目       | 标准                                           |
| ---------- | ---------------------------------------------- |
| 首选语言   | C++17 (实时控制) / Python 3.10+ (算法原型)       |
| 构建系统   | CMake 3.20+                                    |
| 运动学库   | Pinocchio / KDL / 自研 (需通过正确性验证)        |
| 通信中间件 | ROS 2 (推荐) 或 gRPC                            |
| 代码风格   | clang-format (Google style, 120 columns)        |
| 静态分析   | clang-tidy + cppcheck                           |
| 测试       | Google Test (C++) / pytest (Python)             |
| 仿真       | MuJoCo / Isaac Sim / Gazebo                     |

**强制规则**：

1. **数值安全**：
   - 浮点比较一律使用容差比较 (`abs(a-b) < epsilon`)，禁止 `==`
   - 矩阵求逆前必须检查条件数
   - 奇异点附近必须有保护逻辑
2. **实时性保证**：
   - 控制循环内禁止内存分配 (`new`/`malloc`)
   - 禁止在控制线程中使用 I/O、日志同步写盘
   - 所有实时路径函数必须有 WCET（最坏执行时间）标注
3. **单位规范**：
   - 长度统一用**米 (m)**
   - 角度统一用**弧度 (rad)**
   - 所有接口必须显式标注单位
4. **坐标系明确**：每个变换必须注释源坐标系和目标坐标系。
5. **运动学正解/逆解**：
   - 正解必须有解析解和数值解的交叉验证
   - 逆解必须处理多解选择逻辑
   - 关节限位必须在求解器中生效

**目录规范**：
```
src/
├── core/             # 核心运动学算法
│   ├── fk/           # 正运动学
│   ├── ik/           # 逆运动学
│   └── dynamics/     # 动力学
├── control/          # 控制回路 (PID, MPC, admittance)
├── trajectory/       # 轨迹规划
├── robot_model/      # 机器人模型加载 (URDF/SRDF)
├── safety/           # 安全模块 (碰撞检测、限位)
├── comm/             # 通信层
└── utils/            # 数学工具
```

---

### 2.4 机器人导航控制模块 (`navigation`)

| 项目       | 标准                                           |
| ---------- | ---------------------------------------------- |
| 首选语言   | C++17 / Python 3.10+                            |
| 构建系统   | CMake 3.20+ / 与 ROS 2 ament 集成              |
| 框架       | ROS 2 (Humble/Iron) + Navigation2               |
| SLAM       | Cartographer / ORB-SLAM3 / RTAB-Map             |
| 路径规划   | OMPL / SBPL                                     |
| 代码风格   | 同 kinematics                                  |
| 测试       | Google Test + ROS 2 launch_test                |

**强制规则**：

1. **坐标系标准**：严格遵循 ROS REP-105 (`map` → `odom` → `base_link`)。
2. **TF 树完整性**：启动时必须输出完整 TF 树图到日志，缺失帧报错。
3. **传感器数据时间戳**：所有传感器消息必须携带硬件时间戳，禁止用 ROS 接收时间代替。
4. **定位可靠性**：
   - 定位模块必须输出协方差矩阵（不可仅输出 pose）
   - 协方差异常发散时必须有降级策略（切到里程计推算）
5. **路径安全**：
   - 全局路径和局部路径必须通过碰撞检测
   - 路径执行前必须验证可达性
6. **参数管理**：所有可调参数通过 ROS 2 param yaml 加载，并在启动时验证范围。

**目录规范**：
```
src/
├── localization/      # 定位 (AMCL, EKF, etc.)
├── mapping/           # 建图
├── planning/          # 路径规划
│   ├── global/        # 全局规划
│   └── local/         # 局部规划
├── control/           # 底层控制 (差速/阿克曼)
├── perception/        # 感知融合 (激光+视觉+IMU)
├── costmap/           # 代价地图
└── utils/             # 工具
```

---

## 三、Git 分支策略

```
main              ← 生产分支，只接受 merge，禁止直接 push
  └── develop     ← 开发主线，日常集成分支
       ├── feat/<module>/<short-desc>    # 功能分支
       ├── fix/<module>/<short-desc>     # 修复分支
       ├── perf/<module>/<short-desc>    # 性能优化
       └── exp/<module>/<short-desc>     # 实验分支 (不保证合并)
```

**规则**：

| 规则               | 说明                                       |
| ------------------ | ------------------------------------------ |
| `main` 保护         | 必须通过 CI + 至少 1 人 Code Review 后 squash merge |
| `develop` 保护       | 必须通过 CI，推荐 squash merge              |
| 分支命名             | 全部小写，用 `-` 分隔，中文模块名用拼音     |
| 生命周期             | feat/fix 分支存活不超过 3 天，超期需说明    |
| 每个 PR 只做一件事    | 禁止 "顺便修个 bug"                        |

---

## 四、Commit 规范

采用 [Conventional Commits](https://www.conventionalcommits.org/) 1.0.0：

```
<type>(<scope>): <subject>
```

| type       | 含义           |
| ---------- | -------------- |
| `feat`     | 新功能          |
| `fix`      | Bug 修复        |
| `perf`     | 性能优化        |
| `refactor` | 重构（无功能改变）|
| `test`     | 测试相关        |
| `docs`     | 文档            |
| `ci`       | CI/CD 变更      |
| `chore`    | 杂项（构建、依赖）|

| scope      | 对应模块         |
| ---------- | ---------------- |
| `fe`       | 前端             |
| `vis`      | 视觉             |
| `kin`      | 机械臂运动学      |
| `nav`      | 机器人导航        |
| `shared`   | 共享库           |
| `docs`     | 文档             |

**示例**：
```
feat(kin): add analytical IK solver for 6-DOF arm
fix(nav): correct covariance inflation on sensor dropout
perf(vis): reduce preprocessing latency by 40% with CUDA streams
test(shared): add edge case tests for quaternion utils
```

---

## 五、Code Review 制度

### 5.1 Review 层级

| 层级 | 要求                          | 适用场景           |
| ---- | ----------------------------- | ------------------ |
| L1   | 自动化检查通过 (CI/静态分析)    | 全部 PR            |
| L2   | 同模块成员 1 人 approve        | 所有功能 PR         |
| L3   | 跨模块影响需相关模块代表 approve | API 变更、协议变更   |
| L4   | 架构师/Tech Lead approve      | 新增模块、重大重构   |

### 5.2 Review Checklist

- [ ] 代码符合本模块编码规范
- [ ] 单元测试覆盖新增/修改逻辑
- [ ] 数值代码有边界和异常处理
- [ ] 实时路径无内存分配（kinematics/navigation C++ 代码）
- [ ] 浮点比较使用容差
- [ ] 公共 API 有文档注释
- [ ] 无硬编码的魔法数字（用命名常量）
- [ ] 日志级别恰当（debug 不放 info）
- [ ] 无注释掉的代码（删掉，git 能找回）

---

## 六、测试标准

### 6.1 测试金字塔

```
        /\
       /E2E\          # 端到端：核心用户流程，各模块 ≤ 10 个
      /------\
     /Integration\    # 集成：模块间接口，关键路径覆盖
    /------------\
   /   Unit Tests  \  # 单元：每行核心逻辑都有测试
  /----------------\
```

### 6.2 覆盖率要求

| 模块        | 行覆盖率  | 分支覆盖率 |
| ----------- | -------- | ---------- |
| frontend    | ≥ 75%    | ≥ 65%      |
| vision      | ≥ 80%    | ≥ 70%      |
| kinematics  | ≥ 90%    | ≥ 85%      |
| navigation  | ≥ 85%    | ≥ 75%      |

> 运动学模块要求最高——算错一个角度真机会撞。

### 6.3 测试命名

```
# Python
test_<function_name>_<scenario>_<expected_result>

# C++
<ClassName>_<MethodName>_<Scenario>_<ExpectedResult>
```

示例：
```python
def test_inverse_kinematics_near_singularity_returns_closest_safe_solution():
    ...

def test_costmap_update_with_laser_scan_marks_obstacle_cells():
    ...
```

---

## 七、CI/CD 流水线

### 7.1 每个 PR 自动触发

```
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌───────────┐
│  Lint &  │───→│  Build   │───→│  Unit    │───→│  Coverage │
│  Format  │    │          │    │  Tests   │    │  Report   │
└──────────┘    └──────────┘    └──────────┘    └───────────┘
                                                      │
                                              ┌───────▼────────┐
                                              │  Block if      │
                                              │  coverage ↓    │
                                              └────────────────┘
```

### 7.2 Nightly 流水线（每日凌晨）

- **全量集成测试**：跨模块联调
- **仿真测试**：Gazebo/Isaac Sim 中运行完整任务
- **性能回归**：benchmark 对比，波动 > 10% 报警
- **安全扫描**：依赖漏洞检查 (Dependabot / trivy)

### 7.3 发布流水线（手动触发）

- 语义化版本号 (`v<MAJOR>.<MINOR>.<PATCH>`)
- 自动生成 CHANGELOG
- Docker 镜像构建并推送
- 部署到 staging → 冒烟测试 → 生产

---

## 八、文档标准

### 每个模块必须包含

| 文档           | 位置                     | 说明                         |
| -------------- | ----------------------- | ---------------------------- |
| README.md      | 模块根目录               | 是什么、怎么跑、依赖是什么      |
| API.md         | 模块 docs/              | 公共接口说明                  |
| ARCHITECTURE.md| 模块 docs/              | 内部架构决策                  |
| BENCHMARK.md   | 模块 docs/ (性能敏感模块) | 性能数据和对比                |

### 代码注释要求

- **C++/Python**：所有公共函数/类必须有 docstring/doc comment (Google style)
- **复杂算法**：注释必须解释 **为什么**，不是 **做了什么**（代码自己会说）
- **TODO/FIXME/HACK**：必须带人名和日期，超过 30 天未处理自动报 issue

---

## 九、依赖管理

| 模块        | 管理方式                        | 锁定文件                |
| ----------- | ------------------------------ | ----------------------- |
| frontend    | pnpm + `pnpm-lock.yaml`        | 提交 lock 文件           |
| vision      | uv + `pyproject.toml`          | 提交 `uv.lock`           |
| kinematics  | CMake + FetchContent / vcpkg   | 锁定第三方库版本          |
| navigation  | ROS 2 + vcstool                | `.repos` 文件版本锁定     |

**规则**：
- **禁止使用 `latest` tag**：所有依赖必须锁定到具体版本
- **新增依赖必须评审**：评估体积、安全、License、维护状态
- **定期更新**：每月检查一次依赖更新，安全问题 24h 内修复

---

## 十、模块间通信协议

```
┌──────────┐   REST/WebSocket   ┌──────────┐
│ Frontend │◄──────────────────►│  API     │
│          │                    │ Gateway  │
└──────────┘                    └────┬─────┘
                                     │ gRPC
              ┌──────────────────────┼──────────────────────┐
              ▼                      ▼                      ▼
        ┌──────────┐          ┌──────────┐          ┌──────────┐
        │  Vision  │          │Kinematics│          │Navigation│
        │  Service │          │ Service  │          │ Service  │
        └──────────┘          └──────────┘          └──────────┘
              │                      │                      │
              └──────────────────────┼──────────────────────┘
                                     │
                              ┌──────▼──────┐
                              │   Hardware  │
                              │ Abstraction │
                              └─────────────┘
```

| 通信路径               | 协议        | 原因                         |
| --------------------- | ----------- | ---------------------------- |
| Frontend ↔ Gateway    | REST + WS   | 浏览器兼容、实时推送            |
| Gateway ↔ 各 Service  | gRPC        | 高性能、强类型、流式            |
| Service ↔ Service     | gRPC        | 同机/跨机统一                  |
| Service ↔ Hardware    | ROS 2 / CAN | 实时性要求                     |

**协议变更流程**：
1. 修改 `shared/proto/` 中对应的 `.proto` 文件
2. PR 需经所有受影响模块的 owner approve
3. 向后兼容检查（禁止直接删除字段，用 `reserved`）

---

## 十一、安全与质量门禁

| 门禁             | 工具                    | 阻断条件                         |
| ---------------- | ----------------------- | -------------------------------- |
| 代码格式         | clang-format / Prettier | 任何格式违规                      |
| 静态分析         | clang-tidy / Ruff       | Error 级别问题                    |
| 类型检查         | mypy / tsc --noEmit     | 任何类型错误                      |
| 单元测试         | pytest / gtest          | 任何失败 + 覆盖率下降 > 2%        |
| 安全漏洞         | trivy / Dependabot      | Critical/High 级别漏洞            |
| 提交签名         | GPG                     | 未签名的 commit 禁止 push         |

---

## 十二、附录：术语对照

| 中文           | 英文                    | 缩写     |
| -------------- | ----------------------- | -------- |
| 正运动学        | Forward Kinematics      | FK       |
| 逆运动学        | Inverse Kinematics      | IK       |
| 前端            | Frontend                | fe       |
| 视觉            | Vision                  | vis      |
| 机械臂运动学     | Kinematics              | kin      |
| 机器人导航       | Navigation              | nav      |
| 同步定位与建图   | SLAM                    | slam     |
| 代码审查         | Code Review             | CR       |
| 持续集成         | CI                      | CI       |
| 单元测试         | Unit Test               | UT       |

---

> **维护说明**：本标准每季度 reviewed 一次，由各模块 Tech Lead 共同修订。
> 任何团队成员可提 PR 修改本标准，修改需至少 2 个模块的 Tech Lead approve。

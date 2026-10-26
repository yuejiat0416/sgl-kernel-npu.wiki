3．目录和层次：不是一条“四层 CMake”贯穿所有事情
当前存在三套配置上下文：旧整仓、独立 CANN、独立 Torch。同名 CMakeLists.txt 表示各自的构建入口或子目录规则，不表示它们一定互相嵌套。最早讨论的四层是职责草图；当前源码已经形成下面的真实关系。

旧整仓：保留原路
build.sh：LEGACY 默认
解析原来的模块和 SoC 参数。
仓库根 CMakeLists.txt
加载旧环境与 Ascend C 工具，按模块开关进入 csrc。
csrc/CMakeLists.txt L1–5
发现自己被上层加入 → include cmake/legacy_kernels.cmake → return。
旧源码清单与打包
原直接 Kernel、Torch 库及其他模块；旧 Shell 最后收集 wheel 到 output。
新 CANN：独立开始
cann.py
cmake -S 仓库/csrc -B 仓库/build/cann。
csrc/CMakeLists.txt
CANN 工程级策略、目标硬件、算子选择、SDK 与检查点。
csrc/sampling/CMakeLists.txt
功能域入口，目前只 add_subdirectory(apply_token_bitmask)。
算子目录/CMakeLists.txt
填写八字段；登记手写 Host / Kernel 和 Torch 适配文件。
csrc/cmake/*.cmake
被 include 的公共函数库：注册/筛选、SDK 构建、打包。不是目录层次里的额外一级。
独立 Torch 工程从 csrc/aclnn_torch_adapter/CMakeLists.txt 开始。它也读取同一份 sampling 声明，再按 TORCH_ADAPTER 编库；不把 CANN 项目加入自己的配置，也不再次编译 CANN Kernel。

当前与未来的目录结构
sgl-kernel-npu/
├── build.sh                         # 两路分流；CANN 转交 Python
├── CMakeLists.txt                   # 旧整仓根；当前不是新 CANN 的上层
├── cmake/legacy_kernels.cmake       # 保存旧 csrc 构建主体
├── csrc/
│   ├── CMakeLists.txt               # 独立 CANN 根 / 旧路兼容跳转
│   ├── cmake/                      # 被 include 的公共规则
│   │   ├── operators.cmake         # 登记、校验、查询、筛选
│   │   ├── cann_ops.cmake          # 调 SDK，生成接口与编译目标
│   │   └── packages.cmake          # .run 打包规则
│   ├── sampling/
│   │   ├── CMakeLists.txt           # 功能域登记入口
│   │   └── apply_token_bitmask/
│   │       ├── CMakeLists.txt       # 本算子八字段声明
│   │       ├── op_host/apply_token_bitmask.cpp
│   │       ├── op_host/apply_token_bitmask_tiling.h
│   │       └── op_kernel/apply_token_bitmask.cpp
│   ├── aclnn_torch_adapter/        # Torch 边界，独立 CMake
│   │   ├── CMakeLists.txt
│   │   ├── aclnn_runtime.h
│   │   └── apply_token_bitmask.cpp
│   └── apply_token_bitmask/        # 旧版，仍由 LEGACY 使用
├── python/sgl_kernel_npu/
│   ├── build_tools/cann.py         # 新原生构建与统一命令入口
│   ├── build_tools/torch_wheel.py  # Torch → wheel 与打包钩子
│   ├── setup.py                    # CANN 内部钩子 / LEGACY 原打包
│   └── sgl_kernel_npu/             # 安装后使用的 Python 代码
│       ├── __init__.py
│       └── _cann_runtime.py
├── tests/cmake/                    # 公共规则与 SDK 调用形态检查
├── tests/csrc/                     # 原生 API / 实机程序 / 便携检查
├── tests/python/sgl_kernel_npu/test_bitmask_cann.py
└── scripts/verify_cann_codegen.py  # 阶段 2 分关诊断入口
树是相对路径总图；下方每个文件的卡片提供完整本地路径和固定提交源码链接。未来沿 csrc/<功能域>/<算子>/ 扩展，在功能域 CMake 中纳入新声明；新增对应 Torch 适配。新功能域还要在 CANN 与 Torch 的入口显式接入，当前没有“扫描所有目录自动发现”的实现。具体其他功能域的名字尚未逐一确定。
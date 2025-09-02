# polygeist-opt - MLIR 优化工具

## 概述
polygeist-opt 是 Polygeist 项目的优化器工具，负责对 MLIR IR 进行各种优化变换。它类似于 mlir-opt，但包含了 Polygeist 特有的优化 Pass 和方言支持。

## 架构框架

```mermaid
graph TB
    subgraph "输入层"
        MLIR_IN[MLIR IR]
        CGEIST[来自 cgeist]
        MANUAL[手写 MLIR]
    end
    
    subgraph "方言注册层"
        DialectReg[方言注册器]
        Polygeist[Polygeist方言]
        Standard[标准方言]
        Affine[Affine方言]
        SCF[SCF方言]
        GPU[GPU方言]
        LLVM[LLVM方言]
        OpenMP[OpenMP方言]
    end
    
    subgraph "Pass管理层"
        PassManager[Pass管理器]
        PassRegistry[Pass注册表]
        PassPipeline[Pass流水线]
    end
    
    subgraph "优化Pass层"
        subgraph "Polygeist特有Pass"
            Mem2Reg[PolygeistMem2Reg]
            AffineCFG[AffineCFG]
            LoopRestructure[LoopRestructure]
            ParallelLICM[ParallelLICM]
            PolyhedralOpt[PolyhedralOpt]
            RaiseToAffine[RaiseSCFToAffine]
        end
        
        subgraph "GPU相关Pass"
            ParallelToGPU[ConvertParallelToGPU]
            GPUToNVVM[GPUToNVVM]
            GPUToROCDL[GPUToROCDL]
            SerializeCubin[SerializeToCubin]
            SerializeHsaco[SerializeToHsaco]
        end
        
        subgraph "标准Pass"
            Canonicalize[Canonicalize]
            CSE[CSE]
            LICM[LoopInvariantCodeMotion]
            Inliner[Inliner]
            SCCP[SCCP]
        end
        
        subgraph "降低Pass"
            ToLLVM[ConvertPolygeistToLLVM]
            AffineToStandard[AffineToStandard]
            SCFToOpenMP[SCFToOpenMP]
            SCFToControlFlow[SCFToControlFlow]
        end
    end
    
    subgraph "输出层"
        MLIR_OUT[优化后MLIR]
        LLVM_OUT[LLVM IR]
        GPU_BIN[GPU二进制]
    end
    
    MLIR_IN --> DialectReg
    CGEIST --> DialectReg
    MANUAL --> DialectReg
    
    DialectReg --> Polygeist
    DialectReg --> Standard
    DialectReg --> Affine
    DialectReg --> SCF
    DialectReg --> GPU
    DialectReg --> LLVM
    DialectReg --> OpenMP
    
    Polygeist --> PassManager
    Standard --> PassManager
    Affine --> PassManager
    SCF --> PassManager
    GPU --> PassManager
    LLVM --> PassManager
    OpenMP --> PassManager
    
    PassManager --> PassRegistry
    PassRegistry --> PassPipeline
    
    PassPipeline --> Mem2Reg
    PassPipeline --> AffineCFG
    PassPipeline --> LoopRestructure
    PassPipeline --> ParallelLICM
    PassPipeline --> PolyhedralOpt
    PassPipeline --> RaiseToAffine
    PassPipeline --> ParallelToGPU
    PassPipeline --> Canonicalize
    PassPipeline --> CSE
    PassPipeline --> LICM
    PassPipeline --> ToLLVM
    
    Mem2Reg --> MLIR_OUT
    PolyhedralOpt --> MLIR_OUT
    ToLLVM --> LLVM_OUT
    SerializeCubin --> GPU_BIN
```

## 核心组件详解

### 1. 主入口 (main函数)
**位置**: `tools/polygeist-opt/polygeist-opt.cpp`

**功能**:
- 注册所有方言
- 注册所有 Pass
- 配置接口和扩展
- 启动 MlirOptMain

**关键步骤**:
```cpp
1. 创建方言注册表 (DialectRegistry)
2. 插入各种方言 (Affine, LLVM, MemRef, SCF, GPU等)
3. 注册 Polygeist 特有 Pass
4. 注册标准 MLIR Pass
5. 添加类型接口扩展
6. 调用 MlirOptMain
```

### 2. Polygeist 特有 Pass

#### PolygeistMem2Reg
**功能**: 将内存操作提升为寄存器操作
- 分析 memref.alloca 的使用
- 识别可提升的内存访问
- 转换 load/store 为 SSA 值

#### AffineCFG
**功能**: 将 SCF 控制流转换为 Affine 控制流
- `scf.if` → `affine.if`
- `scf.for` → `affine.for`
- 分析循环边界的仿射性

#### LoopRestructure
**功能**: 重构循环结构
- 循环分裂和融合
- 循环交换
- 循环分块

#### ParallelLICM
**功能**: 并行循环的循环不变量外提
- 分析并行循环中的不变量
- 安全地将计算移出循环
- 保持并行语义

#### PolyhedralOpt
**功能**: 多面体优化
- 使用 Pluto 或 ISL 进行调度
- 循环倾斜、分块、并行化
- 数据局部性优化

#### RaiseSCFToAffine
**功能**: 将 SCF 提升到 Affine
- 分析循环边界
- 验证仿射约束
- 生成 Affine 操作

### 3. GPU 相关 Pass

#### ConvertParallelToGPU
**功能**: 将并行循环转换为 GPU 核函数
- 识别并行模式
- 生成 gpu.launch
- 映射线程和块

#### GPUToNVVM/GPUToROCDL
**功能**: 将 GPU 方言转换为具体后端
- GPU 操作 → NVVM/ROCDL
- 内置函数映射
- 内存空间转换

#### SerializeToCubin/SerializeToHsaco
**功能**: 序列化 GPU 代码
- 调用 ptxas/rocm 编译器
- 生成二进制代码
- 嵌入主机代码

### 4. 降低 Pass

#### ConvertPolygeistToLLVM
**功能**: 将 Polygeist 和标准方言降低到 LLVM
- 类型转换 (MemRef → LLVM指针)
- 操作映射
- 调用约定处理

## 数据流详解

### 1. Pass Pipeline 执行流程
```
输入 MLIR
    ↓
PassManager::run()
    ↓
遍历 Pass 列表
    ↓
对每个 Pass:
    - 验证前置条件
    - 执行 Pass::runOnOperation()
    - 验证后置条件
    - 更新分析信息
    ↓
输出优化后的 MLIR
```

### 2. 方言转换流程
```
高级方言 (Affine, SCF)
    ↓
中间方言 (MemRef, Arith)
    ↓
低级方言 (LLVM, GPU)
    ↓
目标代码 (LLVM IR, PTX, HSACO)
```

### 3. 内存优化流程
```
memref.alloca
    ↓
Mem2Reg 分析
    ↓
可提升? → SSA 值
不可提升? → 保持 memref
    ↓
后续优化 (CSE, DCE等)
```

## Pass 详细说明

### 优化 Pass 表

| Pass 名称 | 命令行选项 | 功能说明 | 输入要求 | 输出保证 |
|---------|-----------|---------|---------|---------|
| PolygeistMem2Reg | `--polygeist-mem2reg` | 内存到寄存器提升 | MemRef 操作 | SSA 形式 |
| AffineCFG | `--affine-cfg` | SCF转Affine | SCF 控制流 | Affine 控制流 |
| ParallelLICM | `--parallel-licm` | 并行循环优化 | SCF.parallel | 优化的并行循环 |
| PolyhedralOpt | `--polyhedral-opt` | 多面体优化 | Affine 循环 | 优化的 Affine |
| RaiseSCFToAffine | `--raise-scf-to-affine` | 提升到Affine | SCF 循环 | Affine 循环 |
| LoopRestructure | `--loop-restructure` | 循环重构 | 循环结构 | 重构的循环 |
| ConvertParallelToGPU | `--convert-parallel-to-gpu` | 并行转GPU | SCF.parallel | GPU.launch |
| ConvertPolygeistToLLVM | `--convert-polygeist-to-llvm` | 降低到LLVM | 标准方言 | LLVM 方言 |

### Pass 依赖关系
```mermaid
graph LR
    Mem2Reg --> Canonicalize
    Canonicalize --> CSE
    CSE --> AffineCFG
    AffineCFG --> PolyhedralOpt
    PolyhedralOpt --> AffineToStandard
    AffineToStandard --> ConvertToLLVM
    
    ParallelLICM --> ConvertParallelToGPU
    ConvertParallelToGPU --> GPUToNVVM
    GPUToNVVM --> SerializeToCubin
```

## 使用示例

### 基本优化
```bash
# 规范化和CSE
polygeist-opt input.mlir --canonicalize-polygeist --cse

# 内存优化
polygeist-opt input.mlir --polygeist-mem2reg

# 循环优化
polygeist-opt input.mlir --raise-scf-to-affine --polyhedral-opt
```

### GPU 优化流程
```bash
# 并行化和GPU转换
polygeist-opt input.mlir \
    --convert-parallel-to-gpu \
    --gpu-kernel-outlining \
    --convert-gpu-to-nvvm \
    --gpu-to-cubin
```

### 完整优化管道
```bash
polygeist-opt input.mlir \
    --polygeist-canonicalize \
    --cse \
    --polygeist-mem2reg \
    --raise-scf-to-affine \
    --affine-scalar-replacement \
    --polyhedral-opt \
    --lower-affine \
    --convert-scf-to-cf \
    --convert-polygeist-to-llvm
```

## 扩展和定制

### 1. 添加新 Pass
**步骤**:
1. 在 `include/polygeist/Passes/Passes.td` 定义 Pass
2. 在 `lib/polygeist/Passes/` 实现 Pass 逻辑
3. 在 `include/polygeist/Passes/Passes.h` 添加创建函数
4. 在 `polygeist-opt.cpp` 注册 Pass

### 2. 添加新方言支持
**步骤**:
1. 在 `DialectRegistry` 中插入方言
2. 注册相关的类型接口
3. 添加方言转换 Pass

### 3. 自定义 Pass Pipeline
创建 Pass Pipeline 描述文件：
```mlir
// pipeline.mlir
module attributes {transform.with_named_sequence} {
  transform.named_sequence @__transform_main(%arg0: !transform.any_op {transform.readonly}) {
    %0 = transform.apply_patterns %arg0 : (!transform.any_op) -> !transform.any_op
    %1 = transform.apply_registered_pass "polygeist-mem2reg" to %0
    %2 = transform.apply_registered_pass "canonicalize" to %1
    transform.yield %2 : !transform.any_op
  }
}
```

## 性能分析

### Pass 时间统计
使用 `--mlir-timing` 选项：
```bash
polygeist-opt input.mlir --mlir-timing --polygeist-mem2reg
```

### Pass 统计信息
使用 `--mlir-pass-statistics` 选项：
```bash
polygeist-opt input.mlir --mlir-pass-statistics --polygeist-mem2reg
```

## 调试支持

### IR 打印
```bash
# 打印每个 Pass 前后的 IR
polygeist-opt input.mlir --mlir-print-ir-before-all --mlir-print-ir-after-all

# 只打印特定 Pass 后的 IR
polygeist-opt input.mlir --mlir-print-ir-after=polygeist-mem2reg
```

### 验证选项
```bash
# 启用额外验证
polygeist-opt input.mlir --verify-each

# 禁用多线程（便于调试）
polygeist-opt input.mlir --mlir-disable-threading
```

## 与 cgeist 的协作

polygeist-opt 主要处理 cgeist 生成的 MLIR IR：

1. **输入兼容性**: 接受所有标准 MLIR 方言
2. **优化协同**: Pass 设计考虑 cgeist 的输出模式
3. **端到端流程**: 
   ```bash
   cgeist input.c -immediate | polygeist-opt --full-pipeline | mlir-translate --mlir-to-llvmir
   ```

## 性能建议

1. **Pass 顺序**: 先执行局部优化，再执行全局优化
2. **迭代次数**: 使用 `--max-iterations` 控制规范化迭代
3. **并行处理**: 默认启用多线程，大文件效果明显
4. **内存使用**: Mem2Reg 可显著减少内存操作

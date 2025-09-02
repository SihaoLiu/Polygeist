# Polygeist 工具链架构文档

## 概述
Polygeist 是一个将 C/C++ 代码提升（raise）到 MLIR 多面体表示的编译器框架。它包含两个主要工具：
- **cgeist**: C/C++ 前端，将源代码转换为 MLIR
- **polygeist-opt**: MLIR 优化器，执行各种优化变换

## 方言使用概览

下表总结了 Polygeist 工具链中使用的所有 MLIR 方言及其在各工具中的角色：

| 方言名称 | cgeist 使用 | polygeist-opt 使用 | 角色和定位 |
|---------|------------|------------------|-----------|
| **高级方言** ||||
| affine | ✓ | ✓ | 多面体模型表示，用于循环优化和依赖分析 |
| scf | ✓ | ✓ | 结构化控制流（for/while/if），是控制结构的标准表示 |
| async | ✓ | ✓ | 异步并发执行，表达任务级并行 |
| omp | ✓ | ✓ | OpenMP 并行编程模型，从 #pragma omp 生成 |
| linalg | ✓ | ✓ | 线性代数操作，用于数组和矩阵运算的高级表示 |
| **中级方言** ||||
| func | ✓ | ✓ | 函数定义和调用，所有函数操作的基础设施 |
| memref | ✓ | ✓ | 内存引用和操作，表示多维数组和指针 |
| arith | ✓ | ✓ | 基本算术运算（加减乘除等） |
| cf | ✓ | ✓ | 基本控制流（branch/cond_br），低级跳转 |
| math | ✓ | ✓ | 数学函数（sin/cos/exp等），映射 C 数学库 |
| vector | - | ✓ | SIMD 向量操作，用于向量化优化 |
| **低级方言** ||||
| llvm | ✓ | ✓ | LLVM IR 表示，最终代码生成的目标 |
| gpu | ✓ | ✓ | GPU 通用操作，表示核函数和内存管理 |
| nvvm | ✓ | ✓ | NVIDIA GPU 特定操作（CUDA） |
| rocdl | ✓ | ✓ | AMD GPU 特定操作（ROCm） |
| **特殊方言** ||||
| polygeist | ✓ | ✓ | Polygeist 特有操作，如 subindex、pointer2memref 等 |
| DLTI | ✓ | ✓ | 数据布局和目标信息，存储类型大小和对齐信息 |

### 方言分层说明

- **高级方言**：保留程序的高级语义，便于进行激进优化
- **中级方言**：标准的程序表示，大多数变换在此层进行
- **低级方言**：接近硬件的表示，用于最终代码生成
- **特殊方言**：提供特定功能或元信息

## 整体架构

```mermaid
graph TB
    subgraph "源代码"
        C[C代码]
        CPP[C++代码]
        CUDA[CUDA代码]
        OpenMP[OpenMP代码]
    end
    
    subgraph "cgeist 前端"
        ClangFE[Clang前端]
        ASTRaise[AST提升器]
        MLIRGen[MLIR生成器]
    end
    
    subgraph "MLIR中间表示"
        HighLevel[高级方言<br/>Affine/SCF/Polygeist]
        MidLevel[中级方言<br/>MemRef/Arith/CF]
        LowLevel[低级方言<br/>LLVM/GPU]
    end
    
    subgraph "polygeist-opt 优化器"
        Analysis[分析Pass]
        Transform[变换Pass]
        Lower[降低Pass]
    end
    
    subgraph "后端代码生成"
        LLVMIR[LLVM IR]
        PTX[PTX/CUDA]
        HSACO[HSACO/ROCm]
        X86[x86汇编]
        ARM[ARM汇编]
    end
    
    C --> ClangFE
    CPP --> ClangFE
    CUDA --> ClangFE
    OpenMP --> ClangFE
    
    ClangFE --> ASTRaise
    ASTRaise --> MLIRGen
    MLIRGen --> HighLevel
    
    HighLevel --> Analysis
    Analysis --> Transform
    Transform --> Lower
    Lower --> MidLevel
    MidLevel --> LowLevel
    
    LowLevel --> LLVMIR
    LowLevel --> PTX
    LowLevel --> HSACO
    LLVMIR --> X86
    LLVMIR --> ARM
```

## 工具间数据流

```mermaid
sequenceDiagram
    participant User as 用户
    participant cgeist as cgeist
    participant MLIR as MLIR IR
    participant PolyOpt as polygeist-opt
    participant Backend as 后端
    
    User->>cgeist: C/C++源文件
    cgeist->>cgeist: Clang解析生成AST
    cgeist->>cgeist: AST遍历和提升
    cgeist->>MLIR: 生成MLIR方言
    
    MLIR->>PolyOpt: 传递IR
    PolyOpt->>PolyOpt: 注册方言和Pass
    PolyOpt->>PolyOpt: 执行优化Pipeline
    PolyOpt->>MLIR: 优化后的IR
    
    MLIR->>Backend: 降低到目标
    Backend->>User: 可执行代码
```

## 核心概念

### 1. 提升（Raising）vs 降低（Lowering）

```mermaid
graph TB
    subgraph "提升过程 (cgeist)"
        AST[C/C++ AST]
        SCF[SCF方言]
        Affine[Affine方言]
        AST -->|提升| SCF
        SCF -->|提升| Affine
    end
    
    subgraph "降低过程 (polygeist-opt)"
        Affine2[Affine方言]
        Standard[标准方言]
        LLVM[LLVM方言]
        Affine2 -->|降低| Standard
        Standard -->|降低| LLVM
    end
```

**提升（Raising）**：
- 从低级表示转换到高级抽象
- 恢复程序的高级语义
- 例如：循环识别、并行模式识别

**降低（Lowering）**：
- 从高级抽象转换到低级实现
- 逐步具体化为目标代码
- 例如：Affine循环→普通循环→LLVM IR

### 2. 方言层次

| 层次 | 方言 | 用途 | 抽象级别 |
|-----|------|-----|---------|
| 高级 | Affine | 多面体优化 | 数学模型 |
| 高级 | SCF | 结构化控制流 | 控制结构 |
| 高级 | Polygeist | 特殊操作 | 语言特性 |
| 中级 | MemRef | 内存操作 | 内存模型 |
| 中级 | Arith | 算术运算 | 基本运算 |
| 中级 | CF | 控制流 | 基本块跳转 |
| 低级 | LLVM | LLVM IR | 机器模型 |
| 低级 | GPU | GPU操作 | 设备特定 |

### 3. Pass Pipeline 示例

```mermaid
graph LR
    Input[输入MLIR]
    
    subgraph "分析阶段"
        Analyze[依赖分析]
        Profile[性能分析]
    end
    
    subgraph "优化阶段"
        Mem2Reg[内存优化]
        LoopOpt[循环优化]
        Parallel[并行化]
        Polyhedral[多面体优化]
    end
    
    subgraph "降低阶段"
        Lower1[Affine→SCF]
        Lower2[SCF→CF]
        Lower3[标准→LLVM]
    end
    
    Output[输出LLIR]
    
    Input --> Analyze
    Analyze --> Profile
    Profile --> Mem2Reg
    Mem2Reg --> LoopOpt
    LoopOpt --> Parallel
    Parallel --> Polyhedral
    Polyhedral --> Lower1
    Lower1 --> Lower2
    Lower2 --> Lower3
    Lower3 --> Output
```

## 典型使用场景

### 1. C到优化LLVM IR
```bash
# 一步完成
cgeist input.c -o output.ll

# 分步执行（便于调试）
cgeist input.c -immediate -o input.mlir
polygeist-opt input.mlir --full-optimization-pipeline -o optimized.mlir
mlir-translate optimized.mlir --mlir-to-llvmir -o output.ll
```

### 2. CUDA代码优化
```bash
# CUDA到优化PTX
cgeist kernel.cu --cuda-gpu-arch=sm_70 -emit-cuda |
polygeist-opt --convert-parallel-to-gpu --gpu-to-nvvm --gpu-to-cubin
```

### 3. 多面体优化
```bash
# 启用Pluto优化器
cgeist compute.c -immediate |
polygeist-opt --raise-scf-to-affine --polyhedral-opt --lower-affine
```

### 4. OpenMP并行化
```bash
# OpenMP代码优化
cgeist parallel.c -fopenmp -immediate |
polygeist-opt --openmp-opt --convert-scf-to-openmp
```

## 关键特性

### cgeist 特性
1. **完整的C/C++支持**：基于Clang，支持现代C/C++
2. **CUDA/OpenMP集成**：原生支持并行编程模型
3. **精确的类型映射**：保持语义的类型转换
4. **增量编译**：支持函数级编译

### polygeist-opt 特性
1. **丰富的优化Pass**：包含标准和特有优化
2. **多面体优化**：集成Pluto/ISL优化器
3. **GPU代码生成**：支持CUDA和ROCm
4. **可扩展架构**：易于添加新Pass

## 性能优势

1. **高级优化机会**：通过提升获得更多优化空间
2. **多面体模型**：精确的依赖分析和调度
3. **并行化**：自动识别和利用并行性
4. **内存优化**：高效的内存访问模式

## 开发指南

### 扩展cgeist
- 添加新的AST访问器处理新语言特性
- 扩展类型系统支持新数据类型
- 实现特定的代码模式识别

### 扩展polygeist-opt
- 开发新的优化Pass
- 添加新的方言支持
- 实现特定的降低策略

## 相关资源

- [cgeist详细文档](./cgeist/README.md)
- [polygeist-opt详细文档](./polygeist-opt/README.md)
- [Polygeist论文](https://doi.org/10.1145/3472848.3477475)
- [MLIR官方文档](https://mlir.llvm.org/)

## 常见问题

### Q: cgeist和普通Clang有什么区别？
A: cgeist使用Clang前端解析，但不生成LLVM IR，而是遍历AST生成MLIR方言。

### Q: 为什么要提升到MLIR而不是直接优化LLVM IR？
A: MLIR的高级方言（如Affine）保留了更多程序结构信息，能够进行更激进的优化。

### Q: polygeist-opt和mlir-opt有什么区别？
A: polygeist-opt包含了Polygeist特有的Pass和方言支持，专门针对从C/C++提升的代码优化。

### Q: 如何选择优化Pass的顺序？
A: 一般原则是：先局部后全局，先高级后低级，先分析后变换。具体可参考预定义的Pipeline。

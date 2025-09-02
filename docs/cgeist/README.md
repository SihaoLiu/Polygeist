# cgeist - C/C++ 到 MLIR 转换工具

## 概述
cgeist 是 Polygeist 项目的前端工具，负责将 C/C++ 代码转换为标准 MLIR 方言表达。它基于 Clang 的 AST，通过遍历和转换将程序提升（raise）到 MLIR 表示。

## 架构框架

```mermaid
graph TB
    subgraph "输入层"
        CC[C/C++ 源代码]
        CUDA[CUDA 代码]
    end
    
    subgraph "Clang 前端"
        Parser[Clang Parser]
        AST[Clang AST]
        CodeGen[CodeGenModule]
    end
    
    subgraph "核心转换层"
        Consumer[MLIRASTConsumer]
        Scanner[MLIRScanner]
        TypeConv[类型转换器]
        LocConv[位置转换器]
    end
    
    subgraph "MLIR 生成层"  
        FuncGen[函数生成器]
        StmtGen[语句生成器]
        ExprGen[表达式生成器]
        MemGen[内存操作生成器]
    end
    

    
    subgraph "输出层"
        MLIR[MLIR IR]
        LLVMIR[LLVM IR]
        Assembly[汇编代码]
        subgraph "优化层"
            AffineOpt[Affine优化]
            MemOpt[Mem2Reg]
            ParallelOpt[并行优化]
            PolyOpt[多面体优化]
        end
    end
    
    CC --> Parser
    CUDA --> Parser
    Parser --> AST
    AST --> CodeGen
    CodeGen --> Consumer
    Consumer --> Scanner
    Scanner --> TypeConv
    Scanner --> LocConv
    Scanner --> FuncGen
    Scanner --> StmtGen
    Scanner --> ExprGen
    Scanner --> MemGen
    FuncGen --> MLIR
    StmtGen --> MLIR
    ExprGen --> MLIR
    MemGen --> MLIR
    MLIR --> AffineOpt
    AffineOpt --> MemOpt
    MemOpt --> ParallelOpt
    ParallelOpt --> PolyOpt
    PolyOpt --> LLVMIR
    LLVMIR --> Assembly
```

## 核心组件详解

### 1. MLIRASTConsumer (AST消费者)
**位置**: `tools/cgeist/Lib/clang-mlir.h/cc`

**功能**:
- 作为 Clang AST 的顶层消费者
- 管理全局状态和上下文
- 协调函数、全局变量的转换
- 维护类型缓存和符号表

**主要方法**:
- `HandleTopLevelDecl()`: 处理顶层声明
- `GetOrCreateMLIRFunction()`: 创建或获取 MLIR 函数
- `getMLIRType()`: 将 Clang 类型转换为 MLIR 类型
- `getMLIRLocation()`: 将源位置转换为 MLIR 位置

### 2. MLIRScanner (AST遍历器)
**位置**: `tools/cgeist/Lib/clang-mlir.cc`

**功能**:
- 实现 Clang StmtVisitor 接口
- 递归遍历 AST 节点
- 生成对应的 MLIR 操作

**主要访问方法**:
```cpp
// 语句访问
- VisitCompoundStmt()     // 复合语句块
- VisitIfStmt()          // if语句
- VisitForStmt()         // for循环
- VisitWhileStmt()       // while循环
- VisitReturnStmt()      // return语句
- VisitDeclStmt()        // 声明语句

// 表达式访问
- VisitBinaryOperator()   // 二元运算
- VisitUnaryOperator()    // 一元运算
- VisitCallExpr()        // 函数调用
- VisitArraySubscriptExpr() // 数组访问
- VisitMemberExpr()      // 成员访问
- VisitDeclRefExpr()     // 变量引用
```

### 3. ValueCategory (值类别管理)
**位置**: `tools/cgeist/Lib/ValueCategory.h/cc`

**功能**:
- 管理 C++ 的左值/右值语义
- 处理引用和指针
- 协调 load/store 操作生成

### 4. AffineUtils (Affine工具)
**位置**: `tools/cgeist/Lib/AffineUtils.h/cc`

**功能**:
- 将循环提升到 Affine 方言
- 分析循环边界和步长
- 优化内存访问模式

## 数据流

### 1. 类型转换流程
```
Clang QualType 
    ↓
getMLIRType()
    ↓
检查类型缓存
    ↓
基本类型 → IntegerType/FloatType
指针类型 → MemRefType/LLVM::PointerType  
数组类型 → MemRefType
结构体类型 → LLVM::StructType
    ↓
MLIR Type
```

### 2. 函数转换流程
```
FunctionDecl (Clang AST)
    ↓
GetOrCreateMLIRFunction()
    ↓
创建 func.func
    ↓
MLIRScanner::init()
    ↓
处理参数映射
    ↓
Visit(函数体)
    ↓
生成 MLIR 操作
    ↓
func.func (MLIR)
```

### 3. 控制流转换
```
C/C++ 控制流
    ↓
if → scf.if / affine.if
for → scf.for / affine.for
while → scf.while
switch → cf.switch
    ↓
MLIR 控制流
```

## 关键转换策略

### 1. 内存管理
- **栈分配**: `alloca` → `memref.alloca` 
- **堆分配**: `malloc/new` → `memref.alloc`
- **指针运算**: 转换为 `memref` 索引操作
- **引用**: 保持为 `memref` 类型

### 2. 并行化支持
- **OpenMP**: `#pragma omp` → `omp` 方言
- **CUDA**: 核函数 → `gpu.launch` 
- **并行循环**: 识别并转换为 `scf.parallel`

### 3. 优化机会识别
- **循环不变量**: 标记可外提的计算
- **归约操作**: 识别归约模式
- **仿射循环**: 分析循环边界的仿射性

## Pass Pipeline

### 标准优化流程
```
1. PolygeistCanonicalize  // 规范化
2. CSE                    // 公共子表达式消除
3. PolygeistMem2Reg      // 内存提升到寄存器
4. CanonicalizeFor       // 循环规范化
5. RaiseSCFToAffine      // 提升到Affine
6. AffineOptimizations   // Affine优化
7. LowerToLLVM          // 降低到LLVM
```

### GPU优化流程
```
1. ConvertParallelToGPU  // 并行转GPU
2. GPUKernelOutlining   // 核函数提取
3. GPUToNVVM/ROCm       // GPU方言转换
4. SerializeToCubin     // 序列化
```

## 命令行选项

### 基本选项
- `-function <name>`: 指定要编译的函数
- `-o <file>`: 输出文件
- `-S`: 生成汇编代码
- `-emit-llvm`: 生成 LLVM IR
- `-immediate`: 生成原始 MLIR

### 优化选项
- `-O0/-O1/-O2/-O3`: 优化级别
- `-raise-scf-to-affine`: 提升到 Affine
- `-polyhedral-opt`: 启用多面体优化
- `-scal-rep`: 标量替换
- `-parallel-licm`: 并行循环不变量外提

### GPU选项
- `-emit-cuda`: 生成 CUDA 代码
- `-emit-rocm`: 生成 ROCm 代码
- `-cuda-lower`: 添加 CUDA 并行循环
- `-cuda-gpu-arch`: 指定 GPU 架构

## 扩展点

### 1. 添加新的 AST 访问器
在 `MLIRScanner` 中添加新的 `Visit*` 方法

### 2. 添加新的类型转换
在 `MLIRASTConsumer::getMLIRType()` 中添加类型映射

### 3. 添加新的优化 Pass
在 Pass Pipeline 中插入新的优化遍

### 4. 支持新的语言特性
扩展 AST 访问器和类型系统

## 核心转换机制

如需深入了解 cgeist 如何将 Clang AST 转换为 MLIR 方言的详细过程，请参阅：

**📖 [CORE.md - cgeist 核心转换机制详解](./CORE.md)**

该文档详细分析了：
- 整体架构和类关系
- 类型转换系统
- 表达式和语句转换
- 方言选择策略
- C++特性支持
- 优化管道

## 与 polygeist-opt 的接口

cgeist 生成的 MLIR IR 可以直接传递给 polygeist-opt 进行进一步优化：

```bash
cgeist input.c -immediate | polygeist-opt --polygeist-canonicalize
```

生成的 MLIR 使用标准方言：
- `func`: 函数
- `scf`: 结构化控制流
- `affine`: 仿射循环
- `memref`: 内存引用
- `arith`: 算术操作
- `cf`: 控制流

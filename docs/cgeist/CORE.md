# cgeist 核心转换机制详解

## 概述

本文档详细分析 `tools/cgeist/Lib/clang-mlir.cc` 文件，深入解释 cgeist 如何将 Clang AST 转换成各种 MLIR 方言。整个转换过程基于访问者模式（Visitor Pattern），通过递归遍历 AST 节点来生成相应的 MLIR 操作。

## 整体架构

### 核心类关系

```mermaid
graph TB
    subgraph "AST输入层"
        ClangAST[Clang AST]
        TopLevelDecl[顶层声明]
        FuncDecl[函数声明]
        Stmt[语句]
        Expr[表达式]
    end
    
    subgraph "转换协调层"
        MLIRAction[MLIRAction]
        MLIRASTConsumer[MLIRASTConsumer]
        SymbolTable[符号表管理]
        TypeConverter[类型转换器]
    end
    
    subgraph "核心转换层"
        MLIRScanner[MLIRScanner]
        StmtVisitor[StmtVisitor接口]
        ValueCategory[ValueCategory]
        OpBuilder[OpBuilder]
    end
    
    subgraph "MLIR生成层"
        FuncOps[func方言操作]
        SCFOps[scf方言操作] 
        ArithOps[arith方言操作]
        MemRefOps[memref方言操作]
        PolygeistOps[polygeist方言操作]
        LLVMOps[llvm方言操作]
    end
    
    ClangAST --> MLIRAction
    MLIRAction --> MLIRASTConsumer
    MLIRASTConsumer --> SymbolTable
    MLIRASTConsumer --> TypeConverter
    MLIRASTConsumer --> MLIRScanner
    MLIRScanner --> StmtVisitor
    MLIRScanner --> ValueCategory
    MLIRScanner --> OpBuilder
    
    TopLevelDecl --> MLIRASTConsumer
    FuncDecl --> MLIRScanner
    Stmt --> StmtVisitor
    Expr --> StmtVisitor
    
    OpBuilder --> FuncOps
    OpBuilder --> SCFOps
    OpBuilder --> ArithOps
    OpBuilder --> MemRefOps
    OpBuilder --> PolygeistOps
    OpBuilder --> LLVMOps
```

## 第一层：前端接口层

### MLIRAction 类
**位置**: `tools/cgeist/Lib/clang-mlir.cc:5846-5867`

```cpp
class MLIRAction : public clang::ASTFrontendAction {
public:
  std::set<std::string> emitIfFound;
  std::set<std::string> done;
  mlir::OwningOpRef<mlir::ModuleOp> &module;
  // 各种全局符号表
  std::map<std::string, mlir::LLVM::GlobalOp> llvmStringGlobals;
  std::map<std::string, std::pair<mlir::memref::GlobalOp, bool>> globals;
  std::map<std::string, mlir::func::FuncOp> functions;
  std::map<std::string, mlir::LLVM::GlobalOp> llvmGlobals;
  std::map<std::string, mlir::LLVM::LLVMFuncOp> llvmFunctions;
};
```

**功能**:
- 作为 Clang 前端操作的入口点
- 管理所有全局符号表（函数、变量、字符串常量等）
- 创建并返回 `MLIRASTConsumer` 实例

### MLIRASTConsumer 类
**位置**: `tools/cgeist/Lib/clang-mlir.h:52-146`

**核心职责**:
1. **顶层声明处理**: `HandleTopLevelDecl()` 处理所有顶层声明
2. **函数管理**: `GetOrCreateMLIRFunction()` 创建或获取函数
3. **类型转换**: `getMLIRType()` 将 Clang 类型转换为 MLIR 类型
4. **全局变量管理**: `GetOrCreateGlobal()` 处理全局变量
5. **符号管理**: 维护各种符号表，避免重复创建

#### 关键方法详解

##### HandleTopLevelDecl()
**位置**: `tools/cgeist/Lib/clang-mlir.cc:5321-5410`

```cpp
bool MLIRASTConsumer::HandleTopLevelDecl(DeclGroupRef dg) {
  for (it = dg.begin(); it != dg.end(); ++it) {
    // 处理命名空间
    if (auto NS = dyn_cast<clang::NamespaceDecl>(*it)) {
      HandleDeclContext(NS);
      continue;
    }
    
    // 处理函数声明
    FunctionDecl *fd = dyn_cast<clang::FunctionDecl>(*it);
    if (!fd) continue;
    
    // 检查是否需要生成代码
    if (!fd->hasBody()) continue;
    if (fd->isTemplated()) continue;
    
    // 过滤不需要的标准库函数
    if (StringRef(name).startswith("_ZNKSt")) continue;
    if (StringRef(name).startswith("_ZSt")) continue;
    
    // 添加到待处理队列
    functionsToEmit.push_back(fd);
  }
}
```

**处理流程**:
1. 遍历声明组中的每个声明
2. 根据声明类型分派处理
3. 对函数声明进行过滤（排除模板、标准库函数等）
4. 将需要处理的函数添加到 `functionsToEmit` 队列

##### run() 方法
**位置**: `tools/cgeist/Lib/clang-mlir.cc:5223-5247`

```cpp
void MLIRASTConsumer::run() {
  while (functionsToEmit.size()) {
    const FunctionDecl *FD = functionsToEmit.front();
    functionsToEmit.pop_front();
    
    // 生成函数名（处理重载）
    std::string name = CGM.getMangledName(FD).str();
    
    if (done.count(name)) continue;
    done.insert(name);
    
    // 创建 MLIRScanner 并初始化
    MLIRScanner ms(*this, module, LTInfo);
    ms.init(GetOrCreateMLIRFunction(FD), FD);
  }
}
```

**执行流程**:
1. 从队列中取出待处理函数
2. 生成重整后的函数名
3. 避免重复处理已完成的函数
4. 为每个函数创建独立的 `MLIRScanner` 实例进行转换

## 第二层：类型转换层

### 类型转换核心机制

#### getMLIRType() 方法
**位置**: `tools/cgeist/Lib/clang-mlir.cc:5441-5832`

这是整个转换过程中最关键的方法之一，负责将 Clang 类型映射到 MLIR 类型：

```cpp
mlir::Type MLIRASTConsumer::getMLIRType(clang::QualType t, bool *implicitRef, bool allowMerge) {
  // 基本类型映射
  if (t->isVoidType()) return builder.getNoneType();
  
  // 整数类型
  if (auto bit = dyn_cast<clang::BuiltinType>(&*t)) {
    switch (bit->getKind()) {
    case clang::BuiltinType::Bool:
      return builder.getIntegerType(1);
    case clang::BuiltinType::Char_S:
    case clang::BuiltinType::SChar:
      return builder.getIntegerType(8);
    case clang::BuiltinType::Int:
      return builder.getIntegerType(32);
    case clang::BuiltinType::Long:
    case clang::BuiltinType::LongLong:
      return builder.getIntegerType(64);
    }
  }
  
  // 浮点类型
  if (t->isFloatingType()) {
    if (t->isFloat16Type()) return builder.getF16Type();
    if (t->isHalfType()) return builder.getF16Type();  
    if (t->isFloatType()) return builder.getF32Type();
    if (t->isDoubleType()) return builder.getF64Type();
  }
  
  // 指针类型 -> MemRef 或 LLVM 指针
  if (auto PT = dyn_cast<clang::PointerType>(&*t)) {
    auto ET = PT->getPointeeType();
    // 决定使用 MemRef ABI 还是 LLVM ABI
    if (memRefABI && !isLLVMStructABI(...)) {
      return MemRefType::get({ShapedType::kDynamic}, getMLIRType(ET));
    } else {
      return LLVM::LLVMPointerType::get(getMLIRType(ET));
    }
  }
  
  // 数组类型 -> MemRef
  if (auto AT = dyn_cast<ArrayType>(&*t)) {
    auto shape = std::vector<int64_t>();
    while (AT) {
      if (auto CAT = dyn_cast<ConstantArrayType>(AT)) {
        shape.push_back(CAT->getSize().getExtValue());
      } else {
        shape.push_back(ShapedType::kDynamic);
      }
      AT = dyn_cast<ArrayType>(AT->getElementType());
    }
    return MemRefType::get(shape, getMLIRType(elementType));
  }
}
```

#### 类型转换策略

1. **基本类型映射**:
   - `bool` → `i1`
   - `int` → `i32` 
   - `long` → `i64`
   - `float` → `f32`
   - `double` → `f64`

2. **复合类型策略**:
   - **指针类型**: 优先使用 `memref<?xT>`，某些情况下使用 `!llvm.ptr<T>`
   - **数组类型**: 转换为 `memref<SxT>`（S为维度）
   - **结构体**: 根据是否包含虚函数等特征选择 LLVM 结构体或 MemRef
   - **引用类型**: 当作指针处理，设置引用标记

3. **ABI 选择逻辑**:
```cpp
bool isLLVMStructABI(const RecordDecl *RD, llvm::StructType *ST) {
  if (!CombinedStructABI) return true;
  if (RD->isUnion()) return true;
  if (auto CXRD = dyn_cast<CXXRecordDecl>(RD)) {
    if (CXRD->getNumVBases()) return true;  // 有虚基类
    for (auto m : CXRD->methods()) {
      if (m->isVirtualAsWritten() || m->isPure())
        return true;  // 有虚函数
    }
  }
  return false;
}
```

## 第三层：核心转换引擎 - MLIRScanner

### MLIRScanner 类架构

`MLIRScanner` 继承自 `StmtVisitor<MLIRScanner, ValueCategory>`，使用访问者模式处理所有 AST 节点：

```cpp
class MLIRScanner : public StmtVisitor<MLIRScanner, ValueCategory> {
private:
  MLIRASTConsumer &Glob;                    // 全局状态
  mlir::OwningOpRef<mlir::ModuleOp> &module; // MLIR 模块
  mlir::OpBuilder builder;                  // MLIR 操作构建器
  mlir::Block *allocationScope;             // 分配作用域
  
  // 函数上下文
  mlir::func::FuncOp function;
  const FunctionDecl *EmittingFunctionDecl;
  
  // 符号表和变量映射
  std::map<const ParmVarDecl *, ValueCategory> params;
  std::map<const VarDecl *, ValueCategory> locals;
  
  // 循环和控制流状态
  std::vector<LoopContext> loops;
  mlir::Value returnVal;
};
```

### 初始化流程 - init() 方法

**位置**: `tools/cgeist/Lib/clang-mlir.cc:221-471`

```cpp
void MLIRScanner::init(mlir::func::FuncOp function, const FunctionDecl *fd) {
  this->function = function;
  this->EmittingFunctionDecl = fd;
  
  // 1. 设置函数入口块
  setEntryAndAllocBlock(function.addEntryBlock());
  
  // 2. 处理 C++ 方法的 this 指针
  unsigned i = 0;
  if (auto CM = dyn_cast<CXXMethodDecl>(fd)) {
    if (CM->isInstance()) {
      mlir::Value val = function.getArgument(i);
      ThisVal = ValueCategory(val, /*isReference*/ false);
      i++;
    }
  }
  
  // 3. 处理函数参数
  for (auto parm : fd->parameters()) {
    bool isArray = false;
    mlir::Value val = function.getArgument(i);
    
    if (isArray || parm->getType()->isReferenceType()) {
      // 数组和引用参数直接使用
      params.emplace(parm, ValueCategory(val, /*isReference*/ true));
    } else {
      // 值参数需要分配局部存储
      auto alloc = createAllocOp(val.getType(), parm, /*memspace*/ 0, isArray);
      ValueCategory(alloc, /*isReference*/ true).store(loc, builder, val);
    }
    i++;
  }
  
  // 4. 处理 C++ 构造函数初始化列表
  if (auto CC = dyn_cast<CXXConstructorDecl>(fd)) {
    for (auto expr : CC->inits()) {
      // 处理成员初始化
      // 处理基类初始化
      // 处理委托构造函数
    }
  }
  
  // 5. 设置循环和返回值上下文
  setupControlFlowContext();
  
  // 6. 处理函数体
  if (Stmt *stmt = fd->getBody()) {
    Visit(stmt);  // 递归访问语句
  }
  
  // 7. 生成返回指令
  if (function.getFunctionType().getResults().size()) {
    mlir::Value vals[] = {builder.create<mlir::memref::LoadOp>(loc, returnVal)};
    builder.create<func::ReturnOp>(loc, vals);
  } else {
    builder.create<func::ReturnOp>(loc);
  }
}
```

### ValueCategory - 值类别系统

**位置**: `tools/cgeist/Lib/ValueCategory.h`

cgeist 使用 `ValueCategory` 类来管理 C++ 的复杂值语义：

```cpp
class ValueCategory {
public:
  mlir::Value val;      // MLIR 值
  bool isReference;     // 是否为引用
  
  // 构造函数
  ValueCategory(mlir::Value val, bool isReference);
  
  // 核心方法
  mlir::Value getValue(mlir::Location loc, mlir::OpBuilder &builder);
  void store(mlir::Location loc, mlir::OpBuilder &builder, 
             ValueCategory rhs, bool isArray = false);
  ValueCategory dereference(mlir::Location loc, mlir::OpBuilder &builder);
};
```

**功能**:
- **getValue()**: 对引用执行 load 操作，值直接返回
- **store()**: 对引用执行 store 操作
- **dereference()**: 处理指针解引用

## 第四层：表达式转换详解

### 常量表达式转换

#### 整数字面量
**位置**: `tools/cgeist/Lib/clang-mlir.cc:672-678`

```cpp
ValueCategory MLIRScanner::VisitIntegerLiteral(clang::IntegerLiteral *expr) {
  auto ty = getMLIRType(expr->getType()).cast<mlir::IntegerType>();
  return ValueCategory(
    builder.create<arith::ConstantIntOp>(
      getMLIRLocation(expr->getExprLoc()),
      expr->getValue().getSExtValue(), 
      ty),
    /*isReference*/ false);
}
```

**转换过程**:
1. 获取 Clang 整数类型并转换为 MLIR 整数类型
2. 提取字面量值
3. 创建 `arith.constant` 操作
4. 返回值类别（非引用）

#### 浮点字面量
**位置**: `tools/cgeist/Lib/clang-mlir.cc:689-695`

```cpp
ValueCategory MLIRScanner::VisitFloatingLiteral(clang::FloatingLiteral *expr) {
  auto ty = getMLIRType(expr->getType()).cast<mlir::FloatType>();
  return ValueCategory(
    builder.create<ConstantFloatOp>(
      getMLIRLocation(expr->getExprLoc()),
      expr->getValue(), 
      ty),
    /*isReference*/ false);
}
```

#### 字符串字面量
**位置**: `tools/cgeist/Lib/clang-mlir.cc:730-735`

```cpp
ValueCategory MLIRScanner::VisitStringLiteral(clang::StringLiteral *expr) {
  auto loc = getMLIRLocation(expr->getExprLoc());
  return ValueCategory(
    Glob.GetOrCreateGlobalLLVMString(loc, builder, expr->getString()),
    /*isReference*/ true);
}
```

**处理策略**:
1. 字符串常量被存储为全局常量
2. 返回指向全局常量的引用
3. 使用 LLVM 方言的全局操作

### 二元操作符转换

**位置**: `tools/cgeist/Lib/clang-mlir.cc:2562-3270`

#### 算术操作
```cpp
ValueCategory MLIRScanner::VisitBinaryOperator(clang::BinaryOperator *BO) {
  auto loc = getMLIRLocation(BO->getExprLoc());
  
  auto lhs = Visit(BO->getLHS());
  auto rhs = Visit(BO->getRHS());
  
  switch (BO->getOpcode()) {
  case clang::BinaryOperator::Opcode::BO_Add:
    if (BO->getType()->isIntegerType()) {
      return ValueCategory(
        builder.create<arith::AddIOp>(loc, 
          lhs.getValue(loc, builder),
          rhs.getValue(loc, builder)),
        /*isReference*/ false);
    } else if (BO->getType()->isFloatingType()) {
      return ValueCategory(
        builder.create<arith::AddFOp>(loc,
          lhs.getValue(loc, builder),
          rhs.getValue(loc, builder)),
        /*isReference*/ false);
    }
    break;
    
  case clang::BinaryOperator::Opcode::BO_Mul:
    // 类似处理乘法
    break;
  }
}
```

**转换映射**:
- `+` → `arith.addi` (整数) / `arith.addf` (浮点)
- `-` → `arith.subi` / `arith.subf`
- `*` → `arith.muli` / `arith.mulf`
- `/` → `arith.divsi`/`arith.divui` / `arith.divf`

#### 逻辑操作
```cpp
case clang::BinaryOperator::Opcode::BO_LAnd: {
  // 短路求值：如果 lhs 为 false，直接返回 false
  auto cond = lhs.getValue(loc, builder);
  auto ifOp = builder.create<mlir::scf::IfOp>(
    loc, types, cond, /*hasElseRegion*/ true);
    
  // then 分支：计算 rhs
  builder.setInsertionPointToStart(&ifOp.getThenRegion().back());
  auto rhs = Visit(BO->getRHS()).getValue(loc, builder);
  builder.create<mlir::scf::YieldOp>(loc, rhs);
  
  // else 分支：直接返回 false
  builder.setInsertionPointToStart(&ifOp.getElseRegion().back());
  builder.create<mlir::scf::YieldOp>(loc, 
    builder.create<ConstantIntOp>(loc, 0, types[0]));
    
  return ValueCategory(ifOp.getResult(0), /*isReference*/ false);
}
```

**特殊处理**:
- **逻辑与/或**: 使用 `scf.if` 实现短路求值
- **比较操作**: 使用 `arith.cmpi`/`arith.cmpf`
- **赋值操作**: 通过 `ValueCategory.store()` 实现

### 函数调用转换

**位置**: `tools/cgeist/Lib/CGCall.cc`

函数调用是最复杂的转换之一，需要处理：

1. **参数类型转换和传递**
2. **调用约定**
3. **返回值处理**
4. **特殊函数（构造函数、运算符重载等）**

```cpp
ValueCategory MLIRScanner::VisitCallExpr(CallExpr *expr) {
  // 1. 确定被调用函数
  auto callee = GetCallee(expr);
  auto tocall = EmitDirectCallee(callee);
  
  // 2. 处理参数
  SmallVector<mlir::Value> args;
  for (auto *a : expr->arguments()) {
    auto argValue = Visit(a);
    // 根据参数类型决定传值还是传引用
    if (needsReference(a->getType())) {
      args.push_back(argValue.val);  // 传引用
    } else {
      args.push_back(argValue.getValue(loc, builder));  // 传值
    }
  }
  
  // 3. 生成函数调用
  auto callOp = builder.create<func::CallOp>(
    loc, tocall, args);
    
  // 4. 处理返回值
  if (callOp.getNumResults() > 0) {
    return ValueCategory(callOp.getResult(0), /*isReference*/ false);
  } else {
    return ValueCategory();
  }
}
```

## 第五层：语句转换详解

### 控制流语句转换

#### if 语句转换
**位置**: `tools/cgeist/Lib/CGStmt.cc`

```cpp
ValueCategory MLIRScanner::VisitIfStmt(clang::IfStmt *stmt) {
  auto loc = getMLIRLocation(stmt->getBeginLoc());
  
  // 1. 计算条件表达式
  auto condValue = Visit(stmt->getCond()).getValue(loc, builder);
  
  // 2. 创建 scf.if 操作
  auto ifOp = builder.create<scf::IfOp>(
    loc, condValue, stmt->getElse() != nullptr);
    
  // 3. 处理 then 分支
  auto oldIP = builder.saveInsertionPoint();
  builder.setInsertionPointToStart(&ifOp.getThenRegion().front());
  Visit(stmt->getThen());
  
  // 4. 处理 else 分支（如果存在）
  if (stmt->getElse()) {
    builder.setInsertionPointToStart(&ifOp.getElseRegion().front());
    Visit(stmt->getElse());
  }
  
  // 5. 恢复插入点
  builder.restoreInsertionPoint(oldIP);
  
  return ValueCategory();
}
```

**转换特点**:
- C 的 `if` 语句 → MLIR 的 `scf.if` 操作
- 自动处理条件表达式的类型转换（非零即真）
- 支持嵌套的 if-else 结构

#### for 循环转换
```cpp
ValueCategory MLIRScanner::VisitForStmt(clang::ForStmt *stmt) {
  // 1. 处理初始化
  if (stmt->getInit()) {
    Visit(stmt->getInit());
  }
  
  // 2. 尝试转换为 affine.for（如果可能）
  if (canConvertToAffineLoop(stmt)) {
    return convertToAffineFor(stmt);
  }
  
  // 3. 否则转换为 scf.while
  return convertToSCFWhile(stmt);
}

ValueCategory MLIRScanner::convertToAffineFor(clang::ForStmt *stmt) {
  // 分析循环边界和步长
  auto [lowerBound, upperBound, step] = analyzeLoopBounds(stmt);
  
  // 创建 affine.for
  auto forOp = builder.create<affine::AffineForOp>(
    loc, lowerBound, upperBound, step);
    
  // 在循环体内处理语句
  builder.setInsertionPointToStart(forOp.getBody());
  Visit(stmt->getBody());
  
  return ValueCategory();
}
```

**循环转换策略**:
1. **简单循环**: `for(int i=0; i<n; i++)` → `affine.for %i = 0 to %n`
2. **复杂循环**: 包含复杂条件或步长 → `scf.while`
3. **并行循环**: OpenMP 循环 → `scf.parallel`

#### while 循环转换
```cpp
ValueCategory MLIRScanner::VisitWhileStmt(clang::WhileStmt *stmt) {
  // 创建 scf.while 操作
  auto whileOp = builder.create<scf::WhileOp>(loc, TypeRange{}, ValueRange{});
  
  // before 区域：检查条件
  builder.setInsertionPointToStart(&whileOp.getBefore().front());
  auto cond = Visit(stmt->getCond()).getValue(loc, builder);
  builder.create<scf::ConditionOp>(loc, cond, ValueRange{});
  
  // after 区域：循环体
  builder.setInsertionPointToStart(&whileOp.getAfter().front());
  Visit(stmt->getBody());
  builder.create<scf::YieldOp>(loc, ValueRange{});
  
  return ValueCategory();
}
```

### 声明语句转换

#### 变量声明
**位置**: `tools/cgeist/Lib/clang-mlir.cc:939-1088`

```cpp
ValueCategory MLIRScanner::VisitVarDecl(clang::VarDecl *decl) {
  auto loc = getMLIRLocation(decl->getBeginLoc());
  
  // 1. 确定变量类型和存储
  bool isArray = false;
  auto mlirType = getMLIRType(decl->getType(), &isArray);
  
  // 2. 创建分配操作
  mlir::Value alloc;
  if (decl->hasLocalStorage()) {
    // 局部变量：使用 memref.alloca
    alloc = builder.create<memref::AllocaOp>(loc, 
      MemRefType::get({}, mlirType));
  } else {
    // 全局变量：通过 MLIRASTConsumer 创建
    auto [globalOp, _] = Glob.GetOrCreateGlobal(decl);
    alloc = builder.create<memref::GetGlobalOp>(loc, globalOp);
  }
  
  // 3. 处理初始化表达式
  if (decl->hasInit()) {
    auto initValue = Visit(decl->getInit());
    ValueCategory(alloc, /*isReference*/ true)
      .store(loc, builder, initValue, isArray);
  }
  
  // 4. 将变量加入符号表
  locals.emplace(decl, ValueCategory(alloc, /*isReference*/ true));
  
  return ValueCategory();
}
```

**变量存储策略**:
- **局部变量**: `memref.alloca` 在栈上分配
- **全局变量**: `memref.global` + `memref.get_global`
- **数组变量**: 使用多维 MemRef
- **引用变量**: 存储原始指针，标记为引用

## 第六层：高级特性转换

### OpenMP 并行化

**位置**: `tools/cgeist/Lib/CGStmt.cc`

```cpp
ValueCategory MLIRScanner::VisitOMPParallelForDirective(
    OMPParallelForDirective *directive) {
  
  // 1. 分析循环特征
  auto forStmt = directive->getAssociatedStmt()->IgnoreContainers();
  auto [lowerBound, upperBound, step] = analyzeLoopBounds(forStmt);
  
  // 2. 创建并行循环
  auto parallelOp = builder.create<scf::ParallelOp>(
    loc, lowerBound, upperBound, step);
    
  // 3. 在并行体内处理循环体
  builder.setInsertionPointToStart(parallelOp.getBody());
  Visit(forStmt->getBody());
  
  return ValueCategory();
}
```

**OpenMP 转换映射**:
- `#pragma omp parallel for` → `scf.parallel`
- `#pragma omp parallel` → `omp.parallel`
- `#pragma omp critical` → `omp.critical`
- `#pragma omp barrier` → `omp.barrier`

### C++ 特性支持

#### 构造函数调用
```cpp
ValueCategory MLIRScanner::VisitCXXConstructExpr(CXXConstructExpr *expr) {
  // 1. 获取构造函数
  auto constructor = expr->getConstructor();
  auto funcOp = EmitDirectCallee(constructor);
  
  // 2. 准备参数（包括 this 指针）
  SmallVector<mlir::Value> args;
  if (thisPointer) {
    args.push_back(thisPointer);
  }
  for (auto *arg : expr->arguments()) {
    args.push_back(Visit(arg).getValue(loc, builder));
  }
  
  // 3. 调用构造函数
  builder.create<func::CallOp>(loc, funcOp, args);
  
  return ValueCategory();
}
```

#### 成员访问
```cpp
ValueCategory MLIRScanner::VisitMemberExpr(MemberExpr *expr) {
  // 1. 获取对象
  auto object = Visit(expr->getBase());
  
  // 2. 获取字段信息
  auto fieldDecl = dyn_cast<FieldDecl>(expr->getMemberDecl());
  
  // 3. 计算字段偏移
  auto fieldAccess = CommonFieldLookup(
    loc, expr->getBase()->getType(),
    fieldDecl, object.val, /*isLValue*/ true);
    
  return fieldAccess;
}
```

### 内存管理

#### 动态分配
```cpp
ValueCategory MLIRScanner::VisitCXXNewExpr(CXXNewExpr *expr) {
  // 1. 计算分配大小
  auto elementType = getMLIRType(expr->getAllocatedType());
  auto typeSize = builder.create<polygeist::TypeSizeOp>(
    loc, builder.getIndexType(), TypeAttr::get(elementType));
    
  // 2. 调用分配函数
  auto mallocFn = Glob.GetOrCreateMallocFunction();
  auto ptr = builder.create<func::CallOp>(loc, mallocFn, typeSize);
  
  // 3. 类型转换
  auto typedPtr = builder.create<LLVM::BitcastOp>(
    loc, LLVM::LLVMPointerType::get(elementType), ptr.getResult(0));
    
  // 4. 调用构造函数（如果需要）
  if (expr->hasInitializer()) {
    // 调用构造函数初始化
  }
  
  return ValueCategory(typedPtr, /*isReference*/ true);
}
```

## 方言选择策略

### 方言使用决策树

```mermaid
graph TD
    Input[输入AST节点] --> TypeCheck{类型检查}
    
    TypeCheck -->|基本类型| ArithDialect[arith方言]
    TypeCheck -->|控制流| ControlFlow{控制流类型}
    TypeCheck -->|内存操作| MemoryOp{内存操作类型}
    TypeCheck -->|函数相关| FuncDialect[func方言]
    
    ControlFlow -->|简单循环| AffineCheck{可否提升到仿射?}
    ControlFlow -->|复杂循环| SCFDialect[scf方言]
    ControlFlow -->|条件分支| SCFDialect
    
    AffineCheck -->|是| AffineDialect[affine方言]
    AffineCheck -->|否| SCFDialect
    
    MemoryOp -->|栈分配| MemRefDialect[memref方言]
    MemoryOp -->|堆分配| LLVMCheck{使用LLVM ABI?}
    MemoryOp -->|全局变量| MemRefDialect
    
    LLVMCheck -->|是| LLVMDialect[llvm方言]
    LLVMCheck -->|否| MemRefDialect
    
    ArithDialect --> Output[生成MLIR操作]
    SCFDialect --> Output
    AffineDialect --> Output
    MemRefDialect --> Output
    FuncDialect --> Output
    LLVMDialect --> Output
```

### 关键决策点

1. **内存模型选择**:
   - **MemRef ABI**: 默认选择，支持多维数组，类型安全
   - **LLVM ABI**: 用于与 C 库交互，处理复杂结构体

2. **循环表示选择**:
   - **Affine**: 静态可分析的循环，支持多面体优化
   - **SCF**: 通用循环结构，支持复杂控制流

3. **并行性表示**:
   - **scf.parallel**: CPU 并行循环
   - **gpu.launch**: GPU 核函数
   - **omp.parallel**: OpenMP 并行区域

## 优化和转换管道

### 生成阶段的优化

1. **即时优化**:
   - 常量折叠
   - 死代码消除
   - 类型强制转换优化

2. **结构优化**:
   - 循环提升到 Affine
   - 内存访问合并
   - 控制流简化

### 错误处理和诊断

```cpp
void MLIRScanner::emitError(mlir::Location loc, const Twine &message) {
  auto diagnostic = mlir::emitError(loc, message);
  // 添加源位置信息
  if (auto fileLineColLoc = dyn_cast<mlir::FileLineColLoc>(loc)) {
    diagnostic << " at " << fileLineColLoc.getFilename() 
               << ":" << fileLineColLoc.getLine() 
               << ":" << fileLineColLoc.getColumn();
  }
}
```

**错误处理策略**:
- 保留原始源位置信息
- 提供详细的错误消息
- 在不支持的特性上提供降级方案

## 总结

cgeist 的核心转换机制可以总结为以下几个关键特点：

1. **分层设计**: 从 AST 前端到 MLIR 后端的清晰分层
2. **访问者模式**: 系统地遍历和转换每个 AST 节点
3. **智能方言选择**: 根据代码特征选择最适合的 MLIR 方言
4. **值类别系统**: 正确处理 C++ 的复杂值语义
5. **渐进式转换**: 从高级抽象逐步降低到具体实现

整个转换过程既保持了 C/C++ 的语义正确性，又为后续的高级优化（如多面体变换、并行化等）奠定了基础。通过将代码提升到合适的抽象层次，cgeist 使得传统编译器难以实现的优化变为可能。

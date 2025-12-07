# Three.js Fn() 函数机制深度解析

## 概述

`Fn()` 是 Three.js TSL (Three.js Shading Language) 系统的核心函数，它将用户的 JavaScript 函数转换为可执行的着色器函数。理解 `Fn()` 的工作机制是掌握 TSL 系统的关键。

## Fn() 函数的基本用法

### 基本语法
```javascript
import { Fn, uniform, vec3, positionLocal } from 'three/tsl';

const myFunction = Fn( () => {
    // 用户定义的着色器逻辑
    const time = uniform(0);
    const pos = positionLocal;
    return vec3(
        Math.sin(pos.x + time.value),
        Math.cos(pos.y + time.value),
        Math.sin(pos.z + time.value)
    );
});
```

### 带布局的函数
```javascript
const complexFunction = Fn( ([input1, input2]) => {
    // 处理输入参数
    return input1.add(input2);
} ).setLayout({
    name: 'complexFunction',
    type: 'vec3',
    inputs: [
        { name: 'input1', type: 'vec3' },
        { name: 'input2', type: 'vec3' }
    ]
});
```

## Fn() 的内部工作机制

### 1. Fn() 函数调用流程

```javascript
// TSLCore.js 中的实现
export function Fn( jsFunc, layout = null ) {
    // Step 1: 创建 FnNode 实例
    const instance = new FnNode( jsFunc, layout );

    // Step 2: 返回代理对象
    return new Proxy( () => {}, {
        apply( target, thisArg, params ) {
            // 当函数被调用时 (如 myFunction())
            return instance.call( ...params );
        },
        get( target, prop, receiver ) {
            // 支持属性访问
            return Reflect.get( instance, prop, receiver );
        }
    });
}
```

### 2. FnNode 的创建过程

```javascript
class FnNode extends Node {
    constructor( jsFunc, layout = null ) {
        super();

        // Step 1: 包装用户函数
        this.shaderNode = new ShaderNode( jsFunc, nodeType );

        // Step 2: 设置布局信息
        if ( layout !== null ) {
            this.setLayout( layout );
        }

        // Step 3: 标记为函数节点
        this.isFn = true;
    }
}
```

### 3. 函数调用机制

```javascript
// 在 ShaderCallNode.call() 中
call( builder ) {
    const { shaderNode, rawInputs } = this;

    if ( shaderNode.layout ) {
        // 有布局信息的函数
        let functionNode = functionNodesCacheMap.get( shaderNode );

        if ( functionNode === undefined ) {
            // 构建函数节点
            functionNode = nodeObject( builder.buildFunctionNode( shaderNode ) );
            functionNodesCacheMap.set( shaderNode, functionNode );
        }

        builder.addInclude( functionNode );
        const inputs = rawInputs ? getLayoutParameters( rawInputs ) : null;
        result = nodeObject( functionNode.call( inputs ) );
    } else {
        // 无布局信息的内联函数
        const secureNodeBuilder = new Proxy( builder, { /* ... */ } );
        const inputs = rawInputs ? getProxyParameters( rawInputs ) : null;

        // 关键：执行用户的 JavaScript 函数
        const jsFunc = shaderNode.jsFunc;
        const outputNode = hasParameters || jsFunc.length > 1 ?
            jsFunc( inputs, secureNodeBuilder ) :
            jsFunc( secureNodeBuilder );

        result = nodeObject( outputNode );
    }

    return result;
}
```

## 用户函数执行的两种阶段

### 阶段 1: 编译时执行 - 节点图构建

当用户的 JavaScript 函数在编译时执行时，发生以下过程：

```javascript
// 用户代码
const myFunction = Fn(() => {
    const time = uniform(0);           // 创建 UniformNode
    const pos = positionLocal;         // 获取 PositionNode
    const wave = pos.x.mul(10.0).sin(); // 创建复杂节点链
    return vec3(wave, 0, 0);           // 创建返回节点
});

// 当 myFunction 被调用时：
material.colorNode = myFunction();     // 触发编译
```

**执行过程中的节点创建：**
- `uniform(0)` → 创建 `UniformNode` 实例
- `positionLocal` → 获取/创建 `PositionNode` 实例
- `pos.x` → 创建 `ArrayElementNode` (访问 .x 属性)
- `.mul(10.0)` → 创建 `OperatorNode` (乘法运算)
- `.sin()` → 创建 `MathNode` (正弦函数)
- `vec3(...)` → 创建 `JoinNode` (向量构造)

### 阶段 2: 运行时执行 - GPU 计算

编译完成后，生成的着色器代码在 GPU 上执行：

```glsl
// 生成的着色器函数
vec3 myFunction() {
    float time = u_time;
    vec3 pos = position;
    float wave = sin(pos.x * 10.0);
    return vec3(wave, 0.0, 0.0);
}

// 在片元着色器中使用
void main() {
    vec3 color = myFunction();
    gl_FragColor = vec4(color, 1.0);
}
```

## 函数节点类型

### 1. 内联函数 (Inline Functions)
```javascript
const inlineFunc = Fn(() => {
    return uniform(0).mul(2.0);
});

// 直接内联到着色器代码中，不生成单独函数
```

### 2. 具名函数 (Named Functions)
```javascript
const namedFunc = Fn(([value]) => {
    return value.mul(2.0);
}).setLayout({
    name: 'multiplyByTwo',
    type: 'float',
    inputs: [{ name: 'value', type: 'float' }]
});

// 生成独立的着色器函数
```

### 3. 递归函数
```javascript
// TSL 支持递归函数，但需要特殊处理
```

## 类型推断系统

### 自动类型推断
```javascript
const autoInfer = Fn(() => {
    // 自动推断返回类型
    const result = uniform(0);  // 推断为 float
    return result;
});
```

### 显式类型声明
```javascript
const explicitType = Fn(() => {
    return vec3(1, 0, 0);  // 显式 vec3 类型
}).setLayout({
    type: 'vec3'  // 明确声明返回类型
});
```

### 参数类型推断
```javascript
const withParams = Fn(([a, b]) => {
    return a.add(b);  // 根据使用推断参数类型
}).setLayout({
    inputs: [
        { name: 'a', type: 'vec3' },
        { name: 'b', type: 'vec3' }
    ],
    type: 'vec3'
});
```

## 缓存和优化机制

### 1. 函数缓存
```javascript
// 函数节点被缓存，避免重复编译
let functionNode = functionNodesCacheMap.get( shaderNode );
if ( functionNode === undefined ) {
    functionNode = nodeObject( builder.buildFunctionNode( shaderNode ) );
    functionNodesCacheMap.set( shaderNode, functionNode );
}
```

### 2. 节点共享
```javascript
// 相同的函数调用会共享节点
const sharedNode = this.getShared( builder );
if ( this !== sharedNode ) {
    return sharedNode.build( builder, output );
}
```

### 3. 上下文管理
```javascript
// 函数执行时的上下文保存
const previousSubBuildFn = builder.subBuildFn;
const previousFnCall = builder.fnCall;

builder.subBuildFn = subBuild;
builder.fnCall = this;

// 执行函数...

// 恢复上下文
builder.subBuildFn = previousSubBuildFn;
builder.fnCall = previousFnCall;
```

## 错误处理和调试

### 1. 编译时错误检查
```javascript
// 参数验证
function verifyParamsLimit( params ) {
    if ( minParams !== undefined && params.length < minParams ) {
        error( `TSL: "${ tslName }" parameter length is less than minimum required.` );
        return params.concat( new Array( minParams - params.length ).fill( 0 ) );
    }
}
```

### 2. 运行时调试
```javascript
// 使用 Inspector 调试函数
const debugFunction = Fn(() => {
    const result = complexCalculation();
    return result.toInspector('debug_result');
});
```

## 最佳实践

### 1. 函数设计原则
- 保持函数简单和专一
- 使用有意义的名称
- 合理使用类型声明
- 避免过度嵌套

### 2. 性能优化
- 使用缓存避免重复计算
- 合理使用全局节点
- 注意函数调用开销

### 3. 可读性
- 添加适当的注释
- 使用描述性的变量名
- 合理分解复杂逻辑

## 总结

`Fn()` 函数是 TSL 系统的核心，它通过以下机制实现了 JavaScript 到着色器的无缝转换：

1. **函数包装**：将 JavaScript 函数包装为节点系统的一部分
2. **代码生成**：在编译时执行用户代码，收集节点信息
3. **类型推断**：自动或显式地确定函数和参数类型
4. **优化缓存**：避免重复编译和计算
5. **上下文管理**：确保函数执行的正确环境

这种设计使得开发者能够用熟悉的 JavaScript 语法编写高性能的着色器代码，同时保持类型安全和性能优化。
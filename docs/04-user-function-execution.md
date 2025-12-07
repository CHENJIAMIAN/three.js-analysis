# 用户 JavaScript 函数执行机制详解

## 核心理解：用户函数执行的两个阶段

这是最关键的概念：**用户函数会执行两次，目的完全不同！**

1. **第一次执行：编译时 - 收集节点信息**
2. **第二次执行：运行时 - 在 GPU 上计算结果**

---

## 阶段 1: 编译时执行 - 节点图构建

### 1.1 触发时机
```javascript
// 用户的代码
const myFunction = Fn(() => {
    // 这段代码会在编译时执行！
    const time = uniform(0);           // 创建 UniformNode
    const pos = positionLocal;         // 获取 PositionNode
    const wave = pos.x.mul(10.0).sin(); // 创建 OperatorNode 和 MathNode
    return vec3(wave, 0, 0);           // 创建 JoinNode
});

material.colorNode = myFunction;       // 触发编译
```

### 1.2 执行过程详解

#### 步骤 1: 函数被调用
```javascript
// 在 ShaderCallNode.call() 中 (TSLCore.js:569)
const outputNode = hasParameters || jsFunc.length > 1 ?
    jsFunc( inputs, secureNodeBuilder ) :
    jsFunc( secureNodeBuilder );  // 这里调用用户的函数！
```

#### 步骤 2: 创建安全执行环境
```javascript
// 创建代理的 Builder，拦截用户对 builder 的访问
const secureNodeBuilder = new Proxy( builder, {
    get: ( target, property, receiver ) => {
        let value;
        if ( Symbol.iterator === property ) {
            value = function* () { yield undefined; };
        } else {
            value = Reflect.get( target, property, receiver );
        }
        return value;
    }
});
```

### 1.3 用户函数逐行分析

#### 第 1 行: `const time = uniform(0);`
```javascript
// 用户调用 uniform(0)
// 实际发生了什么：

1. uniform 是一个 nodeProxy 代理函数
2. 它创建一个新的 UniformNode 实例
3. 返回包装后的节点对象

// TSL 内部实现
export const uniform = nodeProxy( UniformNode );
// 等价于：
function uniform(value) {
    const node = new UniformNode(value);
    return nodeObject(node);  // 包装为 TSL 对象
}
```

**内存中的变化：**
- 创建 `UniformNode { value: 0 }`
- 存储到变量 `time`

#### 第 2 行: `const pos = positionLocal;`
```javascript
// positionLocal 是预定义的节点
export const positionLocal = nodeProxy( PositionNode, 'position' );

// 实际发生：
// 1. 检查是否已存在 positionLocal 节点
// 2. 如果不存在，创建新的 PositionNode
// 3. 缓存并返回
```

**内存中的变化：**
- `pos` 指向 `PositionNode { property: 'position' }`

#### 第 3 行: `const wave = pos.x.mul(10.0).sin();`

这是一个链式调用，每一步都有详细的过程：

##### 3.1: `pos.x`
```javascript
// Node 原型上的 .x 属性访问器
Object.defineProperties( Node.prototype, {
    x: {
        get() {
            this._cache = this._cache || {};
            let element = this._cache[ 'x' ];
            if ( element === undefined ) {
                // 创建 MemberNode，表示访问 .x 属性
                element = new MemberNode( this, new ConstNode( 'x', 'string' ) );
                this._cache[ 'x' ] = element;
            }
            return element;
        }
    }
});
```

**内存中的变化：**
- 创建 `MemberNode { object: PositionNode, property: 'x' }`
- 缓存在 `pos._cache.x`

##### 3.2: `.mul(10.0)`
```javascript
// Node.prototype.mul 是通过 addMethodChaining 添加的
Node.prototype[ 'mul' ] = function ( ...params ) {
    return this.isStackNode ?
        this.addToStack( nodeElement( ...params ) ) :
        nodeElement( this, ...params );
};

// nodeElement( this, ...params ) 创建 OperatorNode
function nodeElement( aNode, bNode ) {
    return new OperatorNode( '*', aNode, nodeObject(bNode) );
}
```

**内存中的变化：**
- `10.0` 被包装为 `ConstNode { value: 10.0, nodeType: 'float' }`
- 创建 `OperatorNode { op: '*', aNode: MemberNode, bNode: ConstNode }`

##### 3.3: `.sin()`
```javascript
// 类似地，sin 也创建 MathNode
function sinNode( node ) {
    return new MathNode( 'sin', nodeObject(node) );
}
```

**内存中的变化：**
- 创建 `MathNode { method: 'sin', aNode: OperatorNode }`

#### 第 4 行: `return vec3(wave, 0, 0);`
```javascript
// vec3 函数创建 JoinNode
export const vec3 = nodeProxy( JoinNode, 'vec3' );

// 执行过程：
function vec3( x, y, z ) {
    const node = new JoinNode( 'vec3', [x, y, z] );
    return nodeObject(node);
}
```

**内存中的变化：**
- 创建 `JoinNode { nodeType: 'vec3', nodes: [MathNode, ConstNode(0), ConstNode(0)] }`

### 1.4 执行结果

用户函数执行完成后，内存中的节点图结构：

```
JoinNode (vec3)
├── MathNode (sin)
│   └── OperatorNode (mul)
│       ├── MemberNode (.x)
│       │   └── PositionNode (positionLocal)
│       └── ConstNode (10.0)
├── ConstNode (0)
└── ConstNode (0)

外部引用：
└── UniformNode (time) - 会被收集但未使用
```

### 1.5 节点收集和上下文管理

#### 上下文保存
```javascript
// 在函数执行过程中
builder.addStack();                    // 创建新的栈上下文
builder.stack.outputNode = result;     // 保存函数返回值
return builder.removeStack();          // 移除栈，返回结果
```

#### 节点注册
```javascript
// 每个创建的节点都会被注册到 builder
builder.addNode( node );     // 添加到节点列表
builder.addChain( node );    // 添加到链式调用上下文
```

---

## 阶段 2: 运行时执行 - GPU 计算

### 2.1 着色器生成
NodeBuilder 将节点图转换为着色器代码：

```glsl
// 生成的着色器函数
vec3 myFunction() {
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

### 2.2 GPU 执行
- **每个像素**都会执行这个函数
- **uniform 值**从 CPU 传递到 GPU
- **位置信息**从顶点着色器传递到片元着色器

---

## 关键机制深入分析

### 1. 代理系统 (Proxy System)

#### 函数代理
```javascript
// Fn 返回的代理对象
return new Proxy( () => {}, {
    apply( target, thisArg, params ) {
        // 拦截函数调用，执行节点构建
        return instance.call( ...params );
    },
    get( target, prop, receiver ) {
        // 拦截属性访问
        return Reflect.get( instance, prop, receiver );
    }
});
```

#### 节点代理
```javascript
// uniform、positionLocal 等都是代理函数
export const uniform = nodeProxy( UniformNode );
// 每次调用 uniform(value) 都会创建新节点
```

### 2. 节点缓存机制

#### 属性缓存
```javascript
// pos.x 被缓存，避免重复创建
this._cache = this._cache || {};
let element = this._cache[ 'x' ];
if ( element === undefined ) {
    element = new MemberNode( this, new ConstNode( 'x', 'string' ) );
    this._cache[ 'x' ] = element;
}
```

#### 节点共享
```javascript
// 相同的节点会被共享
const sharedNode = this.getShared( builder );
if ( this !== sharedNode ) {
    return sharedNode.build( builder, output );
}
```

### 3. 类型推断和验证

#### 运行时类型检查
```javascript
// 节点创建时的类型推断
getNodeType( builder ) {
    if ( this.aNode && this.bNode ) {
        const aType = this.aNode.getNodeType( builder );
        const bType = this.bNode.getNodeType( builder );
        return getCompatibleType( aType, bType );
    }
    return this.nodeType;
}
```

### 4. 内存管理和垃圾回收

#### WeakMap 使用
```javascript
// NodeCache 使用 WeakMap 避免内存泄漏
class NodeCache {
    constructor() {
        this.nodesData = new WeakMap();  // 不阻止垃圾回收
    }
}
```

---

## 完整执行时序图

```javascript
// 1. 用户代码
const myFunction = Fn(() => {
    const time = uniform(0);
    const pos = positionLocal;
    return pos.x.mul(time.value);
});

// 2. 编译开始
material.colorNode = myFunction;
renderer.render(scene, camera);

// 3. 内部执行序列
TSL 执行序列：
├── material.needsUpdate = true
├── renderer.render() 触发重编译
├── NodeBuilder.build() 开始
├── buildStage = 'setup'
├── myFunction.call( builder )  // 用户函数执行
│   ├── uniform(0) → UniformNode
│   ├── positionLocal → PositionNode
│   ├── pos.x → MemberNode
│   ├── .mul() → OperatorNode
│   └── 返回 OperatorNode
├── 节点图构建完成
├── buildStage = 'analyze'
├── 依赖分析和类型推断
├── buildStage = 'generate'
├── 生成着色器代码
└── GPU 编译和执行
```

## 具体示例：从用户代码到节点图

### 用户代码
```javascript
const animatedColor = Fn(() => {
    const time = uniform(0);
    const pos = positionLocal;
    const animatedX = pos.x.mul(time.value);
    const animatedY = pos.y.mul(time.value.mul(2.0));
    return vec3(
        Math.sin(animatedX),
        Math.cos(animatedY),
        Math.sin(pos.z + time.value)
    );
})();
```

### 执行跟踪
```javascript
// 用户函数执行时，每一步的具体操作：

// 1. const time = uniform(0);
// → UniformNode { value: 0, nodeType: 'float' }

// 2. const pos = positionLocal;
// → PositionNode { property: 'position', nodeType: 'vec3' }

// 3. const animatedX = pos.x.mul(time.value);
// → MemberNode { object: PositionNode, property: 'x' }
// → UniformNode { value: 0 } (time.value)
// → OperatorNode { op: '*', aNode: MemberNode, bNode: UniformNode }

// 4. const animatedY = pos.y.mul(time.value.mul(2.0));
// → MemberNode { object: PositionNode, property: 'y' }
// → UniformNode { value: 0 } (time.value)
// → ConstNode { value: 2.0, nodeType: 'float' }
// → OperatorNode { op: '*', aNode: UniformNode, bNode: ConstNode }
// → OperatorNode { op: '*', aNode: MemberNode, bNode: OperatorNode }

// 5. Math.sin(animatedX)
// → MathNode { method: 'sin', aNode: OperatorNode }

// 6. Math.cos(animatedY)
// → MathNode { method: 'cos', aNode: OperatorNode }

// 7. Math.sin(pos.z + time.value)
// → MemberNode { object: PositionNode, property: 'z' }
// → OperatorNode { op: '+', aNode: MemberNode, bNode: UniformNode }
// → MathNode { method: 'sin', aNode: OperatorNode }

// 8. vec3(sinX, cosY, sinZ)
// → JoinNode { nodeType: 'vec3', nodes: [MathNode, MathNode, MathNode] }
```

### 最终节点图
```
JoinNode (vec3)
├── MathNode (sin)
│   └── OperatorNode (+)
│       ├── MemberNode (.z)
│       │   └── PositionNode (position)
│       └── UniformNode (time)
├── MathNode (cos)
│   └── OperatorNode (mul)
│       ├── MemberNode (.y)
│       │   └── PositionNode (position)
│       └── OperatorNode (mul)
│           ├── UniformNode (time)
│           └── ConstNode (2.0)
└── MathNode (sin)
    └── OperatorNode (mul)
        ├── MemberNode (.x)
        │   └── PositionNode (position)
        └── UniformNode (time)

共享的 UniformNode (time) 被多次引用但只创建一次
```

### 生成的着色器代码
```glsl
uniform float u_time;  // time uniform

vec3 animatedColor() {
    vec3 pos = position;
    float animatedX = pos.x * u_time;
    float animatedY = pos.y * (u_time * 2.0);

    return vec3(
        sin(animatedX),
        cos(animatedY),
        sin(pos.z + u_time)
    );
}
```

## 总结

用户 JavaScript 函数执行时发生的核心事件：

1. **不是数学计算**：不是为了得到最终结果
2. **是图构建**：为了创建节点图和依赖关系
3. **节点创建**：每行代码都创建对应的 Node 对象
4. **关系建立**：节点间的父子关系被建立
5. **类型推断**：每个节点的类型被确定
6. **缓存注册**：节点被注册到 builder 的缓存系统
7. **代码生成**：最终转换为着色器代码
8. **GPU 执行**：在 GPU 上真正进行数学计算

这就是为什么用户的 JavaScript 代码看起来像是在进行计算，实际上是在构建一个可执行的计算图！

理解这个机制对于掌握 TSL 系统至关重要，因为它解释了如何将高级的 JavaScript 编程体验与高性能的 GPU 计算完美结合。
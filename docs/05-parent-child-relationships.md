# Three.js 节点系统父子关系建立机制详解

## 核心概念：父子关系 ≠ 显式赋值

在 three.js 节点系统中，**父子关系不是通过显式设置建立的**，而是通过以下机制自动建立的：

1. **对象属性存储** - 节点作为其他节点的属性
2. **构造函数参数** - 节点作为构造函数参数传递
3. **数组存储** - 节点存储在数组中
4. **链式调用** - 通过方法调用建立关系

---

## 1. 父子关系建立的四种主要方式

### 1.1 构造函数参数方式（最常见）

当用户写这样的代码时：
```javascript
const wave = pos.x.mul(10.0).sin();
```

实际发生了什么：

#### 步骤 1: `.mul(10.0)` 创建 OperatorNode
```javascript
// 在 TSLCore.js 中调用
Node.prototype[ 'mul' ] = function ( ...params ) {
    return nodeElement( this, ...params );
};

// nodeElement 实际调用
function nodeElement( aNode, bNode ) {
    // 创建新的 OperatorNode，aNode 和 bNode 成为子节点
    return new OperatorNode( '*', aNode, nodeObject(bNode) );
}
```

**关键：** `this` (pos.x) 和 `10.0` 成为新 OperatorNode 的构造函数参数

#### 在 OperatorNode 构造函数中：
```javascript
class OperatorNode extends TempNode {
    constructor( op, aNode, bNode, ...params ) {
        super();

        this.op = op;           // 操作符：'*'
        this.aNode = aNode;     // 左操作数：pos.x (父节点)
        this.bNode = bNode;     // 右操作数：10.0 (父节点)
    }
}
```

**父子关系建立：**
- `OperatorNode` 是**父节点**
- `pos.x` (MemberNode) 是**子节点**（存储在 `aNode` 属性中）
- `10.0` (ConstNode) 是**子节点**（存储在 `bNode` 属性中）

### 1.2 属性存储方式

看 ArrayElementNode 的例子：
```javascript
// 当用户访问 pos.x 时
Object.defineProperties( Node.prototype, {
    x: {
        get() {
            this._cache = this._cache || {};
            let element = this._cache[ 'x' ];
            if ( element === undefined ) {
                // 创建 ArrayElementNode
                element = new ArrayElementNode( this, new ConstNode( 'x', 'string' ) );
                this._cache[ 'x' ] = element;  // 缓存
            }
            return element;
        }
    }
});
```

在 ArrayElementNode 中：
```javascript
class ArrayElementNode extends Node {
    constructor( node, indexNode ) {
        super();
        this.node = node;           // 父节点：pos (PositionNode)
        this.indexNode = indexNode;  // 子节点：'x' (ConstNode)
    }
}
```

**父子关系建立：**
- `ArrayElementNode` 是**父节点**
- `this` (PositionNode) 是**子节点**（存储在 `node` 属性中）
- `'x'` (ConstNode) 是**子节点**（存储在 `indexNode` 属性中）

### 1.3 数组存储方式

一些节点将子节点存储在数组中：
```javascript
class JoinNode extends Node {
    constructor( nodeType, nodes ) {
        super();
        this.nodeType = nodeType;
        this.nodes = nodes;  // 数组存储多个子节点
    }
}
```

当用户写 `vec3(wave, 0, 0)` 时：
```javascript
// JoinNode 中
this.nodes = [
    wave,           // MathNode
    0,              // ConstNode
    0               // ConstNode
];
```

### 1.4 动态属性方式

在 setup 阶段，节点会被动态添加到 properties 中：
```javascript
// 在 Node.setup() 中
setup( builder ) {
    const nodeProperties = builder.getNodeProperties( this );

    // 遍历所有子节点
    for ( const childNode of this.getChildren() ) {
        // 动态添加到 properties
        nodeProperties[ 'node' + index ] = childNode;
    }
}
```

---

## 2. 父子关系的发现机制

### 2.1 `_getChildren()` 方法 - 核心发现算法

```javascript
_getChildren( ignores = new Set() ) {
    const children = [];

    // 避免循环引用
    ignores.add( this );

    // 遍历所有对象属性
    for ( const property of Object.getOwnPropertyNames( this ) ) {
        const object = this[ property ];

        // 忽略私有属性和已忽略的节点
        if ( property.startsWith( '_' ) === true || ignores.has( object ) ) continue;

        // 处理数组中的节点
        if ( Array.isArray( object ) === true ) {
            for ( let i = 0; i < object.length; i ++ ) {
                const child = object[ i ];
                if ( child && child.isNode === true ) {
                    children.push( { property, index: i, childNode: child } );
                }
            }
        }
        // 处理单个节点
        else if ( object && object.isNode === true ) {
            children.push( { property, childNode: object } );
        }
    }

    return children;
}
```

### 2.2 工作原理示例

以 `OperatorNode` 为例：
```javascript
// OperatorNode 的属性结构
{
    op: '*',           // 不是节点，忽略
    aNode: MemberNode, // 是节点！被收集
    bNode: ConstNode,  // 是节点！被收集
    // ... 其他属性
}

// _getChildren() 会返回：
[
    { property: 'aNode', childNode: MemberNode },
    { property: 'bNode', childNode: ConstNode }
]
```

---

## 3. 父子关系的双向建立

### 3.1 子 → 父 关系（在 analyze 阶段建立）

```javascript
analyze( builder, output = null ) {
    // 父节点的 usageCount 增加
    const usageCount = builder.increaseUsage( this );

    if ( this.parents === true ) {
        const nodeData = builder.getDataFromNode( this, 'any' );
        nodeData.stages = nodeData.stages || {};
        nodeData.stages[ builder.shaderStage ] = nodeData.stages[ builder.shaderStage ] || [];
        nodeData.stages[ builder.shaderStage ].push( output );
    }

    // 递归处理子节点
    if ( usageCount === 1 ) {
        const nodeProperties = builder.getNodeProperties( this );

        for ( const childNode of Object.values( nodeProperties ) ) {
            if ( childNode && childNode.isNode === true ) {
                childNode.build( builder, this );  // 传入 this 作为 parent
            }
        }
    }
}
```

### 3.2 父 → 子 关系（在 setup 阶段建立）

```javascript
setup( builder ) {
    const nodeProperties = builder.getNodeProperties( this );

    // 遍历所有子节点
    for ( const childNode of Object.values( nodeProperties ) ) {
        if ( childNode && childNode.isNode === true ) {
            // 建立父子关系
            if ( childNode.parents === true ) {
                const childProperties = builder.getNodeProperties( childNode );
                childProperties.parents = childProperties.parents || [];
                childProperties.parents.push( this );  // 添加父节点引用
            }

            childNode.build( builder );
        }
    }
}
```

---

## 4. 链式调用中的父子关系建立

### 4.1 方法链式调用机制
```javascript
// TSLCore.js 中的方法链式调用
export function addMethodChaining( name, nodeElement ) {
    NodeElements.set( name, nodeElement );

    if ( name !== 'assign' ) {
        // 改变 Node 原型来添加方法链式调用
        Node.prototype[ name ] = function ( ...params ) {
            return this.isStackNode ?
                this.addToStack( nodeElement( ...params ) ) :
                nodeElement( this, ...params );
        };
    }
}
```

### 4.2 链式调用示例分析
```javascript
// 用户代码
const result = positionLocal.x.mul(10.0).sin();

// 实际执行过程：
// 1. positionLocal.x
const memberNode = new ArrayElementNode(positionLocal, 'x');

// 2. memberNode.mul(10.0)
const operatorNode = new OperatorNode('*', memberNode, 10.0);

// 3. operatorNode.sin()
const mathNode = new MathNode('sin', operatorNode);
```

每个步骤都建立了新的父子关系：
- `ArrayElementNode` → 父节点是用户代码的变量
- `OperatorNode` → 子节点是 `ArrayElementNode` 和 `ConstNode(10.0)`
- `MathNode` → 子节点是 `OperatorNode`

---

## 5. 完整的父子关系建立时序

### 用户代码：
```javascript
const time = uniform(0);
const pos = positionLocal;
const wave = pos.x.mul(10.0).sin();
```

### 执行时序：

#### 步骤 1: `uniform(0)`
```javascript
// 创建 UniformNode
const uniformNode = new UniformNode(0);
// 此时还没有父子关系
```

#### 步骤 2: `positionLocal`
```javascript
// 获取/创建 PositionNode
const positionNode = new PositionNode('position');
// 此时还没有父子关系
```

#### 步骤 3: `pos.x`
```javascript
// 在 Node.prototype.x getter 中
const arrayElementNode = new ArrayElementNode(positionNode, 'x');
// 父子关系建立：
// ArrayElementNode.node = positionNode (子节点)
```

#### 步骤 4: `.mul(10.0)`
```javascript
// 在 nodeElement 函数中
const operatorNode = new OperatorNode('*', arrayElementNode, 10.0);
// 父子关系建立：
// OperatorNode.aNode = arrayElementNode (子节点)
// OperatorNode.bNode = 10.0 (子节点)
```

#### 步骤 5: `.sin()`
```javascript
// 在 MathNode 构造函数中
const mathNode = new MathNode('sin', operatorNode);
// 父子关系建立：
// MathNode.aNode = operatorNode (子节点)
```

### 最终的父子关系图：

```
MathNode (sin)                    // 最终输出
└── aNode: OperatorNode (mul)     // 父节点
    ├── aNode: ArrayElementNode   // 子节点
    │   ├── node: PositionNode    // 子节点
    │   └── indexNode: ConstNode  // 子节点
    └── bNode: ConstNode (10.0)   // 子节点

独立节点（未在最终路径中使用）：
└── UniformNode (time)           // 没有父节点引用
```

---

## 6. 各种节点类型的父子关系模式

### 6.1 二元运算节点 (OperatorNode)
```javascript
class OperatorNode extends TempNode {
    constructor(op, aNode, bNode) {
        this.aNode = aNode;  // 左操作数
        this.bNode = bNode;  // 右操作数
    }

    _getChildren() {
        return [
            { property: 'aNode', childNode: this.aNode },
            { property: 'bNode', childNode: this.bNode }
        ];
    }
}
```

### 6.2 函数调用节点 (MathNode)
```javascript
class MathNode extends TempNode {
    constructor(method, aNode, bNode, cNode) {
        this.method = method;
        this.aNode = aNode;  // 第一个参数
        this.bNode = bNode;  // 第二个参数（可选）
        this.cNode = cNode;  // 第三个参数（可选）
    }
}
```

### 6.3 数组访问节点 (ArrayElementNode)
```javascript
class ArrayElementNode extends Node {
    constructor(node, indexNode) {
        this.node = node;       // 数组节点
        this.indexNode = indexNode;  // 索引节点
    }
}
```

### 6.4 向量构造节点 (JoinNode)
```javascript
class JoinNode extends Node {
    constructor(nodeType, nodes) {
        this.nodeType = nodeType;
        this.nodes = nodes;  // 包含多个子节点的数组
    }

    _getChildren() {
        const children = [];
        for (let i = 0; i < this.nodes.length; i++) {
            if (this.nodes[i] && this.nodes[i].isNode) {
                children.push({
                    property: 'nodes',
                    index: i,
                    childNode: this.nodes[i]
                });
            }
        }
        return children;
    }
}
```

### 6.5 条件节点 (ConditionalNode)
```javascript
class ConditionalNode extends Node {
    constructor(condNode, ifNode, elseNode) {
        this.condNode = condNode;  // 条件节点
        this.ifNode = ifNode;      // 条件为真时的节点
        this.elseNode = elseNode;  // 条件为假时的节点
    }
}
```

---

## 7. 特殊情况处理

### 7.1 循环引用检测
```javascript
_getChildren(ignores = new Set()) {
    // 避免循环引用
    ignores.add(this);

    // 遍历子节点
    for (const { childNode } of this._getChildren(ignores)) {
        // 递归处理...
    }
}
```

### 7.2 条件父子关系
```javascript
// 有些节点只在特定条件下才建立父子关系
if (childNode.parents === true) {
    const childProperties = builder.getNodeProperties(childNode);
    childProperties.parents = childProperties.parents || [];
    childProperties.parents.push(this);
}
```

### 7.3 动态父子关系
```javascript
// 在 setup 阶段动态添加子节点
setup(builder) {
    const nodeProperties = builder.getNodeProperties(this);
    let index = 0;

    for (const childNode of this.getChildren()) {
        nodeProperties['node' + index++] = childNode;
    }
}
```

---

## 8. 父子关系的实际应用

### 8.1 依赖遍历
```javascript
// 从父节点遍历所有子节点
traverse(callback) {
    callback(this);

    for (const childNode of this.getChildren()) {
        childNode.traverse(callback);
    }
}
```

### 8.2 生命周期管理
```javascript
// 父节点被销毁时，销毁所有子节点
dispose() {
    for (const childNode of this.getChildren()) {
        childNode.dispose();
    }
    this.dispatchEvent({ type: 'dispose' });
}
```

### 8.3 缓存键生成
```javascript
// 基于子节点生成缓存键
getCacheKey() {
    const values = [];
    for (const { childNode } of this._getChildren()) {
        values.push(childNode.getCacheKey());
    }
    return hash(values);
}
```

---

## 9. 总结

父子关系建立的关键要点：

### 9.1 建立方式
- **存储关系**：子节点作为父节点的属性存储
- **引用关系**：父节点持有子节点的引用
- **构造关系**：通过构造函数参数建立

### 9.2 发现机制
- **反射式**：通过遍历对象属性发现子节点
- **约定式**：以 `isNode` 标识节点对象
- **缓存式**：避免重复发现相同关系

### 9.3 建立的时机
- **编译时**：节点对象创建时建立存储关系
- **setup 阶段**：建立双向引用关系
- **analyze 阶段**：验证和优化关系

### 9.4 设计优势
- **自动化**：无需手动设置父子关系
- **灵活性**：支持各种节点类型和关系模式
- **效率性**：通过缓存和优化避免重复工作

这就是 three.js 节点系统中父子关系的完整建立机制！关键在于理解：**父子关系是通过对象属性存储和构造函数参数自然形成的，而不是显式设置的**。这种设计使得节点系统既灵活又高效。
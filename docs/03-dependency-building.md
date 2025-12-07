# Three.js 节点系统依赖构建分析详解

## 概述

依赖构建是 Three.js TSL 节点系统的核心机制，负责分析节点间的依赖关系、推断类型、优化计算，并最终生成可执行的着色器代码。这个过程分为三个主要阶段：setup、analyze、generate。

## 依赖构建的触发机制

### 触发入口点
依赖构建从材质被使用时自动触发：

```javascript
// 用户代码
material.colorNode = myComplexNode;  // 设置节点
renderer.render(scene, camera);     // 触发构建
```

### 构建启动流程
```javascript
// 在 NodeBuilder.build() 中
for ( const buildStage of defaultBuildStages ) {
    this.setBuildStage( buildStage );  // setup -> analyze -> generate

    // 处理顶点着色器节点
    if ( this.context.vertex && this.context.vertex.isNode ) {
        this.flowNodeFromShaderStage( 'vertex', this.context.vertex );
    }

    // 处理各个着色器阶段的节点
    for ( const shaderStage of shaderStages ) {
        this.setShaderStage( shaderStage );

        const flowNodes = this.flowNodes[ shaderStage ];
        for ( const node of flowNodes ) {
            if ( buildStage === 'generate' ) {
                this.flowNode( node );
            } else {
                node.build( this );  // 关键：触发节点构建
            }
        }
    }
}
```

## 三个构建阶段详解

### 阶段 1: Setup - 节点设置和初始化

#### 目的
- 创建新的节点对象
- 建立节点间的连接关系
- 初始化节点属性
- 设置输出节点引用

#### 执行过程
```javascript
// 在 Node.setup() 中
setup( builder ) {
    const nodeProperties = builder.getNodeProperties( this );

    // 遍历所有子节点
    for ( const childNode of this.getChildren() ) {
        nodeProperties[ 'node' + index ] = childNode;

        // 建立父子关系
        if ( childNode.parents === true ) {
            const childProperties = builder.getNodeProperties( childNode );
            childProperties.parents = childProperties.parents || [];
            childProperties.parents.push( this );
        }

        // 递归构建子节点
        childNode.build( builder );
    }

    return nodeProperties.outputNode || null;
}
```

#### 具体操作
1. **节点收集**：收集所有子节点
2. **关系建立**：建立父子节点的双向引用
3. **属性初始化**：设置节点的初始属性
4. **输出确定**：确定节点的输出节点

### 阶段 2: Analyze - 依赖分析和类型推断

#### 目的
- 分析节点间的依赖关系
- 进行类型推断
- 计算节点使用次数
- 优化节点图结构

#### 核心分析方法
```javascript
analyze( builder, output = null ) {
    // Step 1: 使用计数
    const usageCount = builder.increaseUsage( this );

    // Step 2: 记录父子关系
    if ( this.parents === true ) {
        const nodeData = builder.getDataFromNode( this, 'any' );
        nodeData.stages = nodeData.stages || {};
        nodeData.stages[ builder.shaderStage ] = nodeData.stages[ builder.shaderStage ] || [];
        nodeData.stages[ builder.shaderStage ].push( output );
    }

    // Step 3: 递归分析子节点（关键！）
    if ( usageCount === 1 ) {  // 只在第一次使用时递归
        const nodeProperties = builder.getNodeProperties( this );

        for ( const childNode of Object.values( nodeProperties ) ) {
            if ( childNode && childNode.isNode === true ) {
                childNode.build( builder, this );  // 递归调用子节点
            }
        }
    }
}
```

#### 类型推断机制
```javascript
getNodeType( builder ) {
    const nodeProperties = builder.getNodeProperties( this );

    // 如果有输出节点，使用输出节点的类型
    if ( nodeProperties.outputNode ) {
        return nodeProperties.outputNode.getNodeType( builder );
    }

    // 否则使用节点自身的类型
    return this.nodeType;
}
```

#### 使用计数优化
```javascript
// NodeBuilder 中的使用计数
increaseUsage( node ) {
    const nodeData = this.getDataFromNode( node );
    nodeData.usage = ( nodeData.usage || 0 ) + 1;
    return nodeData.usage;
}
```

### 阶段 3: Generate - 着色器代码生成

#### 目的
- 将节点图转换为着色器代码
- 处理类型转换
- 优化生成的代码
- 处理跨平台兼容性

#### 代码生成过程
```javascript
generate( builder, output ) {
    const { outputNode } = builder.getNodeProperties( this );

    if ( outputNode && outputNode.isNode === true ) {
        return outputNode.build( builder, output );
    }
}
```

## 节点遍历和依赖收集算法

### 核心构建方法
```javascript
build( builder, output = null ) {
    // Step 1: 共享节点优化
    const refNode = this.getShared( builder );
    if ( this !== refNode ) {
        return refNode.build( builder, output );  // 使用缓存
    }

    // Step 2: 处理前置节点
    if ( this._beforeNodes !== null ) {
        for ( const beforeNode of this._beforeNodes ) {
            beforeNode.build( builder, output );
        }
    }

    // Step 3: 根据构建阶段执行相应操作
    const buildStage = builder.getBuildStage();

    if ( buildStage === 'setup' ) {
        this.setup( builder );
    } else if ( buildStage === 'analyze' ) {
        this.analyze( builder, output );
    } else if ( buildStage === 'generate' ) {
        result = this.generate( builder, output );
    }

    return result;
}
```

### 子节点收集机制
```javascript
// 在 Node.js 中
_getChildren( ignores = null ) {
    const children = [];

    // 收集各种类型的子节点
    if ( this.aNode && !ignores?.has( 'aNode' ) ) {
        children.push( { property: 'aNode', childNode: this.aNode } );
    }
    if ( this.bNode && !ignores?.has( 'bNode' ) ) {
        children.push( { property: 'bNode', childNode: this.bNode } );
    }
    // ... 其他类型的子节点

    return children;
}
```

### 生成器版本的遍历
```javascript
* getChildren() {
    for ( const { childNode } of this._getChildren() ) {
        yield childNode;
    }
}
```

## 缓存和优化机制

### 节点共享机制
```javascript
getShared( builder ) {
    const hash = this.getHash( builder );  // 生成节点哈希
    const nodeFromHash = builder.getNodeFromHash( hash );

    return nodeFromHash || this;  // 返回已存在的节点或自身
}
```

### 哈希生成算法
```javascript
getCacheKey( force = false, ignores = null ) {
    if ( this._cacheKey === null || force || this._cacheKeyVersion !== this.version ) {
        const values = [];

        // 收集所有子节点的缓存键
        for ( const { property, childNode } of this._getChildren( ignores ) ) {
            values.push(
                hashString( property.slice( 0, - 4 ) ),
                childNode.getCacheKey( force, ignores )
            );
        }

        // 生成组合哈希
        this._cacheKey = hash( hashArray( values ), this.customCacheKey() );
        this._cacheKeyVersion = this.version;
    }

    return this._cacheKey;
}
```

### 使用计数优化
```javascript
// 在分析阶段使用
analyze( builder, output = null ) {
    const usageCount = builder.increaseUsage( this );

    if ( usageCount === 1 ) {
        // 只在第一次使用时递归分析子节点
        // 这避免了重复分析同一个节点
        for ( const childNode of Object.values( nodeProperties ) ) {
            if ( childNode && childNode.isNode === true ) {
                childNode.build( builder, this );
            }
        }
    }
}
```

### 缓存数据结构
```javascript
class NodeCache {
    constructor( parent = null ) {
        // WeakMap 避免内存泄漏
        this.nodesData = new WeakMap();
        this.parent = parent;  // 支持分层缓存
    }

    getData( node ) {
        let data = this.nodesData.get( node );
        if ( data === undefined && this.parent !== null ) {
            data = this.parent.getData( node );  // 向上查找
        }
        return data;
    }
}
```

## 依赖图构建过程示例

### 示例代码
```javascript
const colorShift = Fn(() => {
    const time = uniform(0);                    // UniformNode
    const pos = positionLocal;                  // PositionNode
    const wave = pos.x.mul(10.0).sin();         // OperatorNode -> MathNode
    const result = vec3(wave, 0, 0);            // JoinNode
    return result;                              // 返回节点
})();
```

### 依赖图构建过程
```javascript
// 1. 从 colorShift 开始构建
colorShift.build( builder, 'analyze' );

// 2. colorShift.setup() 调用，识别返回的节点
// setup() 返回 result 节点

// 3. result (JoinNode) 被构建
result.build( builder, 'analyze' );
// -> result 的子节点：wave, 0, 0

// 4. wave (OperatorNode) 被构建
wave.build( builder, 'analyze' );
// -> wave 的子节点：pos.x.mul(10.0), sin()

// 5. pos.x.mul(10.0) (OperatorNode) 被构建
build( builder, 'analyze' );
// -> 子节点：pos.x, 10.0

// 6. pos.x (MemberNode) 被构建
build( builder, 'analyze' );
// -> 子节点：pos

// 7. pos (PositionNode) 被构建
// 基础节点，没有子节点

// 8. 回溯构建 sin() (MathNode)
build( builder, 'analyze' );
// -> 子节点：pos.x.mul(10.0) (已构建，跳过)
```

### 最终依赖图结构
```
colorShift (FnNode)
    └── result (JoinNode)
        ├── wave (OperatorNode)
        │   ├── left: pos.x.mul(10.0) (OperatorNode)
        │   │   ├── left: pos.x (MemberNode)
        │   │   │   └── pos (PositionNode)
        │   │   └── right: 10.0 (ConstNode)
        │   └── right: sin() (MathNode)
        │       └── input: pos.x.mul(10.0) (已存在)
        ├── 0 (ConstNode)
        └── 0 (ConstNode)

外部引用：
└── time (UniformNode) - 会被收集但未使用
```

## 类型推断过程

### 基础类型推断
```javascript
// 1. 基础类型
pos (PositionNode) -> vec3
10.0 (ConstNode) -> float
0 (ConstNode) -> float

// 2. 运算类型推断
pos.x -> float (从 vec3 提取 x 分量)
pos.x.mul(10.0) -> float (float * float)
sin(pos.x.mul(10.0)) -> float (sin 函数返回 float)
vec3(wave, 0, 0) -> vec3 (vec3 构造函数)

// 3. 最终类型
colorShift 返回 vec3
```

### 类型兼容性检查
```javascript
// 在节点构建过程中，类型推断是这样工作的：

// 运算类型推断
getNodeType( builder ) {
    const aType = this.aNode.getNodeType( builder );
    const bType = this.bNode.getNodeType( builder );

    // 根据操作类型推断结果类型
    if ( this.op === 'add' ) {
        return getHigherPrecisionType( aType, bType );
    }
    // ... 其他操作类型
}
```

## 关键优化策略

### 1. 共享节点优化
```javascript
// 相同的 uniform 只创建一次
const time1 = uniform(0);
const time2 = uniform(0);  // 实际上是同一个对象
```

### 2. 延迟计算
```javascript
// 节点只在真正需要时才被构建
if ( usageCount === 1 ) {
    // 只有第一次使用时才递归构建子节点
}
```

### 3. 阶段分离
```javascript
// setup -> analyze -> generate
// 每个阶段都有明确的职责，避免重复工作
```

### 4. 循环引用检测
```javascript
// 避免循环引用导致无限递归
ignores.add( this );
for ( const { property, childNode } of this._getChildren( ignores ) ) {
    // 递归处理子节点
}
```

## 总结

Three.js 的依赖构建分析机制是一个高度优化的系统，它确保了：

1. **完整性**：所有必要的节点都被包含在最终生成的代码中
2. **效率性**：通过共享和缓存避免重复工作
3. **正确性**：通过类型推断和验证确保生成的代码正确
4. **优化性**：通过使用计数和智能缓存减少资源消耗

这个机制是 TSL 系统能够高效地将高级 JavaScript 代码转换为高性能着色器的关键所在。
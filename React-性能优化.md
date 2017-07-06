react 在性能上：
1、避免了强制同步重排(通过 state 状态来描述 dom 样式，从而无需直接读取 dom 节点的样式属性)
someNode.style.left = parseInt(someNode.style.left) + 10 + "px";  
=>
this.setState({left: this.state.left + 10}).

### 避免误导
1、chrome 的开发者工具 element tab 是会影响页面性能的，在调试性能时，应该避免停留在 Element tab；
2、dev 打包会输出一些用于 debug 的 warning 和属性类型检查等，会损耗性能，在调试性能时，应该使用 production 打包；
准确的度量性能指标是开始性能优化的前提。

### shallowEqual
1. 用于比较两个对象的 key, value 是否"匹配"。
2. 如果 A, B 是同一个对象的引用，那么一定返回 true
3. 如果 A, B 不是同一个对象的引用，那么比较 A, B 的 key 数量是否相等，否则返回 false
4. 如果 A, B 不是同一个对象的引用且 A,B key 数量相同且 A 中的key都满足 Object.prototype.hasOwnProperty(B, key)且对应的 value "匹配"
5. "匹配"的意思是 x===y || (x!==x && y!==y)
> https://github.com/facebook/fbjs/blob/master/packages/fbjs/src/core/shallowEqual.js


使用 shallowEqual 有一个前提：组件的 state 和 props 必须是不可变的对象。即 shallowEqual(this.state, nextState) 和 shallowEqual( this.props, nextProps )，中的前后两个参数中的 “属性值” 应该满足**不可变**。

### 纯函数和不可变数据
JS 实现不可变数据一般都是浅拷贝（即一层拷贝），依然无法解决对象嵌套的情况，而深拷贝有存在性能问题。
JS 实现不可变数据的终极解决方案：immutable.js 实现即解决方案。
不可变数据是由纯函数来生产的，因此要实现不可变数据首先要实现纯函数。
MORE: immutable.js 实现原理
> https://segmentfault.com/a/1190000008780076

### 函数的 bind 方法和属性中的匿名函数的问题
render() {
  return <Item onClick={()=>{...}} />
}
因为每次都生成一个新的 onClick 函数，因此 Item 总会被重新渲染，无论如何检查属性是否有变化。


如果有一些属性的计算非常耗时，可以尝试缓存属性计算结果。
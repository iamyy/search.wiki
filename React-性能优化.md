react 在性能上：
1、避免了强制同步重排(通过 state 状态来描述 dom 样式，从而无需直接读取 dom 节点的样式属性)
someNode.style.left = parseInt(someNode.style.left) + 10 + "px";  
=>
this.setState({left: this.state.left + 10}).

避免一些误导：
1、chrome 的开发者工具 element tab 是会影响页面性能的，在调试性能时，应该避免停留在 Element tab；
2、dev 打包会输出一些用于 debug 的 warning 和属性类型检查等，会损耗性能，在调试性能时，应该使用 production 打包；

准确的度量性能指标是开始性能优化的前提。

shallowEqual:
1. 用于比较两个对象的 key, value 是否"匹配"。
2. 如果 A, B 是同一个对象的引用，那么一定返回 true
3. 如果 A, B 不是同一个对象的引用，那么比较 A, B 的 key 数量是否相等，否则返回 false
4. 如果 A, B 不是同一个对象的引用且 A,B key 数量相同且 A 中的key都满足 Object.prototype.hasOwnProperty(B, key)且对应的 value "匹配"
5. "匹配"的意思是 x===y || (x!==x && y!==y)


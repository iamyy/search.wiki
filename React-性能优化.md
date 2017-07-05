react 在性能上：
1、避免了强制同步重排(通过 state 状态来描述 dom 样式，从而无需直接读取 dom 节点的样式属性)
someNode.style.left = parseInt(someNode.style.left) + 10 + "px";  
=>
this.setState({left: this.state.left + 10}).

避免一些误导：
1、chrome 的开发者工具 element tab 是会影响页面性能的，在调试性能时，应该避免停留在 Element tab；
2、dev 打包会输出一些用于 debug 的 warning 和属性类型检查等，会损耗性能，在调试性能时，应该使用 production 打包；

准确的度量性能指标是开始性能优化的前提
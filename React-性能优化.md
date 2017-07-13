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


### 使用 shouldComponentUpdate 优化的实践方案
> https://medium.com/@esamatti/react-js-pure-render-performance-anti-pattern-fb88c101332f

一个宗旨：要在 shouldComponentUpdate 中正确+高效的知道是否需要 re-render。
有时，正确和高效是两个相互制约的条件：

1. 如果要保证没当且仅当在必要的时候才render，即“绝对的正确”，那么就需要不可变数据配合深度比较。开发、计算成本高。

2. 如果降级一下，容忍有一些多余的 render，但必须结果”正确“，即渲染结果跟数据匹配。那么就需要不可变数据配合 shallowEqual。成本相对较低。但项目实现 immutable 依然是要付出成本的。

3. 再降级，对于天然实现了不可变数据的组件，即组件属性都是不可变值时，大胆的使用 shallowEqual 即可（也即直接继承 PureComponent） 。对于属性值存在可变值时，建议对该组件有针对性的实现 shouldComponentUpdate 的判断。比如，如果一个属性值是数组（可变值），那么在一些业务场景中，是否数组长度不变，就认为是没有变化？再比如属性值是一个复杂对象，是否对象的 id 没有变化就认为组件不用更新？但这会导致 shouldComponentUpdate 代码逻辑复杂。或者是否可以将对象属性映射为一个不可变类型的数据，比如字符串。
> https://medium.com/@alexandereardon/performance-optimisations-for-react-applications-b453c597b191

4. 在使用 shallowEqual 时，要注意的是，对于可变值属性，一味的将其变成不可变，只能导致组件必会被重新渲染。因此，可变值需要在"真的有变化时"，成为一个新值（新的对象实例）。只有这样这样对 shallowEqual 的判断是最友好和最优化的。(使用 reselect 库)

5. shouldComponentUpdate 也是容易引入bug的地方。而且也要考虑本身的性能问题。
> http://jamesknelson.com/should-i-use-shouldcomponentupdate/

### List 型组件优化策略
1、避免一两个子组件更新而导致整个 List 容器组件更新。即应该让子组件自行响应 store 变化，并避免数组对象更新。
2、每个子元素要合理利用 shouldComponentUpdate 优化。
3、数组长度和顺序没变化时，可以不更新父容器组件（即无需变动 render 里的 item 组件的个数和顺序），与 1 思路一致。
4、数组元素如果是对象（可变），那么为了 shallowEqual 友好，应该在变动时，生成一个新的对象。否则，shallowEqual 总返回 true => shouldComponentUpdate 返回 false => 本该更新的页面没能更新成功。


### 与 Redux 结合
mapStateToProps 中如果出现类似：
``` javascript
const oddItems = []; 
oddItems = items.map(( item )=>{
  return item % 2 !== 0;
});
return {
  oddItems,
}
```
oddItems 每次都是一个全新的数组对象。如果仅使用 shallowEqual，则无论如何都会导致 re-render。因此，可以将 oddItems 的计算结果记录下来，下次返回同一个结果的引用即可。

### 使用 jsProfiler 调试
> http://jamesknelson.com/should-i-use-shouldcomponentupdate/


### Redux
主要操作点：
1. 在中间件中处理 action
2. 在 action 被 dispatch 之后，通知订阅者
3. 根据新的 state 更新 UI
只要情况足够复杂，任何一点都可能成为性能瓶颈。

#### 使用 reselect
即针对操作点 3 进行优化。提高 mapStateToProps 方法的执行效率。
将 props 的计算拆分，独立到单独的文件中，将 state 的计算对组件透明，有利于 state 的重构和测试。
> http://blog.rangle.io/react-and-redux-performance-with-reselect/
> https://github.com/neilff/react-redux-performance
> http://randycoulman.com/blog/2016/09/13/encapsulating-the-redux-state-tree/

**组件化方面**

1.模块化：从代码的角度来分析；把一些可复用的代码，抽离为简单的模块，便与项目的维护和开发；

2.从UI界面的角度来分析；把一些可复用的UI元素，抽离为单独的组件。

**DOM和虚拟DOM的区别**：

    DOM：浏览器中，提供的概念；用JS对象，表示页面上的元素，并提供了操作元素的API.

    虚拟DOM：用JS对象的形式，来模拟页面上DOM嵌套关系。（虚拟DOM是以JS对象的形式存在的）

    本质：用JS对象，来模拟DOM元素和嵌套关系。
  
    目的：实现页面元素的高效更新。

**react中使用JSX语法**

1.X表示XML，是JS的一套语法糖，类似的还有CoffeeScript, TypeScript,但最终都会被解析成JS。

2.JSX语法的本质，还是在运行的时候，被babel转换成了React.createElement的形式来执行的，在交给React去渲染。

3.语法糖（糖衣语法）：计算机语言中添加的某种语法，这种语法对语言的功能没有影响，更方便程序员对使用，增加程序对可读性，减少程序出错的几率。

**different算法**

  - tree diff:新旧两颗DOM树的，逐层对比的过程，就是Tree diff；当整个DOM树逐层对比完毕，则所有需要被更新的元素，必然能够找到；
  - component diff:在进行Tree diff的时候，每一层中，组件级别的对比，叫做Component diff;

    如果对比前后，组件的类型相同，则**暂时**认为此组件不需要被更新；

    如果对比前后，组建的类型不同，则需要移除旧组件，创建新组件，并追加到页面中；

  - element diff：在进行组件对比的时候，如果两个组件类型相同，则需要进行元素级别的对比；

**jsx中写注释**：推荐使用`｛/*这是注释*/｝`

**jsx中给元素天健class类名**：用className代替class，htmlFor代替label的for属性

在jsx创建DOM的时候，所有的节点，必须有唯一的根节点包裹

**React中创建组件的方式**

1. 使用构造函数创建组件，如果需要接收外界传递的数据，需要在构造函数参数列表中使用`props`来接收；
   必须要向外return一个合法的JSX创建的虚拟DOM。
   `function Hello(props) {
    console.log(props);
    // 无论是React还是VUE，props都是只读属性，不能够被重新赋值
  return <h1>{props.name}</h1>;

};
const user = {
    name: 'zhangsan',
    age: 19,
    gender: 'nan'
}
ReactDOM.render(
    <Hello name={user.name} ></Hello>,
    document.getElementById('app')
)`

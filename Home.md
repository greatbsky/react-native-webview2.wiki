# react-native-webview2

[![reactnative Version](https://img.shields.io/badge/reactnative-V0.30.0%2B-brightgreen.svg)](http://facebook.github.io/react-native/versions.html)
[![NPM Version](https://img.shields.io/npm/v/react-native-webview2.svg?style=flat-square)](https://www.npmjs.com/package/react-native-webview2)
[![GitHub issues](https://img.shields.io/github/issues/greatbsky/react-native-webview2.svg)](https://github.com/greatbsky/react-native-webview2/issues)
[![GitHub stars](https://img.shields.io/github/stars/greatbsky/react-native-webview2.svg)](https://github.com/greatbsky/react-native-webview2/stargazers)
[![GitHub license](https://img.shields.io/badge/license-MIT-blue.svg)](https://raw.githubusercontent.com/greatbsky/react-native-webview2/master/LICENSE)
[![Twitter](https://img.shields.io/twitter/url/https/github.com/greatbsky/react-native-webview2.svg?style=social)](https://twitter.com/intent/tweet?text=Wow:&url=%5Bobject%20Object%5D)


本项目是`WebView` 或 `Web` 组件，支持Android、iOS, 支持`auto height`高度自适应及在html页面和RN组件之间`call js`相互调用js方法，very useful & easily!

  基于React-native原生的WebView组件纯js实现, 起名为`react-native-webview2` 或 `WebView` 或 `Web`.

  1. `react-native-webview2` 当你设置了属性 `source={uri:xxx}`时可以动态改变`WebView` 的高度(目前还不支持`source={html}`)，但若你设置了属性`style={height:xxx}`设置了高度就不能自适应了, 设置了高度后高度是固定的.
  2. `react-native-webview2` 也可以让你在html页面和reactnative之间相互调用js代码。要从rn组件调用html页面的js，你只需要在rn组件中调用`this.web.evalJs("js code...here")` ，若要调用react-native代码，你只需要在html页面中调用 `returnEval("rn code...here")`，同时你需要设置这个组件的属性`evalReturn={((r) => {eval(r)}).bind(this)}`.
  3. `react-native-webview2`支持所有其他原生React Native `WebView`的属性.

## 公告
因个人精力有限，希望对此项目有兴趣的童鞋参与项目编码，为便于协作欢迎加入QQ群：558136654 RN开源项目协作。


## `WebView`示例

`WebView`示例项目: https://github.com/greatbsky/react-native-webview2-demo

  ![](https://raw.githubusercontent.com/greatbsky/react-native-webview2-demo/master/WebView2App/image/demo.gif)

## `WebView` 使用方法
  1. 执行 `npm install react-native-webview2 --save`
  2. 编写代码:
  ```
  import Web from 'react-native-webview2';

  <Web
    ref={(c) => {this.web = c}}
    evalReturn={((r) => {eval(r)}).bind(this)}
    source={{uri: 'xxx'}}
    style={[styles.web, {minHeight: 300}]}
    ...other props
    />
  ```
  3. 完整示例代码: https://github.com/greatbsky/react-native-webview2-demo/blob/master/WebView2App/app.js


## `WebView` 配置

**新增的属性**
  * **`evalJs`**: 从react-native调用html页面里的js的方法. 例如: ``` this.web.evalJs('var t = document.title; alert(t)'); ```
  * **`evalReturn`**: 若你需要从html页面调用react-native的方法，这个属性是需要的. 固定写法：`evalReturn={((r) => {eval(r)}).bind(this)}`.
  * **`go`**: 打开一个新的url. 例如: ``` this.web.go('http://xxxxxx'); ```

**其他**
  * **`returnEval`**: 在html页面的一个function，从html页面调用react-native的方法时调用的js方法, 例如：```returnEval('this.setText("from html page...")')```

## Licensed
  MIT License

## 关于
  欢迎各位童鞋提Bug及需求~~~

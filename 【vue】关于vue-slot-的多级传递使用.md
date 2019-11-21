# 关于vue slot 的多级传递使用
但是在实际的使用过程中，常常会出现外部组件内容需要多级嵌套传递到目标组件，那么slot可以如何实现呢？
现在假设有A，B，C三个组件，层级关系为A>B>C(爷爷，父亲，儿子)

这个是中间层（父亲组件）写法，其他两层直接使用即可

**在组件solt 上继续 写上 solt  ，即可让替代组件的控件，具备 solt 属性！**
```js
<template>
  <van-field
    ref="fieldRef"
    :error="error"
    v-bind="$attrs"
    v-on="$listeners"
    @input="input"
    @click-right-icon="rightIconClick"
  >
    <slot slot="right-icon" name="right-icon" />
    <slot slot="left-icon" name="left-icon" />
    <slot slot="button" name="button" />
  </van-field>
</template>
```
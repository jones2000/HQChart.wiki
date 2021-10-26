# SetOption
HQChart初始化实例完成以后， 我们就可以通过SetOption配置显示内容， 如果分时图/K线图等等
```js
var chart=HQChart.Chart.JSChart.Init(this.$refs.kline);
var option=DefaultData.GetMinuteOption(); //配置一个分时图
chart.SetOption(option);
this.Chart=chart;
```
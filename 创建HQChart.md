# 引入HQChart插件

## vue版本
```javascript
import HQChart from 'hqchart'
import 'hqchart/src/jscommon/umychart.resource/css/tools.css'  //一些内置的设置对话框配置
import 'hqchart/src/jscommon/umychart.resource/font/iconfont.css' //内置的svg图标
```

## 小程序
需要下载HQChart插件文件导入到小程序里面。
[https://github.com/jones2000/HQChart/tree/master/wechathqchart](https://github.com/jones2000/HQChart/tree/master/wechathqchart)
```javascript
import { JSCommon } from "./jscommon/umychart.wechat.3.0.js";
import { JSCommonHQStyle } from "./jscommon/umychart.style.wechat.js"; //内置配色风格
```

## uniapp
uniapp分h5版本和app版本，需要根据不同的版本引入不同的文件
```javascript
// #ifdef H5	
import HQChart from '@/uni_modules/jones-hqchart2/js_sdk/umychart.uniapp.h5.js'
// #endif

// #ifndef H5
import {JSCommon} from '@/uni_modules/jones-hqchart2/js_sdk/umychart.wechat.3.0.js'
import {JSCommonHQStyle} from '@/uni_modules/jones-hqchart2/js_sdk/umychart.style.wechat.js'
import {JSConsole} from '@/uni_modules/jones-hqchart2/js_sdk/umychart.console.wechat.js'
import {JSCommonComplier} from "@/uni_modules/jones-hqchart2/js_sdk/umychart.complier.wechat.js"
import { } from "@/uni_modules/jones-hqchart2/js_sdk/umychart.explainer.wechat.js"
```
## js版本
```javascript
<script src="content/js/jquery.min.js"></script>
<script src="content/js/webfont.js"></script>
<script src='./jscommon/umychart.console.js'></script>     <!-- 日志输出 -->
<script src="./jscommon/umychart.network.js"></script>     <!-- 网络请求分装 -->
<script src="./jscommon/umychart.js"></script>             <!-- K线图形 -->
<script src="./jscommon/umychart.complier.js"></script>    <!-- 麦语言解析执行器 -->
<script src="./jscommon/umychart.index.data.js"></script>  <!-- 基础指标库 -->
<script src="./jscommon/umychart.style.js"></script>       <!-- 白色风格和黑色风格配置信息 -->
```

# 初始化HQChart
创建一个k线图的div,初始化的时候把这个div绑定上去。小程序或uniapp是使用canvas元素
## vue
```javascript

<div class='hqchart' id='hqchart_minute' ref='kline'></div>
.......

var chart=HQChart.Chart.JSChart.Init(this.$refs.kline);
```

## 小程序(canvas 2D)
```javascript
<canvas 
    type="2d"
    id="hqchart_kline"  
    style="width:{{Width}}px; height:{{Height}}px;"
    bindtouchstart='KLineTouchStart' 
    bindtouchmove='KLineTouchMove' 
    bindtouchend='KLineTouchEnd' ></canvas>

........
CreateMinuteChart()
{
   console.log('[App::CreateMinuteChart]');

   var self = this
   wx.createSelectorQuery()
      .select('#hqchart_minute')
      .fields({
      node: true,
      size: true,
      })
      .exec(function(res)
      {
         self.data.CanvasNode= res[0];
         var element = new JSCommon.JSCanvasElement();
         element.ID = 'hqchart_minute';
         element.CanvasNode =self.data.CanvasNode;
         element.Height = self.data.Height ;   //高度宽度需要手动绑定!! 微信没有元素类
         element.Width = self.data.Width ;
        
         self.MinuteChart = JSCommon.JSChart.Init(element); //把画布绑定到行情模块中
         ......      
         });
},
```
## js
```javascript
<div id="kline" style="width: 900px;height:400px;position: relative;"></div>
......

var chart=JSChart.Init(document.getElementById('kline'));
```

# Type
图形类型 这里填'历史K线图'
# Windows
窗口指标设置, 数组, 每一组对应一个窗口指标
 ## Index
指标ID/指标名称
 ## Modify
是否显示修改指标参数菜单 (h5才有,建议在PC端页面使用）
 ## Change
是否显示切换指标菜单 (h5才有,建议在PC端页面使用)
 ## Lock
指标上锁配置(可选)
  ### IsLocked 
  是否上锁
  ### Callback
  点击锁区域的触发回调函数
  解锁例子：
  `
  function unlockIndex(data)
  {
     console.log('[unlockIndex]' , data);
     var chart=data.HQChart;
     chart.LockIndex({IndexName:data.Data.IndexName, IsLocked:false});
 }
 `
  ### BG
  锁区域的背景颜色
  ### TextColor
  锁区域文字颜色
  ### Text
  锁区域文字显示
  ### Font
  锁区域文字字体 支持iconfont
  ### Count
  锁右边几根K线
 ## API
 指标后台计算配置
  ### Name 
  指标ID/名字
  ### Script
  指标脚本(可选) , 如果是null,就根据指标名字查找系统指标
  ### Args
  指标参数（可选），如果是null, 就用默认参数
  ### Url
  后台指标计算api地址
# Symbol
股票代码
# IsAutoUpdate,       
是自动更新数据
# AutoUpdateFrequency
自动更新数据频率, 默认30s, 单位ms
# IsShowRightMenu
是否显示右键菜单 (h5才有,建议在PC端页面使用)
# CorssCursorInfo
十字光标设置
 ## Left
左边的十字光标文字输出位置 0=隐藏 1=显示在框架外 2=显示在框架内
 ## Right
右边的十字光标文字输出位置 0=隐藏 1=显示在框架外 2=显示在框架内
 ## Bottom 
底部十字光标日期位子输出位置 0=隐藏 1=显示在框架外
 ## IsShowCorss 
是否显示十字线
# KLine
k线配置
## DragMode
拖拽模式 0 禁止拖拽 1 数据拖拽 2 区间选择(h5才有）
## Right
复权 0 不复权 1 前复权 2 后复权
## Period
周期 0=日线 1=周线 2=月线 3=年线 4=1分钟 5=5分钟 6=15分钟 7=30分钟 8=60分钟 9=季线 10=分笔线
20001-30000 自定义分钟 40001-50000 自定义天数
## MaxReqeustDataCount
日线请求的最大个数 (天)
## MaxRequestMinuteDayCount
1分钟K线请求最大天数
## PageSize
初始一屏显示多少个K线数据
## Info
信息地雷 数组类型,可以放多个, 目前支持 ["互动易","大宗交易",'龙虎榜',"调研","业绩预告","公告"]  
## InfoPosition
信息地雷显示位置 0=显示在K线上 1=显示底部  
## IsShowTooltip
是否显示tooltip, 这个tooltio是数据在K线上显示tooltip是一个div， (h5才有,建议在PC端页面使用)
## DrawType 
K线类型 0=实心K线柱子  1=收盘价线 2=美国线 3=空心K线柱子
## FirstShowDate
首屏显示的起始日期   格式 yyyymmdd 20180401
# KLineTitle
标题设置
## IsShowName
是否显示股票名称
## IsShowSettingInfo
是否显示周期/复权
# Border
边框间距设置
## Left
左间距
## Right
右间距
## Bottom
底部间距
## Top
顶部间距
# Language
UI语言　英文 'EN' 中文:'CN'
# Frame 
指标窗口设置
## SplitCount
窗口Y轴刻度个数
## IsShowLeftText
是否显示左边的刻度
## IsShowRightText
是否显示右边刻度
## Height 
窗口高度比值
# Overlay
叠加股票 数组, 支持叠加多个股票
## Symbol
叠加股票代码
## DrawType 
叠加股票K线图 类型 0=实心K线柱子  1=收盘价线 2=美国线 3=空心K线柱子
# ExtendChart
扩张图形 数组类型 目前支持 
## Name
扩展图形名称 
'KLineTooltip' 内部tooltip, 通过画布画上去的
'画图工具' 画图工具
'筹码分布' { Name:'筹码分布', ShowType:1, IsShowX:true , ShowXCount:3, Width:250 }
# OverlayIndex
叠加指标 数组 可以叠加多个指标
## Index
指标名称/ID
## Windows
叠加到对应的窗口索引 0开始


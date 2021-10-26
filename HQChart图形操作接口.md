# 说明
所有这些操作(除了全局函数)必须在图形创建完成并且调用SetOption()以后.

# K线周期切换
```javascript
this.chart.ChangePeriod(周期值整型) 
   ```
周期 0=日线 1=周线 2=月线 3=年线 4=1分钟 5=5分钟 6=15分钟 7=30分钟 8=60分钟 9=季线 10=分笔线 11=120分钟 12=240分钟 20001-30000 自定义分钟 40001-50000 自定义天数 30001-32000 自定义秒

# 切换股票
```javascript
this.chart.ChangeSymbol(symbol)
   ```
**symbol** 字符串股票代码 ， 代码.市场后缀 如： 上海=sh 深证=sz

# 指标操作
## 切换指标
```javascript 
this.chart.ChangeIndex(windowIndex,indexName,option)
   ```
**windowIndex** 窗口索引 从0开始
**indexName** 指标唯一的ID
**option** 可选设置
{
		StringFormat: 标题数据格式, 
		FloatPrecision: 小数位数, 
		Args: 参数列表数组,
		IsShortTitle： 是否使用缩写标题
		TitleFont:标题字体
		 //使用API挂接指标数据
		API:{ Name:指标名字, Script:指标脚本可以为空, Args:参数可以为空, Url:指标执行地址 }
		Window:	//窗口属性设置
		{
			Modify：true/false,	//修改指标参数按钮
			Change:true/false,	//切换指标按钮
			Close:true/false,     //关闭指标窗口按钮
			Overlay:true/false  //叠加指标按钮
		}
 } 

## 增加一个窗口指标
```js
this.chart.AddIndexWindow(indexName, option);
```

**indexName** 指标名称

**option** 可选设置
{
		StringFormat: 标题数据格式, 
		FloatPrecision: 小数位数, 
		Args: 参数列表数组,
		IsShortTitle： 是否使用缩写标题
		TitleFont:标题字体
		 //使用API挂接指标数据
		API:{ Name:指标名字, Script:指标脚本可以为空, Args:参数可以为空, Url:指标执行地址 }
		Window:	//窗口属性设置
		{
			Modify：true/false,	//修改指标参数按钮
			Change:true/false,	//切换指标按钮
			Close:true/false,     //关闭指标窗口按钮
			Overlay:true/false  //叠加指标按钮
		},
		IsShowLeftText:
		IsShowRightText:
		TitleHeight:
		IsShowTitleArraw:
		IsShowIndexName:
		IsShowOverlayIndexName:
		IndexParamSpace:
		IsShowXLine:
		IsShowYLine:
		IsShowIndexTitle:
 } 

## 删除指标窗口

```js
this.chart.RemoveIndexWindow(id)
```
**id** 窗口索引id, 从0开始
**注意** K线图第1个窗口是无法删除的, 分时图前2个窗口时无法删除的

## 切换自定义指标
```js
this.chart.ChangeScriptIndex(windowIndex,indexData)
   ```
**windowIndex** 窗口索引 从0开始. 分时图只能从索引2开始， 前面2个图是固定无法修改
**indexData** 自定义指标 {Name：指标名字, Script：指标脚本, Args：指标参数（数组) }

## K线坐标切换
接口没有做， 直接去内部函数吧
```javascript
this.chart.JSChartContainer.ChangeCoordinateType(obj)
```
obj=
{ 
	Type:0=普通坐标  1=百分比坐标 (右边坐标刻度) 2=对数对标 3=等比坐标
	IsReverse: 是否反转坐标
}

## 设置指标窗口个数
```javascript 
this.chart.ChangeIndexWindowCount (count)
  ```
  **count** 窗口个数， 最多8个

## 五彩K线|交易指示 指标
这些指标都显示在主图窗口里
```javascript 
this.chart.ChangeInstructionIndex(indexName) 
  ```
  **indexName** 五彩K线或交易指示 ID
  
## 取消五彩K线|交易指示 指标
```javascript 
 this.chart.CancelInstructionIndex()
   ```
## 自定义五彩K线|交易指示 指标
```javascript 
this.chart.ChangeInstructionScriptIndex=function(indexData)
  ```
**indexData** 自定义指标 {Name：指标名字, Script：指标脚本, Args：指标参数（数组)， InstructionType： 指标类型 2=五彩K线 1=交易指示 }

## 信息地雷
目前支持 "互动易","大宗交易",'龙虎榜',"调研","业绩预告","公告"
### 例子1. 增加一个信息地雷
	 ```javascript 
	  this.chart.AddKLineInfo(infoName, bUpdate)
	  ```
	  **infoName** 信息地雷名字  ( "互动易","大宗交易",'龙虎榜',"调研","业绩预告","公告")
	  **bUpdate** 是否立即更新
###  例子2. 删除一个信息地雷
	 ```javascript 
	  this.chart.DeleteKLineInfo(infoName)
	  ```
	  **infoName** 删除信息地雷的名字
###  例子3.  删除所有信息地雷
	 ```javascript 
	 this.chart.ClearKLineInfo()
	  ```

# K线切换复权
```javascript 
this.chart.ChangeRight(right)
   ```
   **right** 复权 0=不复权 1=前复权 2=后复权

# 品种叠加
## 叠加股票
```javascript 
this.chart.OverlaySymbol(symbol)
   ```
**symbol** 需要叠加的股票代码字符串 h5支持多个股票叠加， app/小程序只支持叠加一个股票

## 删除所有叠加股票
```javascript 
this.chart.ClearOverlaySymbol()  \\取消叠加股票
  ```

## 删除一个叠加股票
```javascript
this.chart.DeleteOverlaySymbol(symbol); //删除一个叠加股票
```

# 移动当前屏K线数据到具体的某一天
```javascript 
this.chart.SetFirstShowDate(obj)
  ```
  **obj**  { Date:起始日期(必填), PageSize:一屏显示的数据个数(可选) }

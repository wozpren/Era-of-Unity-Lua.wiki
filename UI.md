UI由 Page 和 View 组成。
Page 是 unity UI 构建的 UI 预制体。使用 c# 管理
View 是 Lua 编写的文本 UI。

框架还支持 UIToolkit。

## UI
``` 
local ui = { Type = "UI", Name = "UI名称", Page = "FullPage"}
打开ui时所调用的  
function ui:Open()  
    UIManager:PageSort(self.Page)  
    self:Update()
end

--必须的 页面更新所使用的方法
function ui:Update()
--声明 stringbuilder 类型表
    local text = SB:New()

--将文本输出到对于页面上，不用页面有不同属性，具体可到wiki查看
UIManager.page[self.Page].text = text:ToStr()
end

--返回ui
return ui
```
UI基本属性，方法都写在模板上。
## UImanager
lua 使用该类管理UI

GetUI(name) 使用该方法获取ui。  
Navigation(name) 将当前页面保存到栈中，同时导航到该名称的ui。  
Back() 关闭当前页面，打开栈顶的页面，参数使用上次打开的相同参数。  
UIOnOpen() UI打开时调用，请勿手动调用  
UIOnClose() UI关闭时调用，请勿手动调用  
Update() 刷新当前页面  
PageSort(page) 将对应页面移动到最前端  
Call(view, method, ...) 调用对应页面的方法  

## FullPage
最简单的 page。 只由一个 text mesh pro 构成。  
page本身就等于 TextMeshProUGUI 类  

## GeneralPage
通用 page。 由page和menu构成  
page 可滑动 TextMeshProUGUI 类  
menu 不可滑动 TextMeshProUGUI 类  

## TrainPage
调教用的 page。 共有三个部分。  
Property 不可滑动 TextMeshProUGUI 类  
Koujiu 可滑动 TextMeshProUGUI 类  
Options 可滑动 TextMeshProUGUI 类  



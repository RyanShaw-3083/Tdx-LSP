<p align="center">
  <img width="256" height="256" alt="icon-colorful" src="https://github.com/user-attachments/assets/f823b08a-9b3f-4758-bddb-9322a963a9a8" />
</p>
<p>
  <h3 align="center"><strong>通达信公式编辑器辅助工具</strong></h3>
</p>
</br>

_Tdx 推荐使用 VSCode 或 JetBrains 编辑器，进行 TQ 策略开发。  
虽然……（算了不开心的不提_

## ~~安装部署~~

请先行安装好 VSCode 或 VSCodium 编辑器，再尝试加载本 VSCode / VSCodium 扩展插件。  
[如何安装VSCode插件？](http://juejin.cn/post/7065117573888606222)

1. ~~从 Visual Studio MarketPlace （无法）安装~~

2. 离线 - 从本地 VSIX 包安装  
   进入本项目 release 页面，下载最新版本 VSIX 包。

   在 VSCode(ium) 中：
   - 可通过 `Ctrl+Shift+P` ，并输入 `Install Extension from Location...` ，选择下载的 VSIX 包加载，安装即可完成！

## 功能预览
✅ Syntax 着色 / 动态系统颜色显示（DRAWLINE再也不用对着COLORCYAN满屏找线了！颜色直接在编辑器里显示）  
✅ Formattor 格式化 - 老哥们的公式实在难调，主要是格式化问题导致心烦意乱，自带编辑器也不说嵌入个TinyMCE什么的！  
✅ Completion 补全，我怎么知道要写什么函数用什么参数？！一个类TCL的脚本用着实在窝火。    
✅ Intelligence 智能提示  
✅ Verification 基本代码查验功能  
❓ TQAPI / 新接口覆盖（我觉得这很蛋疼但会做的，毕竟用着会方便些）  
❓ Adapter for TQ2Formula - 我说我码呢！（xdm这是个大坑，之前 C++ 混 Python 写 DLL，我已经被折磨坏了  

### 函数提示
<img width="490" height="383" alt="Function Intelligence" src="https://github.com/user-attachments/assets/46d9556d-ffc9-4fab-ac56-dc8ef2f6d295" />   

### 签名补全
<img width="548" height="348" alt="Signature Info" src="https://github.com/user-attachments/assets/09981486-78a5-494c-aa38-cc9f7e23f5e3" />

### 快捷手册
<div style="display: inline-block; width: 49%; vertical-align: top;">
    <img style="width: 40%; float: left;" 
         alt="SideBar Manual" 
         src="https://github.com/user-attachments/assets/0a412105-c5bb-41b1-81b3-923364a6d842" />
    <img width="40%" alt="API Details" src="https://github.com/user-attachments/assets/2f0b769b-53ba-4766-b621-6e97a40bce8f" /> 
</div>

### 错误检查/警告说明

#### 未来函数的特别提示
<img width="535" alt="Future Function Warning" src="https://github.com/user-attachments/assets/5dc5fdf4-b31f-46af-ba6a-f39d935ce7f2" />

#### 基本语法检查（不含各类`自定义对象查验`和`类型检查`，这个事情交给 TCalc 去做，LSP 又不是重写 TCalc！）  
<div style="display: inline-block; width: 49%; vertical-align: top;">
  <img  style="width: 40%; float: left;" height="307" alt="Warning Syntax" src="https://github.com/user-attachments/assets/6788abfa-4f71-4dca-ac55-b32393875e4a" />
  <img  style="width: 40%; float: left; "height="307" alt="Warning Syntax 2" src="https://github.com/user-attachments/assets/917a7feb-7bde-4436-a67d-6dd5ad0df0d8" />
</div>
  
  
---
    
_古法编程，所以这里只有图，需要这小东西可提issue交流，或发邮件发私信🫴索要，谢谢🙏_
  
（折腾软件并不能解决任何问题！💪所以我来折腾，老哥哥们专心好好赚钱就行了！
@55188 - 吕博兵

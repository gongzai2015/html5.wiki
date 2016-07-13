window.parent、window.opener、window.dialogArguments的区别：
window.parent是iframe页面调用父页面的方法，执行iframe中js方法：document.getElementById("iframeId").contentWindow.functionName();window.opener是window.open打开的子页面调用父页面对象；父窗口通过window.showModalDialog(url,para,feature)打开子窗口，子窗口通过window.dialogArguments获得父窗口。

### getReleaseInfo 函数
> getReleaseInfo 为一个开发者自定义函数
> 只需要为软件提供固定的Json字符串即可
> 其中的变量以及逻辑完全自定义
> Json数据只需要包含以下:**应用名称、应用版本、下载链接**

示例:
```Json
[
  {
    "version_number": "",
    "change_log": "",
    "assets": [
      {
        "name": "",
        "download_url": ""
      }
    ]
  }
]

```

详解:
```
[
  {
    "version_number": "应用版本",
    "change_log": "更新日志",
    "assets": [
      {
        /*
         * 应用名称后面可以跟随一个版本号
         * 示例:
         * [应用名称]应用版本
         */
        "name": "应用名称",
        "download_url": "下载链接"
      }
    ]
  }
]

```

我们可以尝试使用JavaScript生成一个可用的Json数据:

```JavaScript

/*
 *jsonstring(应用名称,应用版本,下载链接,更新日志)
 *上面传入的每一个值，都是根据你的定义
 *假如我们使用了JSUtils.selNByJsoupXpath函数
 *那么它返回的是一个数组
 *我们在代码中获取数组的数据同样需要改变
 *比如获取数组中的数据:version_array.get()
 *需要注意的是JSUtils.selNByJsoupXpath返回的是一个Java数组，与JavaScript数组有所不同
 *在JavaScript中，获取数组应该是:version_array[]
 *下面以我的数据为例，详细解释
 */

//function jsonstring(getDefaultName,version_array,url_array,change)
function jsonstring(App_name,version_array,url_array,change){
  var datas = [];
  for (var i = 0; i < version_array.size(); i++) {
    var data = {};
    var assets = [];
    var asset = {};
    asset["name"] = "[" + App_name + "]" + version_array.get(i);
    asset["download_url"] = "" + url_array.get(i);
    assets.push(asset);
    data["version_number"] = "" + version_array.get(i);
    data["change_log"] ="" + change.get(i);
    data["assets"] = assets;
    datas.push(data);
  }
  return JSON.stringify(datas);
}

```


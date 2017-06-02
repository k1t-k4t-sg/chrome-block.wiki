# ![alt text](https://raw.githubusercontent.com/stepanger/Chocolate/dev/icon/icon48.png)  Chocolate v0.3
Заблокировать в chrome сайт или конкретную страницу
[В интернет-магазине Chrome](https://chrome.google.com/webstore/detail/chocolate/bgiihcpdiafnnaajljnckpdifdfikmdf?hl=ru)

### v1.1
> Проверка на аргумент
> Возможность удалять страници из списка блокированных.
> Возможность заблокировать сайт или страницу
```js
    // blockPage.js
    function createURL(str){
        if(!str){
            return console.error("createURL(str) - undefined!");
        }
    }
    
    function addChromeURL(key, value){
        if(!key && !value){
            return console.error("addChromeURL - key:"+key+" value:"+value);
        }
    }
    
    myModel.blockPage = function(key, value, query){
        if(!query){
            return console.error("blockPage - передано query:"+query);
        }
    }
    myModel.blockPage = function(key, value, query){
        
        if(query === "url"){
            return addChromeURL(key, value);
        }
        
        if(query === "site"){
            return addChromeURL(key, createURL(value));
        }
    };
    
    function deletStorage(text){
        CHROMESTO.getStorage("block", function(page){
            var block = page;
            
            delete block[text+""];
            
            if ($.isEmptyObject(block)) {
                return CHROMESTO.clearStorage(function(){
                    return chrome.runtime.reload();
                })
            }
            
            CHROMESTO.setStorage({block: block}, function(){
                chrome.runtime.reload();
            });
        });
    }
```

### v1.0
> 1. Блокировка URL
```js
(function(){
   chrome.webRequest.onHeadersReceived.addListener(function(details){
        console.log(details);
        return {
            redirectUrl: "https://google.ru/"
        };
    },{
       types: ['main_frame'],
       urls: ["https://www.kill.ru/*"]
   },["blocking"])
}())
```
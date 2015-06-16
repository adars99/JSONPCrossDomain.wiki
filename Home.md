Option -1
----------------------------------------------------------------------------------------------------------------- 
var makeRequest = { 
   currentScript: null, 
   getJSON: function(url, data, callback) {
           requestStartTime = new Date().getTime();
           var src = url + (url.indexOf("?") + 1 ? "&" : "?");
           var head = document.getElementsByTagName("head")[0];
           var newScript = document.createElement("script");
           var params = [];
           var param_name = "";
 
           this.success = callback;
 
           data["callback"] = "makeRequest.success";
           for (param_name in data) {
               params.push(param_name + "=" + encodeURIComponent(data[param_name]));
           }
           src += params.join("&");
 
           newScript.type = "text/javascript";
           newScript.src = src;
 
           if (this.currentScript) head.removeChild(currentScript);
           head.appendChild(newScript);       
   },
 
   success: null
};


-----------------------------------------------------------------------------------------------------------------
Option -2 
-----------------------------------------------------------------------------------------------------------------
Utils.ajax = function (url) {
   var img = document.getElementById("imgReporting");
   if (!img) {
       img = document.createElement("img");
       img.src = url;
       img.height = "1";
       img.setAttribute("style", "visibility: hidden");
       document.getElementsByTagName("body")[0].appendChild(img);
   }
   else {
       img.setAttribute("src", url)
   }
};
 
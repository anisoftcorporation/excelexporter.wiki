Excel exporter module will be helpful if you wish to export any JSON or tabular data to excel. This module is one stop solution for Export to Excel feature for your node applications.
Below is the sample code on how to use it
   ```JS
var http=require('http');
var exporter = require('excelexporter');
var data=[{"prod_id":192,"prod_name":"ITEM1","cat":"Electronics"},{"prod_id":193,"prod_name":"ITEM2","cat":"Electronics"},{"prod_id":194,"prod_name":"ITEM3","cat":"Electronics"}]
var header={"prod_id":"PRODUCT ID","prod_name":"PRODUCT NAME","cat":"PRODUCT CATEGORY"}
//var header={"prod_id":"PRODUCT ID","cat":"PRODUCT CATEGORY"}

server = http.createServer(function(req,res){
exporter.throwExcel(header,data,res);
res.end();
});
server.listen(9999);
```
The main content that to be exported to Excel must be a JSON array. Here we have `'Data'`.
The variable `header` is aJSON string with key name and what will be the respective header titl in exported Excel.

If we don't want all the fields , modify the header as per your requirement as below will export only PRODUCT ID and CATEGORY.
```js
var header={"prod_id":"PRODUCT ID","cat":"PRODUCT CATEGORY"} 
```
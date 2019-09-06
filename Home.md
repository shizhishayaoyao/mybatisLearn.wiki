
h2. Resources {anchor:paths}

h3. Opend-compre-controller {anchor:opend-compre-controller_resource}
开放式综合统计报表管理


h4. 收费站车牌识别率报表 {anchor:recognitionrateusingget}
{noformat}
GET /report/o/comp/{apiType}/recognitionRate
{noformat}


h5. Parameters

||Type||Name||Description||Schema||
|*Path*|*apiType*\\ \\ _required_||接口请求类型：list表示列表接口，report表示报表接口||string|
|*Query*|*beginTime*\\ \\ _required_||开始时间;yyyy-mm-dd HH:mm:ss||string|
|*Query*|*endTime*\\ \\ _required_||结束时间;yyyy-mm-dd HH:mm:ss||string|
|*Query*|*format*\\ \\ _optional_||导出报表格式||string|
|*Query*|*laneID*\\ \\ _required_||车道号||string|
|*Query*|*printUser*\\ \\ _optional_||打印人||string|
|*Query*|*stationID*\\ \\ _required_||收费站编号||string|
|*Query*|*statisticalType*\\ \\ _required_||统计类型||string|
|*Query*|*titleName*\\ \\ _optional_||报表标题名称||string|
|*Query*|*url*\\ \\ _optional_||报表模板地址||string|


h5. Responses

||HTTP Code||Description||Schema||
|*200*||OK||< string, object > map|
|*401*||Unauthorized||No Content|
|*403*||Forbidden||No Content|
|*404*||Not Found||No Content|


h5. Consumes

* {noformat}application/json{noformat}


h5. Produces

* {noformat}*/*{noformat}


h4. 收费站车辆通行费征收情况评估（年、月、日） {anchor:tollbyvehtypeusingget}
{noformat}
GET /report/o/comp/{apiType}/trftollcollect
{noformat}


h5. Description
收费站车辆通行费征收情况评估


h5. Parameters

||Type||Name||Description||Schema||
|*Path*|*apiType*\\ \\ _required_||接口请求类型：list表示列表接口，report表示报表接口||string|
|*Query*|*format*\\ \\ _optional_||导出报表格式||string|
|*Query*|*printUser*\\ \\ _optional_||打印人||string|
|*Query*|*reportType*\\ \\ _required_||报表类型||string|
|*Query*|*stationID*\\ \\ _required_||收费站编号||string|
|*Query*|*statisticalDate*\\ \\ _required_||统计日期||string|
|*Query*|*titleName*\\ \\ _optional_||报表标题名称||string|
|*Query*|*url*\\ \\ _optional_||报表模板地址||string|


h5. Responses

||HTTP Code||Description||Schema||
|*200*||OK||< string, object > map|
|*401*||Unauthorized||No Content|
|*403*||Forbidden||No Content|
|*404*||Not Found||No Content|


h5. Consumes

* {noformat}application/json{noformat}


h5. Produces

* {noformat}*/*{noformat}


h3. Opend-p-money-controller {anchor:opend-p-money-controller_resource}
开放式通行费统计报表管理


h4. 分车道和车型交通费报表 {anchor:tollbylaneusingget}
{noformat}
GET /report/o/pm/{apiType}/bylane
{noformat}


h5. Description
交通费报表


h5. Parameters

||Type||Name||Description||Schema||
|*Path*|*apiType*\\ \\ _required_||接口请求类型：list表示列表接口，report表示报表接口||string|
|*Query*|*format*\\ \\ _optional_||导出报表格式||string|
|*Query*|*printUser*\\ \\ _optional_||打印人||string|
|*Query*|*reportType*\\ \\ _required_||报表类型||string|
|*Query*|*stationID*\\ \\ _required_||收费站编号||string|
|*Query*|*statisticalDate*\\ \\ _required_||统计日期||string|
|*Query*|*statisticalType*\\ \\ _required_||统计类型||string|
|*Query*|*statisticalWay*\\ \\ _required_||统计方式||string|
|*Query*|*titleName*\\ \\ _optional_||报表标题名称||string|
|*Query*|*url*\\ \\ _optional_||报表模板地址||string|


h5. Responses

||HTTP Code||Description||Schema||
|*200*||OK||< string, object > map|
|*401*||Unauthorized||No Content|
|*403*||Forbidden||No Content|
|*404*||Not Found||No Content|


h5. Consumes

* {noformat}application/json{noformat}


h5. Produces

* {noformat}*/*{noformat}


h4. 分车型交通费报表 {anchor:tollbyvehtypeusingget_1}
{noformat}
GET /report/o/pm/{apiType}/byvehtype
{noformat}


h5. Description
交通费报表


h5. Parameters

||Type||Name||Description||Schema||
|*Path*|*apiType*\\ \\ _required_||接口请求类型：list表示列表接口，report表示报表接口||string|
|*Query*|*format*\\ \\ _optional_||导出报表格式||string|
|*Query*|*printUser*\\ \\ _optional_||打印人||string|
|*Query*|*reportType*\\ \\ _required_||报表类型||string|
|*Query*|*stationID*\\ \\ _required_||收费站编号||string|
|*Query*|*statisticalDate*\\ \\ _required_||统计日期||string|
|*Query*|*statisticalType*\\ \\ _required_||统计类型||string|
|*Query*|*statisticalWay*\\ \\ _required_||统计方式||string|
|*Query*|*titleName*\\ \\ _optional_||报表标题名称||string|
|*Query*|*url*\\ \\ _optional_||报表模板地址||string|


h5. Responses

||HTTP Code||Description||Schema||
|*200*||OK||< string, object > map|
|*401*||Unauthorized||No Content|
|*403*||Forbidden||No Content|
|*404*||Not Found||No Content|


h5. Consumes

* {noformat}application/json{noformat}


h5. Produces

* {noformat}*/*{noformat}


h4. 收费站重大节假日数据汇总表 {anchor:festivalusingget}
{noformat}
GET /report/o/pm/{apiType}/festival
{noformat}


h5. Description
收费站重大节假日数据汇总表


h5. Parameters

||Type||Name||Description||Schema||
|*Path*|*apiType*\\ \\ _required_||接口请求类型：list表示列表接口，report表示报表接口||string|
|*Query*|*endTime*\\ \\ _required_||结束日期||string|
|*Query*|*format*\\ \\ _optional_||导出报表格式||string|
|*Query*|*printUser*\\ \\ _optional_||打印人||string|
|*Query*|*reportType*\\ \\ _required_||报表类型||string|
|*Query*|*startTime*\\ \\ _required_||开始日期||string|
|*Query*|*stationID*\\ \\ _required_||收费站编号||string|
|*Query*|*titleName*\\ \\ _optional_||报表标题名称||string|
|*Query*|*url*\\ \\ _optional_||报表模板地址||string|


h5. Responses

||HTTP Code||Description||Schema||
|*200*||OK||< string, object > map|
|*401*||Unauthorized||No Content|
|*403*||Forbidden||No Content|
|*404*||Not Found||No Content|


h5. Consumes

* {noformat}application/json{noformat}


h5. Produces

* {noformat}*/*{noformat}


h4. 非现金支付车辆通行费 {anchor:oncashusingget}
{noformat}
GET /report/o/pm/{apiType}/onCash
{noformat}


h5. Parameters

||Type||Name||Description||Schema||
|*Path*|*apiType*\\ \\ _required_||接口请求类型：list表示列表接口，report表示报表接口||string|
|*Query*|*format*\\ \\ _optional_||导出报表格式||string|
|*Query*|*printUser*\\ \\ _optional_||打印人||string|
|*Query*|*reportType*\\ \\ _required_||报表类型 年：3 月：2 日：1||string|
|*Query*|*stationID*\\ \\ _required_||收费站编号||string|
|*Query*|*statisticalDate*\\ \\ _required_||统计日期 yyyy-MM-dd||string|
|*Query*|*statisticalType*\\ \\ _required_||统计类型 natural：自然日  班次：shift||string|
|*Query*|*statisticalWay*\\ \\ _required_||全部:0 MTC:2 ETC:3||string|
|*Query*|*titleName*\\ \\ _optional_||报表标题名称||string|
|*Query*|*url*\\ \\ _optional_||报表模板地址||string|


h5. Responses

||HTTP Code||Description||Schema||
|*200*||OK||< string, object > map|
|*401*||Unauthorized||No Content|
|*403*||Forbidden||No Content|
|*404*||Not Found||No Content|


h5. Consumes

* {noformat}application/json{noformat}


h5. Produces

* {noformat}*/*{noformat}


h4. 通行费信息综合统计 {anchor:passagecompremoneyusingget}
{noformat}
GET /report/o/pm/{apiType}/passageCompreMoney
{noformat}


h5. Parameters

||Type||Name||Description||Schema||
|*Path*|*apiType*\\ \\ _required_||接口请求类型：list表示列表接口，report表示报表接口||string|
|*Query*|*format*\\ \\ _optional_||导出报表格式||string|
|*Query*|*printUser*\\ \\ _optional_||打印人||string|
|*Query*|*reportType*\\ \\ _required_||报表类型 年：3 月：2 日：1||string|
|*Query*|*stationID*\\ \\ _required_||收费站编号||string|
|*Query*|*statisticalDate*\\ \\ _required_||统计日期 yyyy-MM-dd||string|
|*Query*|*statisticalType*\\ \\ _required_||统计类型 natural：自然日  班次：shift||string|
|*Query*|*titleName*\\ \\ _optional_||报表标题名称||string|
|*Query*|*url*\\ \\ _optional_||报表模板地址||string|


h5. Responses

||HTTP Code||Description||Schema||
|*200*||OK||< string, object > map|
|*401*||Unauthorized||No Content|
|*403*||Forbidden||No Content|
|*404*||Not Found||No Content|


h5. Consumes

* {noformat}application/json{noformat}


h5. Produces

* {noformat}*/*{noformat}


h4. 收费站备案优惠车辆、月票车辆登记表 {anchor:detailyouhuiusingget}
{noformat}
GET /report/o/pm/{apiType}/{discountType}/codeDiscount
{noformat}


h5. Description
收费站备案优惠车辆、月票车辆登记表


h5. Parameters

||Type||Name||Description||Schema||
|*Path*|*apiType*\\ \\ _required_||接口请求类型：list表示列表接口，report表示报表接口||string|
|*Path*|*discountType*\\ \\ _required_||卡类型 月票车：ypc 优惠车：yhc||string|
|*Query*|*company*\\ \\ _optional_||单位||string|
|*Query*|*format*\\ \\ _optional_||导出报表格式||string|
|*Query*|*issuerId*\\ \\ _optional_||优惠卡号||string|
|*Query*|*printUser*\\ \\ _optional_||打印人||string|
|*Query*|*statisticalDate*\\ \\ _required_||统计日期||string|
|*Query*|*titleName*\\ \\ _optional_||报表标题名称||string|
|*Query*|*url*\\ \\ _optional_||报表模板地址||string|
|*Query*|*vehType*\\ \\ _optional_||车型||string|
|*Query*|*vehicleid*\\ \\ _optional_||车牌号||string|


h5. Responses

||HTTP Code||Description||Schema||
|*200*||OK||< string, object > map|
|*401*||Unauthorized||No Content|
|*403*||Forbidden||No Content|
|*404*||Not Found||No Content|


h5. Consumes

* {noformat}application/json{noformat}


h5. Produces

* {noformat}*/*{noformat}


h4. 收费站优惠车辆、月票车辆统计报表 {anchor:discountvehiclestatisireportusingget}
{noformat}
GET /report/o/pm/{apiType}/{discountType}/discountCar
{noformat}


h5. Description
收费站优惠车辆、月票车辆统计报表


h5. Parameters

||Type||Name||Description||Schema||
|*Path*|*apiType*\\ \\ _required_||接口请求类型：list表示列表接口，report表示报表接口||string|
|*Path*|*discountType*\\ \\ _required_||卡类型 月票车：ypc 优惠车：yhc||string|
|*Query*|*company*\\ \\ _optional_||单位||string|
|*Query*|*format*\\ \\ _optional_||导出报表格式||string|
|*Query*|*issuerId*\\ \\ _optional_||优惠卡号||string|
|*Query*|*printUser*\\ \\ _optional_||打印人||string|
|*Query*|*reportType*\\ \\ _required_||报表类型；3年/2月/1日||string|
|*Query*|*stationID*\\ \\ _required_||收费站编号||string|
|*Query*|*statisticType*\\ \\ _required_||统计类型;自然日：natural,班次：shift||string|
|*Query*|*statisticalDate*\\ \\ _required_||统计日期||string|
|*Query*|*titleName*\\ \\ _optional_||报表标题名称||string|
|*Query*|*url*\\ \\ _optional_||报表模板地址||string|
|*Query*|*vehType*\\ \\ _optional_||车型||string|
|*Query*|*vehicleid*\\ \\ _optional_||车牌号||string|


h5. Responses

||HTTP Code||Description||Schema||
|*200*||OK||< string, object > map|
|*401*||Unauthorized||No Content|
|*403*||Forbidden||No Content|
|*404*||Not Found||No Content|


h5. Consumes

* {noformat}application/json{noformat}


h5. Produces

* {noformat}*/*{noformat}


h3. Opend-p-triffic-controller {anchor:opend-p-triffic-controller_resource}
开放式交通量统计报表管理


h4. 分车道下行车型交通量报表 {anchor:downtrfvolbylaneusingget}
{noformat}
GET /report/o/pt/{apiType}/downbylane
{noformat}


h5. Description
下行交通量报表


h5. Parameters

||Type||Name||Description||Schema||
|*Path*|*apiType*\\ \\ _required_||接口请求类型：list表示列表接口，report表示报表接口||string|
|*Query*|*format*\\ \\ _optional_||导出报表格式||string|
|*Query*|*printUser*\\ \\ _optional_||打印人||string|
|*Query*|*reportType*\\ \\ _required_||报表类型||string|
|*Query*|*stationID*\\ \\ _required_||收费站编号||string|
|*Query*|*statisticalDate*\\ \\ _required_||统计日期||string|
|*Query*|*statisticalType*\\ \\ _required_||统计类型||string|
|*Query*|*statisticalWay*\\ \\ _required_||统计方式||string|
|*Query*|*titleName*\\ \\ _optional_||报表标题名称||string|
|*Query*|*url*\\ \\ _optional_||报表模板地址||string|


h5. Responses

||HTTP Code||Description||Schema||
|*200*||OK||< string, object > map|
|*401*||Unauthorized||No Content|
|*403*||Forbidden||No Content|
|*404*||Not Found||No Content|


h5. Consumes

* {noformat}application/json{noformat}


h5. Produces

* {noformat}*/*{noformat}


h4. 下行车型交通量报表 {anchor:downtrfvolbyvehtypeusingget}
{noformat}
GET /report/o/pt/{apiType}/downtrf
{noformat}


h5. Description
下行交通量报表


h5. Parameters

||Type||Name||Description||Schema||Default||
|*Path*|*apiType*\\ \\ _required_||接口请求类型：list表示列表接口，report表示报表接口||string|| |
|*Query*|*format*\\ \\ _optional_||导出报表格式||string|| |
|*Query*|*printUser*\\ \\ _optional_||打印人||string|| |
|*Query*|*reportType*\\ \\ _required_||报表类型||string||{noformat}"1"{noformat}|
|*Query*|*stationID*\\ \\ _required_||收费站编号||string|| |
|*Query*|*statisticalDate*\\ \\ _required_||统计日期||string|| |
|*Query*|*statisticalType*\\ \\ _required_||统计类型||string|| |
|*Query*|*statisticalWay*\\ \\ _required_||统计方式||string|| |
|*Query*|*titleName*\\ \\ _optional_||报表标题名称||string|| |
|*Query*|*url*\\ \\ _optional_||报表模板地址||string|| |


h5. Responses

||HTTP Code||Description||Schema||
|*200*||OK||< string, object > map|
|*401*||Unauthorized||No Content|
|*403*||Forbidden||No Content|
|*404*||Not Found||No Content|


h5. Consumes

* {noformat}application/json{noformat}


h5. Produces

* {noformat}*/*{noformat}


h4. 上行车型交通量报表 {anchor:uptrfvolbyvehtypeusingget}
{noformat}
GET /report/o/pt/{apiType}/uptrf
{noformat}


h5. Description
上行交通量报表


h5. Parameters

||Type||Name||Description||Schema||Default||
|*Path*|*apiType*\\ \\ _required_||接口请求类型：list表示列表接口，report表示报表接口||string|| |
|*Query*|*format*\\ \\ _optional_||导出报表格式||string|| |
|*Query*|*printUser*\\ \\ _optional_||打印人||string|| |
|*Query*|*reportType*\\ \\ _required_||报表类型||string||{noformat}"1"{noformat}|
|*Query*|*stationID*\\ \\ _required_||收费站编号||string|| |
|*Query*|*statisticalDate*\\ \\ _required_||统计日期||string|| |
|*Query*|*statisticalType*\\ \\ _required_||统计类型||string|| |
|*Query*|*statisticalWay*\\ \\ _required_||统计方式||string|| |
|*Query*|*titleName*\\ \\ _optional_||报表标题名称||string|| |
|*Query*|*url*\\ \\ _optional_||报表模板地址||string|| |


h5. Responses

||HTTP Code||Description||Schema||
|*200*||OK||< string, object > map|
|*401*||Unauthorized||No Content|
|*403*||Forbidden||No Content|
|*404*||Not Found||No Content|


h5. Consumes

* {noformat}application/json{noformat}


h5. Produces

* {noformat}*/*{noformat}


h4. 分车道上行车型交通量报表 {anchor:uptrfvolbylaneusingget}
{noformat}
GET /report/o/pt/{apiType}/uptrfbylane
{noformat}


h5. Description
上行交通量报表


h5. Parameters

||Type||Name||Description||Schema||Default||
|*Path*|*apiType*\\ \\ _required_||接口请求类型：list表示列表接口，report表示报表接口||string|| |
|*Query*|*format*\\ \\ _optional_||导出报表格式||string|| |
|*Query*|*printUser*\\ \\ _optional_||打印人||string|| |
|*Query*|*reportType*\\ \\ _required_||报表类型||string||{noformat}"1"{noformat}|
|*Query*|*stationID*\\ \\ _required_||收费站编号||string|| |
|*Query*|*statisticalDate*\\ \\ _required_||统计日期||string|| |
|*Query*|*statisticalType*\\ \\ _required_||统计类型||string|| |
|*Query*|*statisticalWay*\\ \\ _required_||统计方式||string|| |
|*Query*|*titleName*\\ \\ _optional_||报表标题名称||string|| |
|*Query*|*url*\\ \\ _optional_||报表模板地址||string|| |


h5. Responses

||HTTP Code||Description||Schema||
|*200*||OK||< string, object > map|
|*401*||Unauthorized||No Content|
|*403*||Forbidden||No Content|
|*404*||Not Found||No Content|


h5. Consumes

* {noformat}application/json{noformat}


h5. Produces

* {noformat}*/*{noformat}


h3. Opend-tod-controller {anchor:opend-tod-controller_resource}
开放式清账报表管理


h4. 开放式收费站清账报表 {anchor:todreportusingget}
{noformat}
GET /report/o/tod/{apiType}
{noformat}


h5. Description
清账报表


h5. Parameters

||Type||Name||Description||Schema||
|*Path*|*apiType*\\ \\ _required_||接口请求类型：list表示列表接口，report表示报表接口||string|
|*Query*|*format*\\ \\ _optional_||导出报表格式||string|
|*Query*|*printUser*\\ \\ _optional_||打印人||string|
|*Query*|*reportType*\\ \\ _required_||报表类型||string|
|*Query*|*stationID*\\ \\ _required_||收费站编号||string|
|*Query*|*statisticalDate*\\ \\ _required_||统计日期||string|
|*Query*|*titleName*\\ \\ _optional_||报表标题名称||string|
|*Query*|*url*\\ \\ _optional_||报表模板地址||string|


h5. Responses

||HTTP Code||Description||Schema||
|*200*||OK||< string, object > map|
|*401*||Unauthorized||No Content|
|*403*||Forbidden||No Content|
|*404*||Not Found||No Content|


h5. Consumes

* {noformat}application/json{noformat}


h5. Produces

* {noformat}*/*{noformat}





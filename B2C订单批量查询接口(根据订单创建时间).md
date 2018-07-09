#定义
方法 :  pageQueryTradeAll

ApiGroup: shennong

测试apiId:   fb5accf0552682d99d7f3583bcf24a3a#TEST

生产apiId:   fb5accf0552682d99d7f3583bcf24a3a#PROD

 

##接口说明:

     时间范围:  只能查93天之内的订单 , 开始和结束时间间隔不能超过7天 

    排序规则:  根据创建时间倒序排序

输入参数:
参数编号
参数类型
参数名称
备注
arg1	
QueryTradePartnerParam

 	
{

"sellerId":20022990106,

 "startTime":"2018-05-10 00:00:00",

 "endTime":2018-05-13 00:00:00",

"status" : "ALL",

"pageNO":1,

"pageSize":5

}




QueryTradePartnerParam
参数名

类型	是否必须	示例值	描述
sellerId	Long	是	322340407	商户id 
startTime	String	是	2018-05-10 00:00:00	查询三个月以内交易创建时间开始(  格式:yyyy-MM-dd HH:mm:ss)
endTime	String	是	2018-05-11 00:00:00	查询三个月以内交易创建时间结束(  格式:yyyy-MM-dd HH:mm:ss)
status	String	是	ALL	
订单状态:

ALL：全部

NOT_PAY :  买家未付款

NOT_PAY_CLOSE : 买家未付款订单关闭

APPROVING: 审核中(需要审核的订单(如处方药)待平台审核后才能进行发货)

WAIT_DELIVERY : 待卖家发货(订单可以进行发货的状态 )

GROUPING:拼团中(拼团订单且为还未成团的订单)

DELIVERY : 订单已发货(卖家已经上传物流单给平台)

REFUNDING : 退款中(订单商品全部同意退款了)

REFUNDED : 已经退款订单(退款已完成)

LOCKED : 订单已锁定(未发货订单产生了退款单需要处理)

RISKY_APPROVING : 已支付风控审核中(订单被风控了平台审核中)

RISKY_REFUND:风控审核不通过 退款中(分控订单平台审核不通过)

SUCCESS : 交易成功(已经确认收货的订单)

CANCEL : 货到付款取消订单

 

pageNo	Integer	是	1	当前页码 
0< pageSize <= 100

1 <=pageNo * pageSize<=10000

pageSize	Integer	是	20	
每页显示条数

0< pageSize <= 100

1 <=pageNo * pageSize<=10000




 

返回数据：
PageResultDTO
List<OrderPartnerDTO>	model	订单的详情
Integer	totalCount	总数量
Integer	
resultCode

错误码
String	resultMsg	错误信息
 

主订单信息

TradePartnerDTO
类型
示例值
备注
tradeId	String	45433930409	订单id
status	String	WAIT_DELIVERY	
订单状态:

NOT_PAY :  买家未付款

NOT_PAY_CLOSE : 买家未付款订单关闭

APPROVING: 审核中(需要审核的订单(如处方药)待平台审核后才能进行发货)

WAIT_DELIVERY : 待卖家发货(订单可以进行发货的状态 )

GROUPING:拼团中(拼团订单且为还未成团的订单)

DELIVERY : 订单已发货(卖家已经上传物流单给平台)

REFUNDING : 退款中(订单商品全部同意退款了)

REFUNDED : 已经退款订单(退款已完成)

LOCKED : 订单已锁定(未发货订单产生了退款单需要处理)

RISKY_APPROVING : 已支付风控审核中(订单被风控了平台审核中)

RISKY_REFUND:风控审核不通过 退款中(分控订单平台审核不通过)

SUCCESS : 交易成功(已经确认收货的订单)

CANCEL : 货到付款取消订单

subBizType	String	HEALTH_PRES	下单渠道（以HEALTH_PRES为结束 都会有电子处方）
platform	String	主客	
下单平台

例如：主客，寿险，信用卡

orderTag	String	
Rx
订单分类

 "GENERAL"                   ：, "普通订单"       

 "CHINESE_MEDICINE"   ： "中药订单"           

 "Rx"                               ：”"处方药订单"         

 "CodRx"                         ："货到付款处方药订单"

 "OVERSEAS"                 ： "海淘订单"           

 "GLASSES"                   ： "眼镜订单"           

 "PT"                              ： "拼团订单" 

payMode	String	 PAY_ONLINE	
支付方式： 

PAY_ONLINE: 在线支付

CASH_ON_DELIVERY :  货到付款

payTime	String	 2018-05-11 08:09:00	
在线支付订单支付时间 

格式：2018-01-01 00:00:00

createTime	String	  2018-05-11 08:07:32	
订单创建时间

格式：2018-01-01 00:00:00

modifyTime	String	  2018-05-11 08:09:00	
订单最后更新时间

格式：2018-01-01 00:00:00

originPostFee	String	2007	
原始邮费(下单应收邮费(分))   

如：2007，表示:20元7分

cashPostFee	String	2007	
现金支付的邮费(分) 

如：2007，表示:20元7分

cashTotalFee	String	120007	
现金支付总金额(包含邮费 商品 税费等)

如：120007，表示:1200元7分

payChannel	String	wechatH5	
支付渠道(以下列举了一些常用订单支付渠道)

alipayWalletPA ："支付宝钱包支付" 

alipayWapPA ："支付宝WAP端支付"

wangcaiPA  ： "旺财渠道"   

wechatH5  ： "微信H5"

wechatPA ： "微信app支付"

wechatPublicPA ："微信公众号"

yqbWap ： "平安付wap"

extPayFlow	String	66654545123120903	第三方支付流水号
paPayFlow	String	PA8866415656454	平安内部支付信息流水号
payToType

String	
PAY_TO_PLATFORM

收款方

PAY_TO_PLATFORM :平台收款

PAY_TO_SELLER : 商家收款

approveStatus	String	WAITING_TO_APPROVE	
审核状态(目前只有处方药可以审核非强制)

NO_NEED_APPROVE:无需审核

WAITING_TO_APPROVE:待审核

APPROVE_PASS:审核通过

APPROVE_FAIL:审核不通过

items	List<TradeItemPartnerDTO>	 	订单商品信息列表
coupons	
List<TradeCouponPartnerDTO>

 	订单优惠信息明细
receiver	TradeReceiverPartnerDTO	 	收货人信息
invoice	TradeInvoicePartnerDTO	 	发票信息
 

订单商品信息

TradeItemPartnerDTO
类型
示例值
备注
spuId	String	454666	商品spuId(平台商品spuId)
skuId	String	546546587	商品skuId(平台商品skuId)
title	String	商品名感冒灵..	商品名(平台商品名)
outSkuId	String	g001232	商品sku外部编号(合作方skuId)
sellPrice	String	200	
sku销售价(分)

如：2007，表示:20元7分

settlePrice	String	200	
sku结算价(分)

如：2007，表示:20元7分

cashFee	String	1802	
实际支付现金

如：1802，表示:18元2分

cashTaxFee	String	105	
实际支付税费

如：105，表示:1元5分

rebateRatio	String	15.4	
商品抽佣比例

如：15.4表示该商品抽佣比例为15.4%

buyCount	String	2	购买数量
refundCount

String

0	订单已退数量
 

收货人信息

TradeReceiverPartnerDTO
类型
示例
备注
name	String	王大亏	收货人姓名
mobile	String	15833333333	收货人手机号
address	String	凯旋路166号	收货人详细地址
prov	String	上海市	省
city	String	上海市	市
area	String	徐汇区	区


订单优惠信息 

TradeCouponPartnerDTO
类型
示例值
备注
method	String	1	
支付方式:

  -1, "虚拟支付"

   6, "健康金"

   7, "优惠券"

   8, "促销抵扣"

   10, "健康生活通卡"

payFor	String	 
1

 

 对谁支付：

    1, "商品"    

    2, "邮费"      

    3, "税费"  

skuId	String	546546587	平安商品skuId（当payFor为“1” 和 “3”时 该字段才会生效）
discountFee	String	1321	抵扣金额(分), 如1321 代表 13元21分
platformRatio

String	 1.0	
平台承担比例, 目前只有当method=7/8的时候, 该字段才会生效, 格式为 "0.0" ~ "1.0

空的话代表全部卖家承担 0.0则表示全部卖家承担 1.0则标识全部平台承担 0.5 则表示平台承担50% 卖家承担50%

promRefCode	String	e2b97223-45b2-46fa-a448-92e422e04eb1
 

当method = 7 优惠券券码

当method =8 促销活动id

 

发票信息  (如果平安开票发票信息不返回 )

TradeInvoicePartnerDTO
类型
示例值
 描述
mode	String	 	
发票模式

0纸质发票，1电子发票

type	String	 	
发票类型

0:无需开票 1 增值普票 2 增值专票

signal	String	 	
抬头类型

1公司，2个人

taxpayerId	String	 	纳税人识别号
title	String	 	抬头内容
name	String	 	公司名
address	String	 	公司注册地址
phone	String	 	公司注册电话
bankName	String	 	公司开户银行名称
bankAccount	String	 	公司开户银行帐号
receiveMobile	String	 	电子发票通知手机号
receiveEmail	String	 	电子发票通知邮箱
 

 

请求示例:

JAVA
JkClient jkClient = new JkClient(partnerId, key, QueryEnv.TEST);
PageQueryTradeAllRequest request = new PageQueryTradeAllRequest();
request.setSellerId(989810607L);
request.setStartTime("2018-05-01 00:00:00");
request.setEndTime("2018-05-07 00:00:00");
request.setStatus("PAID");
request.setPageNo(1);
request.setPageSize(1);
PageQueryTradeAllResult result = jkClient.execute(request);
System.out.println(result);
PHP
$env = new QueryEnv();
$client = new JkClient($partnerId,$key,$env->getTest());
$request = new PageQueryTradeAllRequest();
$request->setSellerId("21319590608");
$request->setStartTime(date("Y-m-d H:i:s",(time()-86400*5)));
$request->setEndTime( date("Y-m-d H:i:s",time()));
$request->setStatus("ALL");
$request->setPageNo(1);
$request->setPageSize(1);
$result =$client->execute($request);
var_dump($result);


返回示例:

JSON
 {
    "model": [{
        "approveStatus": "NO_NEED_APPROVE",
        "cashPostFee": "0",
        "cashTotalFee": "0",
        "coupons": [{
            "discountFee": "10000",
            "method": "6",
            "payFor": "1",
            "skuId": "20001307"
        }],
        "createTime": "2018-05-06 18:12:48",
        "items": [{
            "buyCount": "1",
            "cashFee": "0",
            "cashTaxFee": "0",
            "outSkuId": "1868",
            "refundCount": "0",
            "sellPrice": "10000",
            "skuId": "20001307",
            "spuId": "20000941",
            "title" : "测试商品1"
        }],
        "modifyTime": "2018-05-06 18:12:58",
        "orderTag": "GENERAL",
        "originPostFee": "0",
        "payMode": "PAY_ONLINE",
        "payTime": "2018-05-06 18:12:59",
        "payToType": "PAY_TO_SELLER",
        "receiver": {
            "address": "自动化测试，重新设置街道地址，updateaddress脚本测试*&&test890'测试*&&test890",
            "area": "邗江区",
            "city": "扬州市",
            "mobile": "13400000000",
            "name": "李四",
            "prov": "江苏省"
        },
        "status": "PAID",
        "subBizType": "PAJK",
        "tradeId": "9798060907"
    }],
    "pageNo": 1,
    "pageSize": 1,
    "resultCode": 0,
    "resultMsg": "成功",
    "success": true,
    "totalCount": 394
}
 

错误码解释
错误码
错误描述
解决方案
3	操作失败	稍后在进行操作
11	没有权限操作	请填写正确的商户id
12	订单状态不正确	请填写正确的订单状态,参考文档输入参数列举的状态值
13	参数错误	根据错误resultMsg提示修改参数值
18	
查询区间超过阈值

请调整开始和结束时间间隔根据参数规范修改参数值

19

查询时间太久远不支持查询

请调整开始时间根据参数规范修改参数值

21

参数缺失	补齐对应的参数
22

pageSize超出最大值

请调整每页大小

23

查询总数超过限制,改小查询区间

改时间区间记录过多,请调小查询时间片查询


# 环境相关信息

* JDK：8及8以上
* Maven
* git
* URL：`https://api.daex.pro/api`(若出现访问不了的情况，请科学上网)
* DAEX钱包API文档地址：https://www.daex.pro/doc/
* DAEX Wallet API Apply Document：https://github.com/DAEX-BLOCKCHAIN/daex-wallet-api-sdk/wiki/DAEX-Wallet-API-Apply-Document

# SDK使用步骤

* 1.下载`daex-java-sdk-core`和`daex-wallet-api-sdk`

command:
```
git clone https://github.com/DAEX-BLOCKCHAIN/daex-java-sdk-core.git
git clone https://github.com/DAEX-BLOCKCHAIN/daex-wallet-api-sdk.git
```

* 2.进入`daex-java-sdk-core`文件夹，将`daex-java-sdk-core`打入本地maven仓库

command:
```
mvn clean install
```

* 3.进入`daex-wallet-api-sdk`文件夹，将`daex-wallet-api-sdk`打入本地maven仓库

command:
```
mvn clean install
```

* 4.在项目中引入SDK的jar包

```xml
<dependency>  
     <groupId>io.daex.api.wallet</groupId>
     <artifactId>daex-wallet-api-sdk</artifactId>
     <version>1.0.0</version>
</dependency>
```

* 5.在classpath（一般在resources文件夹下）中创建配置文件`sdk_config.properties`，并且写入以下配置

sdk_config.properties：
```
# 开启rsa加密功能
rsa.enabled=true
# 该参数为DAEX Wallet API Apply Document中申请的tAPI ID
tApi.rsa.id=00f***f8a7
# 该参数为DAEX Wallet API Apply Document中生成的的Private Key
tApi.rsa.privateKey=MIIEvQI***PyCgxLXujCA=

# 该参数为DAEX Wallet API Apply Document中申请的mAPI ID
mApi.rsa.id=00f***f8a7
# 该参数为DAEX Wallet API Apply Document中生成的Private Key
mApi.rsa.privateKey=MIIEvQI***PyCgxLXujCA=

# 该参数为DAEX Wallet API Apply Document中申请的tcAPI ID
tcApi.rsa.id=00f***f8a7
# 该参数为DAEX Wallet API Apply Document中生成的的Private Key
tcApi.rsa.privateKey=MIIEvQI***PyCgxLXujCA=
```

* 6.SDK使用用例

```java
public class DaexWalletApiTest {
    private final static String URL = "https://api.daex.pro/api";
    private final DaexWalletApiClient client = new DaexWalletApiClient(URL);

    @Test
    public void testWithdraw() {
        DrawRequest drawRequest = new DrawRequest();
        drawRequest.setAccount("xxxx@daex.io");
        drawRequest.setPayPattern(PatternType.SINGLE.pattern());
        drawRequest.setAssetCode("dax");
        drawRequest.setIsdax(FeeType.DAX.type());
        
        DrawEntity drawEntity = new DrawEntity();
        drawEntity.setExternalOrderNumber("6060601");
        drawEntity.setPutAddress("xxxxx");
        drawEntity.setPutAmount(new BigDecimal(36));
        drawEntity.setMemo(null);
        drawEntity.setPlatformFee(BigDecimal.ZERO);
        
        DrawEntity drawEntity2 = new DrawEntity();
        drawEntity2.setExternalOrderNumber("6060602");
        drawEntity2.setPutAddress("xxxxx");
        drawEntity2.setPutAmount(new BigDecimal(36));
        drawEntity2.setMemo(null);
        drawEntity2.setPlatformFee(BigDecimal.ZERO);

        drawRequest.setDrawData(Arrays.asList(drawEntity, drawEntity2));
        System.out.println(new Gson().toJsonTree(drawRequest).getAsJsonObject());
        BaseResponse.DrawResponse drawResponse = client.withdraw(drawRequest).execute();
        System.out.println(new Gson().toJson(drawResponse));
    }
}
```
以上的代码以`提现`为列，其他API同它的调用方式一致。

上述的代码包含以下步骤：

1.创建`DaexWalletApiClient`，需要参数`URL`，这里的`URL`就是文档开始所写的`URL地址`。

2.创建需要传递的参数`DrawRequest`，每个API的传参不相同，在该api中传参entity为`DrawRequest`。

3.执行`创建钱包地址`（提示：`execute()`一定要带上）。创建成功之后会返回一个`BaseResponse.DrawResponse`。

以下列出了钱包API的SDK接口信息，更详细的信息请到`DAEX钱包API文档`里查看：

| SDK api | 描述 | request entity | response entity |
| :------: | :------: | :------: | :------: |
|  balanceStatistical | 余额统计 | BalanceRequest | BaseResponse.BalancesResponse |
| walletAddress | 创建钱包地址 | WalletAddressRequest | BaseResponse.WalletAddressResponse |
| transaction | 查询交易 | TransactionRequest | BaseResponse.TransactionResponse |
| transactions | 查询交易清单 | TransactionRequest | BaseResponse.TransactionsResponse |
| transfer | 转账 | TransferRequest | BaseResponse.TransferResponse |
| withdraw | 提现 | DrawRequest | BaseResponse.DrawResponse |
| withdrawConfirm | 提现确认 | DrawConfirmRequest | BaseResponse.DrawConfirmResponse |

# 回调地址

回调地址由用户提供，在我们处理完提现或者充值后，会调用此回调地址，以便让用户知晓处理的结果。

## 回调地址规范

请遵循以下规范开发回调地址。

* 回调URL

协议:`HTTPS协议`

URL:`/name1/../nameN`（这里的name1、nameN需要自己命名）

method:`POST`

header param:

| name | value |
| :----: | :----: |
| Content-Type | application/x-www-form-urlencoded |

path param:无

request body:无

form body:

| name | type | description |
| :----: | :----: | :----: |
| internalOrderNumber | String | 交易流水号 |
| externalOrderNumber | String | 外部流水号 |
| txType | String | 交易类型<table><tr><th>交易类型</th><th>描述</th></tr><tr><td>1</td><td>充值</td></tr><tr><td>2</td><td>提现</td></tr><tr><td>3</td><td>转账</td></tr></table> |
| token | String | 资产缩写 （如：BTC）|
| txResult | String | 交易结果<table><tr><th>交易结果</th><th>描述</th></tr><tr><td>01</td><td>交易完成</td></tr><tr><td>02</td><td>交易待处理</td></tr><tr><td>03</td><td>交易失败</td></tr><tr><td>04</td><td>交易撤销</td></tr><tr><td>05</td><td>交易申请待确认</td></tr></table> |
| txCompletionTimestamp | String | 交易完成时间戳 |
| txRemark | String | 交易备注，错误信息 |
| nonce | String | 提现预留信息 |

response:
```json
HTTP/1.1 200 OK
{
    "code": 200,
    "msg": "xxx",
    "data": {}
}
```

* 以下几种情况会触发回调重试机制：

1. 当response code为40x，50x时

2. 当response code为200时， 业务code为非200

* 以下几种情况不会触发回调重试机制：

1. 当response code为200时， 业务code为200

2. 当response code为10x，20x（x != 0），30x时
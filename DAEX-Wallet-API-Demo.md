# 环境相关信息

* JDK：8及8以上
* Maven
* git
* URL：`https://api.daex.pro/api`(若出现访问不了的情况，请科学上网)
* DAEX钱包API文档地址：https://www.daex.pro/doc/
* API管理地址：https://www.daex.pro/view/creatAPI
* OpenSSL工具生成RSA公私钥对：https://github.com/DAEX-BLOCKCHAIN/daex-wallet-api-sdk/wiki/OpenSSL%E5%B7%A5%E5%85%B7%E7%94%9F%E6%88%90%E5%85%AC%E7%A7%81%E9%92%A5%E5%AF%B9

# 入门指引

### 获取RSA公私钥对

1. 根据操作系统下载对应的`RSA公私钥对生成工具`，以下是链接：

    [RSA公私钥对生成工具MAC版](https://www.daex.io/official/web/download/tool/DAEX_RSA_generate_tool_mac.zip)

    [RSA公私钥对生成工具WIN版](https://www.daex.io/official/web/download/tool/DAEX_RSA_generate_tool_win.zip)

2. 解压文件，点击`rsa_key_generate_tool.command`（MAC）或者`rsa_key_generate_tool.bat`（WIN），出现以下界面：
![image](https://github.com/DAEX-BLOCKCHAIN/daex-wallet-api-sdk/blob/master/RSA_tool.png)

3. 点击`生成公私钥对`按钮，生成公私钥对（也可以[通过OpenSSL生成RSA公私钥对](https://github.com/DAEX-BLOCKCHAIN/daex-wallet-api-sdk/wiki/OpenSSL%E5%B7%A5%E5%85%B7%E7%94%9F%E6%88%90%E5%85%AC%E7%A7%81%E9%92%A5%E5%AF%B9)）
![image](https://github.com/DAEX-BLOCKCHAIN/daex-wallet-api-sdk/blob/master/RSA_generated.png)

4. 妥善保管您的公私钥对信息（切勿外泄），该信息用于合法的API调用等操作

### 申请API服务

1. 进入API管理页面，根据不同交易类型，填写API备注、绑定IP、公钥和回调地址（[回调地址文档](#回调地址)），完成验证后，创建API
![image](https://github.com/DAEX-BLOCKCHAIN/daex-wallet-api-sdk/blob/master/api_manager.png)
上图中`公钥`一栏填写上面生成的`Public Key`。

2. 创建成功后，点击`设置`按钮
![image](https://github.com/DAEX-BLOCKCHAIN/daex-wallet-api-sdk/blob/master/api_set.png)

3. 进入设置窗口，点击`启用`，点击`确定`，启用成功
![image](https://github.com/DAEX-BLOCKCHAIN/daex-wallet-api-sdk/blob/master/set_start.png)

4. 点击`查看`按钮，进入`API详情`页面
![image](https://github.com/DAEX-BLOCKCHAIN/daex-wallet-api-sdk/blob/master/look.png)
![image](https://github.com/DAEX-BLOCKCHAIN/daex-wallet-api-sdk/blob/master/api_descrip.png)

5. 查看或核对您创建的API详情信息

6. 不同类型的API创建过程相仿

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
# 该参数为前面申请的tAPI ID
tApi.rsa.id=00f***f8a7
# 该参数为前面生成的的Private Key
tApi.rsa.privateKey=MIIEvQI***PyCgxLXujCA=

# 该参数为前面申请的mAPI ID
mApi.rsa.id=00f***f8a7
# 该参数为前面生成的的Private Key
mApi.rsa.privateKey=MIIEvQI***PyCgxLXujCA=

# 该参数为前面申请的tcAPI ID
tcApi.rsa.id=00f***f8a7
# 该参数为前面生成的的Private Key
tcApi.rsa.privateKey=MIIEvQI***PyCgxLXujCA=
```

* 6.SDK使用用例

```java
public class DaexWalletApiTest {
    private final static String URL = "https://www.dex.pro/api";
    private final DaexWalletApiClient client = new DaexWalletApiClient(URL);

    @Test
    public void testWithdraw() {
        DrawRequest drawRequest = new DrawRequest();
        drawRequest.setAccount("yuqingyun@daex.io");
        drawRequest.setPayPattern(PatternType.SINGLE.pattern());
        drawRequest.setAssetCode("BTC");
        drawRequest.setIsdax(FeeType.DAX.type());
        DrawEntity drawEntity = new DrawEntity();
        drawEntity.setOutNumber("1111111");
        drawEntity.setPutAddress("1111111");
        drawEntity.setPutAmount(new BigDecimal(3));
        DrawEntity drawEntity2 = new DrawEntity();
        drawEntity2.setOutNumber("1111112");
        drawEntity2.setPutAddress("1111112");
        drawEntity2.setPutAmount(new BigDecimal(4));
        drawRequest.setDrawData(Arrays.asList(drawEntity, drawEntity2));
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
| txType | String | 交易类型<table><tr><th>交易类型</th><th>描述</th></tr><tr><td>01</td><td>充值</td></tr><tr><td>02</td><td>提现</td></tr><tr><td>03</td><td>转账</td></tr></table> |
| token | String | 资产缩写 （如：BTC）|
| txResult | String | 交易结果<table><tr><th>交易结果</th><th>描述</th></tr><tr><td>01</td><td>交易完成</td></tr><tr><td>02</td><td>交易待处理</td></tr><tr><td>03</td><td>交易失败</td></tr><tr><td>04</td><td>交易撤销</td></tr><tr><td>05</td><td>交易申请待确认</td></tr></table> |
| txCompletionTimestamp | String | 交易完成时间戳 |
| txRemark | String | 交易备注，错误信息 |
| memo | String | memo |
| nounce | String | 提现预留信息 |

response:`HTTP/1.1 200 OK`（response code为200，则不会进行重试。response code不为200，则会进行重试）



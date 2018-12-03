# 加签相关信息

* 加签算法：SHA256withRSA
* Wallet Api Apply Document：https://github.com/DAEX-BLOCKCHAIN/daex-wallet-api-sdk/wiki/DAEX-Wallet-API-Apply-Document

# DAEX Data Signature Standard

## 生成签名串的格式
格式：
```
apiId:signature（请求头X-Authorization-Sign的值）
```
`apiId`为Wallet Api Apply Document中申请的apiId，`signature`为对传输数据加签获得的字符串。

例子：
```
00f9011f-***-d1290d0bf8a7:BH+28T6qHs3ME***wg8OupQ==

```

## 获取`signature`

#### 1. 获取`nonce`（请求头X-Authorization-Nonce的值）

`nonce`为一个随机生成的字符串，建议使用`uuid`的生成策略生成`nonce`值。

`nonce`：
```
57257eb2-e5d9-418c-83b1-8191fe7f462b
```

#### 2. 获取`timestamp`（请求头X-Authorization-Timestamp的值）

`timestamp`为当前时间戳，精确到秒。

`timestamp`：
```
1542024853
```

#### 3. 获取`path`

`path`为请求的url路径。

`path`：
```
/api/service/walletAddress
```

#### 4. 获取`data`

`data`为请求传输的数据，根据传输数据的格式不同获取`data`的方式也有所不同。

* url参数（参数在url的后面）和form参数（`Content-type`为`x-www-form-urlencoded`或者`form-data`）

获取方式：设所有发送的数据为集合M。
```
1. 将集合M内的非空参数的参数名和参数值进行URL编码得到M'
2. 将集合M'内非空参数值的参数按照参数名`ASCII`码从小到大排序（字典序）
3. 使用URL键值对的格式（即key1=value1&key2=value2…）拼接成字符串，该字符串就是需要的data
```
例子：
```
account=yu***un@daex.io&assetCode=DAX%7CBTC%7CDAX
```

* body参数（`Content-type`为`application/json`）

获取方式：将要传输的参数转换成`json`字符串，该字符串就是需要的`data`，转换的字符串参数顺序需要与传输的参数顺序保持一致。

例子：
```
{"account":"yu***un@daex.io","assetCode":"bts","addressCount":1,"mode":"01"}
```

#### 5. 使用`|`拼接`1、2、3、4`得到的字符串

形式如下：
```
nonce|timestamp|path|data
```

例子：
```
555fbb8c-***-a967f74287f0|1542026985|/api/service/getBalance|account=yu***un@daex.io&assetCode=DAX%7CBTC%7CDAX
```
或
```
b909ddaf-***-14ea517eff5a|1542026899|/api/service/walletAddress|{"account":"yu***un@daex.io","assetCode":"bts","addressCount":1,"mode":"01"}
```

#### 6. 使用`SHA256withRSA`对`5`中生成的字符串进行签名（签名使用的私钥为api申请时填入公钥对应的私钥），并且对签名进行base64编码生成最终的`signature`

# 注意事项

* DAEX Wallet中api分为三种类型（tApi、mApi、tcApi），不同的类型可以调用不同的api，因此在调用接口时，请使用对应的apiId进行调用。

api与api类型表：

|api|API类型|
|:--|:--|
|/api/service/transfer |tApi |
|/api/service/putApply |tApi |
|/api/service/walletAddress |tApi |
|/api/service/putApplyConfirm |tcApi |
|/api/service/getBalance |mApi |
|/api/service/getTransaction |mApi |
|/api/service/getTransactionList |mApi |

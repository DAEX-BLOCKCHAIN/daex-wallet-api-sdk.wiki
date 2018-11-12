# 环境相关信息

* DAEX钱包API文档地址：https://www.daex.pro/doc/
* API管理地址：https://www.daex.pro/view/creatAPI
* OpenSSL工具生成RSA公私钥对：https://github.com/DAEX-BLOCKCHAIN/daex-wallet-api-sdk/wiki/OpenSSL%E5%B7%A5%E5%85%B7%E7%94%9F%E6%88%90%E5%85%AC%E7%A7%81%E9%92%A5%E5%AF%B9

# 钱包Api申请步骤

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

1. 进入API管理页面，根据不同交易类型，填写API备注、绑定IP、公钥和回调地址（[回调地址文档](https://github.com/DAEX-BLOCKCHAIN/daex-wallet-api-sdk/wiki/DAEX-Wallet-API-JAVA-SDK-Demo#%E5%9B%9E%E8%B0%83%E5%9C%B0%E5%9D%80)），完成验证后，创建API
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
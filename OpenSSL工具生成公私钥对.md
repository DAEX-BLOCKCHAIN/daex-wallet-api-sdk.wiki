# 环境相关信息

* [OpenSSL运行环境](https://www.openssl.org/source/)

# 操作步骤
1. 创建文件夹`rsa_key`，并且进入文件夹

2. 在文件夹下打开命令行窗口

3. 输入如下指令，进入`OpenSSL交互模式`
```
openssl
```

4. 输入以下指令，生成rsa公私钥对
```
genrsa -out app_private_key.pem 2048
```

```
pkcs8 -topk8 -inform PEM -in app_private_key.pem -outform PEM -nocrypt -out app_private_key_pkcs8.pem
```

```
rsa -in app_private_key.pem -pubout -out app_public_key.pem
```

5. 打开`app_private_key_pkcs8.pem`文件，看到如下输出
```
-----BEGIN PRIVATE KEY-----
MIIEvQIB***ocE0zSTlwzB8=
-----END PRIVATE KEY-----
```

6. 去掉`-----BEGIN PRIVATE KEY-----`和`-----END PRIVATE KEY-----`，得到私钥
```
MIIEvQIB***ocE0zSTlwzB8=
```

7. 打开`app_public_key.pem`，看到如下输出
```
-----BEGIN PUBLIC KEY-----
MIIBI***jANk+cwVwIDAQAB
-----END PUBLIC KEY-----
```

8. 去掉`-----BEGIN PUBLIC KEY-----`和`-----END PUBLIC KEY-----`，得到公钥
```
MIIBI***jANk+cwVwIDAQAB
```

9. 完成api申请，[api申请文档](https://github.com/DAEX-BLOCKCHAIN/daex-wallet-api-sdk/wiki/%E9%92%B1%E5%8C%85API-demo%E6%96%87%E6%A1%A3#%E7%94%B3%E8%AF%B7api%E6%9C%8D%E5%8A%A1)
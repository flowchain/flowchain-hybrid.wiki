

## Step 1: 準備工作

* Node.js 執行環境：請參考 [README.md](https://github.com/flowchain/flowchain-hybrid/blob/master/README.md)
* ERC-20 錢包：請使用 MetaMask 申請新的乙太錢包

## Step 2: 安裝 Flowchain Hybrid

```
$ git clone https://github.com/flowchain/flowchain-hybrid
$ cd flowchain-hybrid
$ npm install
```

## Step 3: 簽署礦工錢包地址

* 請使用 [eth message sign](https://www.mycrypto.com/sign-and-verify-message/sign) 簽署以下訊息。

```
[Flowchain.io 20/02/2019 01/01/1900 hello@flowchain.io 0xc85b0B3DC93e6BE5A15df75F89AcC6855CBf4252]
```

* 請將 `01/01/1900` 替換為出生日期（必須與 testnet 申請表必須一致）
* 請將 `hello@flowchain.io` 替換為 email（必須與 testnet 申請表必須一致）
* 請將 `0xc85b0B3DC93e6BE5A15df75F89AcC6855CBf4252` 替換為 Ethereum 錢包地址

請注意，訊息簽署後，錢包地址即不可修改。Flowchain 會自動驗證錢包是否簽署成功；可以使用 [verifySig](https://etherscan.io/verifySig) 手動檢查訊息是否功能簽署。

## Step 4: 設定 Miner Wallet Address

```
var miner = new Miner({
  // Use Flowchain testnet
  servers: [
    {
      id: 0,
      host: "testnet.pool.flowchain.io",
      port: process.env.POOL_PORT || 3333
    }
  ],
  apiServer: {
    host: process.env.API_HOST || '127.0.0.1',
    port: process.env.API_PORT || '55752'
  },
  // the server id to use    
  serverId: 0,
  worker: "flowchain-testnet",
  miner: '填入礦工錢包地址'
});
```

## Step 5: 提交 Signed Message

請將簽署完成的訊息提交至 [Flowchain Validator Form](https://flowchain.typeform.com/to/Z6HpXp)

```
{
  "address": "0xc85b0b3dc93e6be5a15df75f89acc6855cbf4252",
  "msg": "[Flowchain.io 20/02/2019 01/01/1900 hello@flowchain.io 0xc85b0B3DC93e6BE5A15df75F89AcC6855CBf4252]",
  "sig": "0x88cddf20557862958c4761f2b707b92355e8ba95465437878321fcdcf87db40162e85f84a03692b0baac6329d2636f4e77e3df96d1578eafdb6636760941aa1e1b",
  "version": "2"
}
```

## Final: 區塊獎勵與 Accredited Miners

測試網在成功產生 1,200 個區塊後，Flowchain 將發放 FLC 做為獎勵，未來亦可加入 [Accredited Miners
](https://flowchain.co/block-producer.html) 計畫。

挖礦結果可參考 [Testnet Console](https://flowchain.co/testnet.html) 


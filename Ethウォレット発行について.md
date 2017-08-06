# Ethウォレットのpython3+djangoでの発行

## Ethウォレット作成について  
ethereum+Python のウォレット生成手段
* pyethappからcreate wallet
* pyethereum
* Web3.py + gethをIPCで使う

があるが、今回はweb3.pyを使った方法でウォレットを作成する。

# geth
## gethインストール
```
brew tap ethereum/ethereum
brew install ethereum
```

## gethクライアントでできること
`geth init <blockchain_file.js>`  
bootstrapとジェネシスブロック（チェーンの先頭ブロック）を初期化 
 
`geth import <blockchain_file.js>`  
ブロックチェーンファイルのインポート  

`geth export <blockchain_file.js>`  
ブロックチェーンファイルのエクスポート  

`geth removedb <genesis file>`
ブロックチェーンとDBの削除  

`geth dump`
ブロック内容を出力

`geth account`  
アカウント管理

`geth wallet`  
ウォレット管理。インポートしかないので、使われたくないウォレットアドレスを先にとっておく？  

`geth console`
geth + JavaScriptコンソールの起動

`geth attach`  
JavaScriptコンソールをクライアントモードで起動。 rpcモードのgethを外部から操作するのに使う。

`geth js <js_file.js>`  
JavaScriptファイルの実行

`geth makedag`  
Ethash DAG(ASICのためのデータセット)を作る。最大1GB

`geth bug`  
bugリポート




`geth init ./genesis.json`  
でジェネシスブロックが初期化される。

`geth --dev`  
で最大1GBとなるDAGファイルをダウンロードしなくて済む

ジェネシスブロックにウォレットと残高を指定しておくとウォレットにethが入ったネットワークから始まる(単位はwei)  
```
"alloc": {
    "<your account address e.g. 0x1fb891f92eb557f4d688463d0d7c560552263b5a>": {
        "balance": "10000000000000000000"
    }
}
```

基本的に開発中は
`geth --networkid 123 --dev console`
でいい  
"localhost:8584"でアクセスできるはず

## IPCとRPCの違い
###IPC
IPCはエンドポイントが geth.ipcになっている。
単純にプロセス間でのデータのやりとり。

### RPC
JSON-RPCで、APIを呼び出す。
JSONのデータをPOSTすればそれに応じたデータが帰ってくる。
RPCはエンドポイントがネットワークを介する。

wallet idや残高を照会するのに使う。



# web3.py
## web3.pyのインストール
`pip install web3`

##
https://github.com/pipermerriam/web3.py


## django+gethでウォレットを作成する
geth.ipc経由でアカウントの作成。  
IPC経由でのみクライアント作成可能。他パイプソケット通信可能。  
geth.ipcはローカルに保存されている(OSXなら"~/Library/geth.ipc")  

## django+gethで残高を照会
gethRPC経由でその他の処理を行う。  
gethRPC APIではブロックパラメーター、ウォレット残高、トランザクションの発行やカウント等ができる。  
JSON-APIはJSONエンドポイントにリクエストを送ることで使える。curlでもいい。  
ブロックチェーン上にスマートコントラクト実装していればアクセスできる。  

たぶん、@require_postのところにpassphraseを受け取ってnewAccountするだけ。  
あとはそのウォレットをデータベースに格納するなり。  

## Python3+DjangoでgethにIPC接続をおこなう
```
from web3 import Web3, KeepAliveRPCProvider, IPCProvider 
web3 = Web3(KeepAliveRPCProvider(host = 'localhost', port = '8545'))
ipcweb3 = Web3(IPCProvider())
print (ipcweb3.personal.newAccount(input()))
```






``from web3 import Web3, KeepAliveRPCProvider, IPCProvider``  
Web3.py, KeepAliveRPCProvide, IPCProvideをインポート
Web3を介してgethのRPCのためにインポートする
IPCProvideは同様にIPC

``web3 = Web3(KeepAliveRPCProvider(host='localhost', port='8545'))``  
   web3 RPC接続のオブジェクト代入 JAVASCRIPTだと newになる。
   RPCだとアカウント作成できないためipcも利用。

``web3ipc = Web3(IPCProvider())``  
   ipcを指定する。

``print (web3ipc.personal.newAccount("適当なPASSPHRASE"))``  
   walletのIDを出力。
   gethが起動してない場合はfile not foundのエラーが出る。



参考:http://qiita.com/hshimo/items/8b69975d40466022f278
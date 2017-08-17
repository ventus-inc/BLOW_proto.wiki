# Ethウォレットのpython3+djangoでの発行
参考:http://qiita.com/hshimo/items/8b69975d40466022f278

## とりあえずやってみる場合
1. ターミナル二つ開く
1. ターミナル1で`brew tap ethereum/ethereum`
1. `brew install ethereum`
1. `geth --rpc --rpcapi "personal" --dev --networkid 123 console`
1. ここからターミナル2　`pip install web3`
1. `python ethwalletmake.py  `
```
########ethwalletmake.py#########
from web3 import Web3, KeepAliveRPCProvider, IPCProvider 
web3 = Web3(KeepAliveRPCProvider(host = 'localhost', port = '8545'))
ipcweb3 = Web3(IPCProvider())
print (ipcweb3.personal.newAccount(input()))
```



## Ethウォレット作成について  
ethereum+Python のウォレット生成手段
* pyethappからcreate wallet
* pyethereum
* Web3.py + gethを使う

今回はweb3.pyを使った方法でウォレットを作成する。

# geth
## gethインストール
```
brew tap ethereum/ethereum
brew install ethereum
```

## gethクライアントでできること
`geth help`  
ヘルプ表示。いつもの。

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

`geth --netowrokid 12345`  
1=Frontier, 2=Morden (disused), 3=Ropsten, 4=Rinkeby  
3,4がtestnet    
他の数字はローカルになる

`geth --rpc`  
RPCサーバーがオンで起動する  

`geth --rpcapi "admin,debug,miner,personal,txpool"`  
RPCの各機能を個別で呼び出す。--rpcとセットで用いる。
[各機能の一覧](https://github.com/ethereum/go-ethereum/wiki/Management-APIs#list-of-management-apis)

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
`geth --rpc --rpcapi "personal" --dev --networkid 123 console`
でいい  
personal以外の機能も必要になったら随時 `--rpcapi`　を変える
デフォルトなら'"localhost:8584"'でアクセスできるはず  

## IPCとRPCの違い
### IPC
IPCはエンドポイントが `geth.ipc`になっている。
単純にプロセス間でのデータのやりとり。

### RPC
JSON-RPCで、APIを呼び出す。
JSONのデータをPOSTすればそれに応じたデータが帰ってくる。
RPCはエンドポイントがネットワークを介する。  

# web3.py
## web3.py
web3.pyはjsのweb3.jsのpythonバージョン  
[リファレンス](http://web3py.readthedocs.io/en/latest/)  
[github](https://github.com/pipermerriam/web3.py)

## web3.pyのインストール
`pip install web3`

## web3.pyの使い方  
`from web3 import Web3, KeepAliveRPCProvider, IPCProvider`でweb3.pyとRPC,IPC接続を行うためのモジュールのインポート


### PythonでRPC接続、IPC接続を行う場合

```
from web3 import Web3, KeepAliveRPCProvider, IPCProvider 
web3 = Web3(KeepAliveRPCProvider(host = 'localhost', port = '8545'))
ipcweb3 = Web3(IPCProvider())
print (ipcweb3.personal.newAccount(input()))
```

RPC接続を行う  
`web3 = Web3(KeepAliveRPCProvider(host='localhost', port='8545'))`

IPC接続を行う  
`web3 = Web3(IPCProvider())`

参考:http://web3py.readthedocs.io/en/latest/web3.personal.html
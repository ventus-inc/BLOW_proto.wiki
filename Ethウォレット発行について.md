# Ethウォレットのpython3+djangoでの発行

## Ethウォレット作成について  
ethereum+Python のウォレット生成手段
* pyethappからcreate wallet
* pyethereum
* Web3.pyからサーバーのgethを使う

があるが、今回はweb3.pyを使った方法でウォレットを作成する。

## gethクライアントでできること

gethクライアントを使う。  
メリットはドキュメントが豊富。  
gethはオプションでネットワークを指定できる。  

geth.ipc経由でアカウントの作成。  
IPC経由でのみクライアント作成可能。他パイプソケット通信可能。  
geth.ipcはローカルに保存されている(OSXなら"~/Library/geth.ipc")  

gethRPC経由でその他の処理を行う。  
gethRPC APIではブロックパラメーター、ウォレット残高、トランザクションの発行やカウント等ができる。  
JSON-APIはJSONエンドポイントにリクエストを送ることで使える。curlでもいい。  
ブロックチェーン上にスマートコントラクト実装していればアクセスできる。まだ早う。  

たぶん、@require_postのところにpassphraseを受け取ってnewAccountするだけ。  
あとはそのウォレットをデータベースに格納するなり。  

なぜか全然分散されてないので、間違ってるのじゃないかと心配になる(valuもだけど)。  
ローカルでgethが実行されて、ローカルでアドレス作ってデータベースに入れている。  


## Python3+DjangoでgethにIPC接続をおこなう
```
from web3 import Web3, KeepAliveRPCProvider, IPCProvider 
#web3 = Web3(KeepAliveRPCProvider(host = 'localhost', port = '8545'))
web3 = Web3(IPCProvider())
print (web3.personal.newAccount(input()))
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


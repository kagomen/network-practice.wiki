- ルーター（RT）ネットワークとネットワークを接続する
- ルーティングテーブルを参照して経路を決定する

- PCは、外部ネットワークに接続するときの接続先として、デフォルトゲートウェイにIPアドレスを設定する（2台分）
- RTに、上記で設定したIPアドレスを設定する（2台分）
```
Router>enable 
Router#configure terminal 
Router(config)#interface gigabitEthernet 0/0 // これから設定するRTインターフェースを指定
Router(config-if)#ip address 192.168.1.254 255.255.255.0 // 上記で指定したRTインターフェースにIPアドレスを設定
Router(config-if)#no shutdown // RTインターフェースのポート開放。PC-SWはデフォルトで開通しているが、PC-RTはコマンドで開通させる必要がある
```

※ 1回目の通信はARPの影響で失敗する

- `show ip route`: ルーティングテーブルを参照する
<img width="910" height="372" alt="スクリーンショット 2025-09-03 001658" src="https://github.com/user-attachments/assets/a72b371e-dfda-4be4-ac16-0bf17e3bd701" />
- パケットトレーサーでPCとSW（Switch）を接続するには、ストレートケーブルを選択する
- SWは、同一ネットワークの機器を接続する
- SWは、自分が担当するMACアドレス情報をまとめたテーブルを作成する

```
Switch> enable
Switch# show mac-address-table


          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----

   1    0010.1131.046a    DYNAMIC     Fa0/1
   1    00e0.b07d.484a    DYNAMIC     Fa0/2
```

- フラッティング
  - SWは、MACアドレステーブルが存在しないときは、フラッティング（送信元以外のMACアドレスすべてに送信する）を行う。
  - フラッティング後、テーブルにMACアドレスが登録されれば、2回目以降はそのテーブルデータを元に送受信を行うので、フラッティングは発生しない。
- `clear mac-address-table`
  - MACアドレステーブルを削除する
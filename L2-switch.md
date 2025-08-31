PCとSW（Switch）を接続するには、ストレートケーブルを選択する
SWは、自分が担当するMACアドレス情報をまとめたテーブルを作成する

```
Switch>enable
Switch#show mac-address-table


          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----

   1    0010.1131.046a    DYNAMIC     Fa0/1
   1    00e0.b07d.484a    DYNAMIC     Fa0/2
```

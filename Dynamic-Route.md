障害時などに、接続経路を事前に設定したものに自動で切り替えてくれる

```
enable
configure terminal
router ospf 1 // ospfを有効化
network 192.168.1.0 0.0.0.255 area 0
network 192.168.2.0 0.0.0.255 area 0
network 192.168.3.0 0.0.0.255 area 0
end
conf t
interface fastEthernet 0/1
ip ospf cost 10 // 障害用ルートのコストを大きくして、障害用ではないルートが優先して使われるようにする
end
show ip route
```

OはOSPF

<img width="838" height="150" alt="スクリーンショット 2025-09-04 020052" src="https://github.com/user-attachments/assets/a6ab418e-2461-4acd-84ef-19f827758047" />

## 障害再現

```
enable
configure terminal
shutdown
interface fastEthernet 0/0 // ルーターストップするRTインターフェースを選択

no shutdown // 再開
```
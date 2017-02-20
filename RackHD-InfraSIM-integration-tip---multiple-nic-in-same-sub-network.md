The 3 yellow(as below) NIC in InfraSIM OVA will share the same MAC in RackHD OVA’s “arp -a”.

RackHD OVA NIC (control network) <--> vSphere vSwtich <--> both InfraSIM OVA NIC 2(vBMC) and NIC 3 (br0 and QEMU NIC1) and NIC 4(br1 and QEMU NIC2)

Which causes problem to RackHD,  any BMC relevant operation (example: power cycle) will encounter error :  
``` 
NotFoundError: Lookup Record Not Found (macAddressToIp)
```
 
Like below, 3 IP shares on same MAC.The 3 IP are InfraSIM OVA’s   br0, br1, ens192.
```
# arp -a
? (172.31.128.2) at 00:50:56:bc:4a:85 [ether] on ens33
? (172.31.128.4) at 00:50:56:bc:4a:85 [ether] on ens33
? (172.31.128.3) at 00:50:56:bc:4a:85 [ether] on ens33
```


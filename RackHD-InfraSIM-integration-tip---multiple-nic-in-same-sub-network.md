The 3 yellow(as below) NIC in InfraSIM OVA will share the same MAC in RackHD OVA’s “arp -a”.

RackHD OVA NIC (control network) <--> vSphere vSwtich <--> both InfraSIM OVA NIC 2(vBMC) and NIC 3 (br0 and QEMU NIC1) and NIC 4(br1 and QEMU NIC2)

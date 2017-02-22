Two method to create a bridge:
- Create in commandline by `brctl`
- Edit `/etc/network/interfaces` and give control to OS

# Create in commandline by `brctl`

    sudo apt-get install bridge-utils
    brctl addbr &lt; bridge name &gt;
    brctl addif &lt; bridge name &gt; &lt; nic interface &gt;
    brctl setfd &lt; bridge name &gt; 0
    brctl sethello &lt; bridge name &gt; 1
    brctl stp &lt; bridge name &gt; no
    ifup &lt; bridge name &gt;

**Note:** When creating bridge for InfraSIM, the current network connectivity will be disconnected.

# Edit network interface
The file location is usually `/etc/network/interfaces`, you can refer to below example to define your bridge:

    auto ens192
    iface ens192 inet static
    address 0.0.0.0
    post-up ifconfig ens192 promisc

    auto br0
    iface br0 inet dhcp
    bridge_ports ens192
    bridge_fd 0
    bridge_hello 1
    bridge_stp off

Be careful about the line `post-up ifconfig ens192 promisc`, it makes PXE packet possible to go through ens192 and finally reach qemu.
After you've written this file, run following command to restart your network:

    sudo /etc/init.d/networking restart

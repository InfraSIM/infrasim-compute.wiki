* sudo apt-get install bridge-utils
* brctl addbr &lt; bridge name &gt;
* brctl addif &lt; bridge name &gt; &lt; nic interface &gt;
* brctl setfd &lt; bridge name &gt; 0
* brctl sethello &lt; bridge name &gt; 1
* brctl stp &lt; bridge name &gt; no
* ifup &lt; bridge name &gt;

**Note:** When creating bridge for InfraSIM, the current network connectivity will be disconnected.
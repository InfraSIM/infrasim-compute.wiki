## How to create bridge for InfraSIM

Use brctl command to create a bridge

* brctl addbr &lt;bridge name&gt;
* brctl addif &lt;bridge name&gt; &lt;NIC interface&gt;
* brctl setfd &lt;bridge name&gt; 1
* brctl sethello &lt;bridge name&gt; 1
* brctl stp &lt;bridge name&gt; no
* ifup &lt;bridge name&gt;

**Note:** When creating the bridge, the current network will be disconnected.
1. brctl addr &lt; bridge name &gt;
2. brctl addif &lt; bridge name &gt; &lt; nic interface &gt;
3. brctl setfd &lt; bridge name &gt; 0
4. brctl sethello &lt; bridge name &gt; 1
5. brctl stp &lt; bridge name &gt; no
6. ifup &lt; bridge name &gt;
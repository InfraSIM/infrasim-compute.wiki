# Tips on booting ESXI in InfraSIM:

- You can download ESXI image from official VMWare site.
- For YML configuration. Refer to http://infrasim.readthedocs.io/en/latest/configuration.html. 
  Pay special attention to below options in YML file. The `memory` is suggested to be greater than 4096. The `features` should be set to `+vmx` as below:

      compute:
        cpu: 
            features: +vmx

  For `networks` section, If `network_mode` is set to `bridge`, `device` should be set according to actual virtual nic type. If `network_mode` is set to `nat`, `device` should be set to `e1000`:


      compute:
        networks:
            -
                device: e1000
                network_mode: nat
  Set the bootable drive file to path to ESXI image in local VM to run InfraSIM in, and set boot index to that drive device.
 
  We will add support to boot a bootable drive under lsisas3008 controller in future. But it's not supported currently.
- Check module parameters in VM. The `/sys/module/kvm/parameters` must be `1` or `Y`. For Intel processor, `/sys/module/kvm_intel/parameters` must be `1` or `Y`. For AMD processor `/sys/module/kvm_intel/parameters` must be `1` or `Y`.
- Set Promiscuous Mode to accept. To do this, in VSphere Client, open the Configuration tab of the underlying hypervisor hosting VM running InfraSIM inside, and select Networking. Then click Properties of the vSwitch, choose port group, edit, security, tick the checkbox to override setting and select Accept.
- Start InfraSIM. It should be able to boot ESXI.


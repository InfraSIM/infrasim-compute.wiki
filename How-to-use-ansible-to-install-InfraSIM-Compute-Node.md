Prerequisite:
=============

* Physcial or Virtual machine with Ubuntu 16.04 64-bit Linux running. 
  https://cloud-images.ubuntu.com/releases/16.04/release/ contains most images if you'd like to start from virtual machines.

* Ansible with version number higher than 2.0.0

  use below command to update ansible:

  ```
  sudo pip install --upgrade ansible
  ```

* sshpass if requiring user/password explicitly to control managed node from ansible managing node

  ```
  sudo apt-get update
  sudo apt-get install sshpass
  ``` 

Steps:
======

1. Install infrasim-compute with ansible-playbook 

   ```
   ansible-playbook /path/to/infrasim-compute.yml
   ```

2. Change InfraSIM node type
   
   ```
   ansible testcompute -b -m shell -a "sed -i 's/^\(type: \).*/\1dell_r630/' /usr/local/infrasim/etc/infrasim.yml" 
   ```

   __Note__: you change dell_r630 to any node type you would like to.

3. Stop InfraSIM node
   
   ```
   ansible testcompute -b -m shell -a "infrasim-main stop"
   ```

4. Start InfraSIM node
   
   ``` 
   ansible testcompute -b -m shell -a "setsid infrasim-main start"
   ```

------
infrasim-compute.yml
===

```
---
- name: Virtual Node for InfraSIM
  hosts: testcompute
  become: true
  vars:
      source_repo: https://github.com/InfraSIM/infrasim-compute.git

  tasks:
     - name: Install dependencies for InfraSIM
       apt: name={{ item }} state=latest
       with_items:
           - python-pip
           - libpython-dev
           - libssl-dev

     - name: Upgrade pip nad install setuptools
       pip: name={{ item }} state=latest
       with_items:
           - pip
           - setuptools

     - name: Download infrasim-compute source code
       git: repo={{ source_repo }} dest={{ ansible_env.HOME }}/infrasim-compute update=no

     - name: Install Requirements
       pip: chdir={{ ansible_env.HOME }}/infrasim-compute requirements=requirements.txt

     - name: Install InfraSIM from source
       shell: python setup.py install chdir={{ ansible_env.HOME }}/infrasim-compute

     - name: Init InfraSIM Service
       shell: setsid infrasim-init


     - name: Start InfraSIM Service
       shell: setsid infrasim-main start
```

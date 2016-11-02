Prerequisite:
=============

Ansible with version number higher than 2.0.0

use below command to update ansible:

'''
pip install --upgrade ansible
'''


Steps:
===

1. Install infrasim-compute with ansible-playbook 
   <pre><code> ansible-playbook /path/to/infrasim-compute.yml </code></pre>
2. Change InfraSIM node type
   <pre><code> ansible testcompute -b -m shell -a "sed -i 's/^\(type: \).*/\1dell_r630/' /usr/local/infrasim/etc/infrasim.yml" </code></pre>
   __Note__: you change dell_r630 to any node type you would like to
3. Stop InfraSIM node
   <pre><code> ansible testcompute -b -m shell -a "infrasim-main stop" </code></pre>
4. Start InfraSIM node
   <pre><code> ansible testcompute -b -m shell -a "setsid infrasim-main start" </code></pre>

------
infrasim-compute.yml
===

<pre><code>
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
</code></pre>
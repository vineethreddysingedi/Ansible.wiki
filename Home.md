Installing/Upgrading Java8 in CM environment

---
- hosts: all
  remote_user: root
  sudo: yes
  vars:
    download_url: http://download.oracle.com/otn-pub/java/jdk/8u161-b12/2f38c3b165be4555a1fa6e98c45e0808/jdk-8u161-linux-x64.tar.gz
    download_folder: /opt
    java_name: "{{download_folder}}/jdk1.8.0_161"
    java_archive: "{{download_folder}}/jdk-8u161-linux-x64.tar.gz"


  tasks:
  - name: Download Java
    command: "wget -q -O {{java_archive}} --no-check-certificate --no-cookies --header 'Cookie: oraclelicense=accept-securebackup-cookie' {{download_url}} creates={{java_archive}}"

  - name: Unpack archive
    command: "tar -zxf {{java_archive}} -C {{download_folder}} creates={{java_name}}"

  - name: Fix ownership
    file: state=directory path={{java_name}} owner=root group=root recurse=yes

  - name: Make Java available for system
    command: 'alternatives --install "/usr/bin/java" "java" "{{java_name}}/bin/java" 2000'

  - name: set Java path 
    command: 'alternatives --set "java" "{{java_name}}/bin/java" '
  
  - name: Ansible blockinfile insertafter and insertbefore
    blockinfile:
      dest: ~/.bashrc
      block: |
        export JAVA_HOME=/opt/jdk1.8.0_161
        export PATH=$PATH:/opt/jdk1.8.0_161/bin
      insertafter: alias.*
    
  - name: Clean up
    file: state=absent path={{java_archive}}

  - name: Ansible blockinfile insertafter and insertbefore
    blockinfile:
      dest: /etc/default/cloudera-scm-server
      block: |
        export JAVA_HOME=/opt/jdk1.8.0_161
        export PATH=$PATH:/opt/jdk1.8.0_161/bin
      insertafter: “java options

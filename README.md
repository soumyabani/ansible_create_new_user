
---
Setting up `gamma` User on EC2 Servers Using Ansible

## Overview

This Ansible playbook automates the setup of a new user `gamma` on remote EC2 servers (`alpha` and `beta`). The playbook ensures:

* Creation of the user `gamma` with a secure password
* Setup of `.ssh` directory and copying of the public SSH key
* Creation of a shared directory `/dandelion`
* Enforcement of **public-key-only SSH authentication**
* Restarting SSH service to apply changes

**Tools Used:**

* **Ansible** – for automation
* **AWS EC2** – for host servers
* **Ubuntu/Debian** – as the operating system on the servers

---

## Prerequisites

1. Ansible installed on the control machine (local Ubuntu system).
2. EC2 instances (`alpha` and `beta`) running Ubuntu/Debian.
3. SSH access to the EC2 instances.
4. Public/private key pair for `gamma` user.

---

## Inventory Example

`inventory.ini`:

```ini
[myservers]
alpha ansible_host=<alpha_public_ip> ansible_user=admin ansible_ssh_private_key_file=./my-aws-key.pem
beta  ansible_host=<beta_public_ip> ansible_user=admin ansible_ssh_private_key_file=./my-aws-key.pem
```

---

## Playbook

`setup_gamma.yml`:

```yaml
---
- name: Setting up gamma user on alpha and beta
  hosts: myservers
  become: yes
  vars:
    gamma_password: "{{ 'delta' | password_hash('sha512') }}"  

  tasks:
    - name: Creating the user gamma with password
      user:
        name: gamma
        password: "{{ gamma_password }}"
        shell: /bin/bash
        create_home: yes

    - name: Create .ssh directory for gamma
      file:
        path: /home/gamma/.ssh
        state: directory
        owner: gamma
        group: gamma
        mode: '0700'

    - name: Copy gamma's public SSH key to destination
      copy:
        src: ./gamma.pub
        dest: /home/gamma/.ssh/authorized_keys
        owner: gamma
        group: gamma
        mode: '0600'

    - name: Make sure /dandelion exists and gamma can use it
      file:
        path: /dandelion
        state: directory
        owner: gamma
        group: gamma
        mode: '0755'

    - name: Permit only public key authentication in SSH
      lineinfile:
        path: /etc/ssh/sshd_config
        regexp: '^PasswordAuthentication'
        line: 'PasswordAuthentication no'
        state: present
        backup: yes

    - name: Ensure PubkeyAuthentication is enabled
      lineinfile:
        path: /etc/ssh/sshd_config
        regexp: '^PubkeyAuthentication'
        line: 'PubkeyAuthentication yes'
        state: present

    - name: Restart SSH service
      service:
        name: sshd
        state: restarted
```

---

## How to Run

```bash
# Test connectivity and SSH access
ansible -i inventory.ini all -m ping

# Run the playbook
ansible-playbook -i inventory.ini setup_gamma.yaml
```

---

## Verify Results

1. **Login as gamma user using the private key:**

```bash
ssh -i gamma_key gamma@<alpha_public_ip>
ssh -i gamma_key gamma@<beta_public_ip>
```

2. **Check `/dandelion` permissions:**

```bash
ls -ld /dandelion
```


---

## Screenshots

* **Successful playbook run:**
  *\<img width="1802" height="884" alt="image" src="https://github.com/user-attachments/assets/5ce2b20c-eb4f-41f2-9cf9-7425e8319f7d" />
*

* **Login as gamma user:**
  *\<img width="1332" height="234" alt="image" src="https://github.com/user-attachments/assets/2ac6b1c5-1953-4aca-a353-d742de2ddedf" />
*

* **Directory `/dandelion` check:**
  *\<img width="1329" height="190" alt="image" src="https://github.com/user-attachments/assets/ea7a9e53-8324-4162-930b-66aeb32cafe6" />
*


---

# Multi-Node Configuration Management with Ansible on Ubuntu EC2

> **Draft status:** these steps come from the assignment and have not been confirmed by a real run. Remove this note after you run them and add your screenshots.

## Overview

An Ansible project that configures two web servers from one control node. A custom role named `webserver` installs Nginx on both targets and deploys a web page that shows each server's name and IP address.

### Flow

```
Control node -> SSH -> target1, target2 -> webserver role -> Nginx serves a custom page
```

## Architecture

```
Windows laptop (MobaXterm)
        |
        |  SSH (port 22)
        v
Control node (Ansible installed here only)
   - inventory.ini, site.yml, roles/webserver
        |
        |  SSH (key-based login)
        +---------------------+
        v                     v
   target1                target2
   Nginx (port 80)        Nginx (port 80)
        ^                     ^
        +----- Web browser ---+
```

**Demo values.** Replace these prompts and IP addresses with your own.

| Server | Demo shell prompt | Demo public IP |
|--------|-------------------|----------------|
| Control node | `ubuntu@ip-172-31-41-189` | `203.0.113.10` |
| target1 | `ubuntu@ip-172-31-10-11` | `203.0.113.11` |
| target2 | `ubuntu@ip-172-31-10-12` | `203.0.113.12` |

## Tech Stack

| Area | Technology |
|------|------------|
| Cloud | AWS EC2 (3 instances, Ubuntu 24.04 LTS), Security Groups |
| Automation | Ansible |
| Web server | Nginx |
| Templating | Jinja2 |
| Server access | OpenSSH, MobaXterm |

## Repository Structure

```
ansible-project/
├── inventory.ini
├── site.yml
├── roles/
│   └── webserver/
│       ├── tasks/main.yml
│       ├── templates/index.html.j2
│       └── handlers/main.yml
├── screenshots/
├── .gitignore
└── README.md
```

`ansible-galaxy` also creates other role folders. This project edits only the three shown.

## Implementation Summary

1. **Servers:** launch one control node and two targets, with ports 22 and 80 allowed.
2. **Installation:** install Ansible on the control node only.
3. **Access:** set up SSH key login from the control node to both targets.
4. **Inventory:** list both targets in a `webservers` group.
5. **Role:** create the `webserver` role with tasks, a template and a handler.
6. **Run and check:** run `site.yml`, then open both targets in a browser.

## Security Practices

- Login uses an SSH key pair. Only the public key is copied to the targets.
- `.gitignore` excludes private keys (`*.pem`, `id_ed25519*`) and `*.retry` files.

---

## Commands

### Stage 1: Launch the servers (AWS Console)

| Setting | Value |
|---------|-------|
| Instances | 3 |
| AMI | Ubuntu 24.04 LTS |
| Instance type | `t2.micro` (or the free tier type your account offers) |
| Security group | SSH (22) and HTTP (80) |
| Key pair | Your `.pem` file, used to log in from MobaXterm |

### Stage 2: Install Ansible (control node)

```bash
ubuntu@ip-172-31-41-189:~$ sudo apt update              # refreshes the package list
ubuntu@ip-172-31-41-189:~$ sudo apt install -y ansible  # installs Ansible
ubuntu@ip-172-31-41-189:~$ ansible --version            # confirms the installation
```

### Stage 3: Set up key-based SSH login

**Control node:** create a key pair so Ansible can log in without a password.

```bash
ubuntu@ip-172-31-41-189:~$ ssh-keygen -t ed25519 -N "" -f ~/.ssh/id_ed25519   # creates the key pair
ubuntu@ip-172-31-41-189:~$ cat ~/.ssh/id_ed25519.pub                          # shows the public key; copy the whole line
```

**target1 and target2 (run on both):** allow that key to log in.

```bash
ubuntu@ip-172-31-10-11:~$ mkdir -p ~/.ssh && chmod 700 ~/.ssh                  # creates a private SSH folder
ubuntu@ip-172-31-10-11:~$ echo "<public key line>" >> ~/.ssh/authorized_keys   # adds the control node's key
ubuntu@ip-172-31-10-11:~$ chmod 600 ~/.ssh/authorized_keys                     # limits access to the owner
```

**Control node:** test the login.

```bash
ubuntu@ip-172-31-41-189:~$ ssh ubuntu@203.0.113.11   # type yes the first time, then exit
ubuntu@ip-172-31-10-11:~$ exit
ubuntu@ip-172-31-41-189:~$ ssh ubuntu@203.0.113.12   # same check for target2
ubuntu@ip-172-31-10-12:~$ exit
```

### Stage 4: Create the project and inventory

```bash
ubuntu@ip-172-31-41-189:~$ mkdir -p ~/ansible-project/roles   # project folder with a roles folder
ubuntu@ip-172-31-41-189:~$ cd ~/ansible-project
ubuntu@ip-172-31-41-189:~/ansible-project$ vim inventory.ini  # lists the servers to manage
```

`inventory.ini`:

```ini
[webservers]
target1 ansible_host=203.0.113.11
target2 ansible_host=203.0.113.12

[webservers:vars]
ansible_user=ubuntu
```

```bash
ubuntu@ip-172-31-41-189:~/ansible-project$ ansible webservers -i inventory.ini -m ping   # expect "pong" from both
```

### Stage 5: Create the role

```bash
ubuntu@ip-172-31-41-189:~/ansible-project$ ansible-galaxy init roles/webserver         # creates the role folders
ubuntu@ip-172-31-41-189:~/ansible-project$ vim roles/webserver/tasks/main.yml          # steps to run
```

`roles/webserver/tasks/main.yml`:

```yaml
---
- name: Update apt cache
  apt:
    update_cache: yes

- name: Install Nginx web server
  apt:
    name: nginx
    state: present

- name: Ensure Nginx service is started and enabled
  service:
    name: nginx
    state: started
    enabled: yes

- name: Deploy custom dynamic index.html page
  template:
    src: index.html.j2
    dest: /var/www/html/index.nginx-debian.html
    owner: root
    group: root
    mode: '0644'
  notify: Restart Nginx
```

```bash
ubuntu@ip-172-31-41-189:~/ansible-project$ vim roles/webserver/templates/index.html.j2   # web page template
```

`roles/webserver/templates/index.html.j2`:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Welcome to Ubuntu &amp; Ansible!</title>
</head>
<body style="font-family: Arial; text-align: center; margin-top: 50px; background-color: #f4f4f4;">
    <div style="background: white; padding: 40px; display: inline-block; border-radius: 8px; box-shadow: 0px 0px 10px rgba(0,0,0,0.1);">
        <h1 style="color: #DD6B20;">Managed by Ansible Role!</h1>
        <p>Successfully deployed to host: <strong>{{ inventory_hostname }}</strong></p>
        <p>Target IP Address: <strong>{{ ansible_facts['default_ipv4']['address'] | default('N/A') }}</strong></p>
    </div>
</body>
</html>
```

```bash
ubuntu@ip-172-31-41-189:~/ansible-project$ vim roles/webserver/handlers/main.yml   # restart step
```

`roles/webserver/handlers/main.yml`:

```yaml
---
- name: Restart Nginx
  service:
    name: nginx
    state: restarted
```

### Stage 6: Create and run the playbook

```bash
ubuntu@ip-172-31-41-189:~/ansible-project$ vim site.yml   # connects the role to the servers
```

`site.yml`:

```yaml
---
- name: Configure Ubuntu Web Servers via Roles
  hosts: webservers
  become: yes
  roles:
    - webserver
```

```bash
ubuntu@ip-172-31-41-189:~/ansible-project$ ansible-playbook -i inventory.ini site.yml --syntax-check   # checks for typing mistakes
ubuntu@ip-172-31-41-189:~/ansible-project$ ansible-playbook -i inventory.ini site.yml                  # runs the role
```

Expected result: the recap shows `failed=0` for both targets, with `changed` above 0 on the first run.

---

## Validation

Open each target's public IP in a browser:

```
http://203.0.113.11
http://203.0.113.12
```

Each page should show its own host name (`target1` or `target2`).

Add these screenshots to the `screenshots/` folder:

1. The `ansible-playbook` output, showing the `changed=` values and `failed=0`.
2. The custom page on target1 and on target2.

---

## Remember

1. **Remember: run Ansible commands on the control node only.** Ansible is not installed on the targets.
2. **Remember: use `http://`, not `https://`.** This project does not set up HTTPS.
3. **Remember: allow port 80.** Without it the playbook can succeed while the page does not load.
4. **Remember: public IPs change after a stop and start.** Update `inventory.ini` with the new ones.
5. **Remember: the page shows the private IP.** Ansible reads the address from the server's network interface, so it differs from the address in the browser.
6. **Remember: do not overwrite an existing SSH key.** If `ssh-keygen` asks to overwrite, answer `n`.
7. **Remember: check for an existing `ansible-project` folder.** If it holds earlier work, use a different folder name.

---

## Key Concepts

- **Control node and managed node:** Ansible runs on the control node and configures managed nodes over SSH.
- **Inventory:** the file that lists and groups the servers.
- **Role:** a standard folder layout that packages tasks, templates and handlers.
- **Playbook:** a YAML file that says which roles or tasks run on which servers.
- **Template:** a `.j2` file whose variables are filled in for each server.
- **Handler:** a task that runs only when another task reports a change and notifies it.
- **Idempotency:** running the playbook again changes nothing that is already correct.

## Scope

- Three EC2 instances: one control node and two targets.
- Plain HTTP with one static page per server.
- A static inventory file, updated by hand.

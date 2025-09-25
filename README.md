# Ansible Refactoring and Static Assignment Project

## Project Overview
This project demonstrates the refactoring of Ansible playbooks using static assignments and the implementation of a complete CI/CD pipeline with Jenkins automation. The project evolves from a simple single-file playbook approach to a sophisticated, modular, and reusable infrastructure-as-code solution.

## Architecture Components
- **Jenkins CI/CD Server** - Automation and artifact management
- **Ansible Configuration Management** - Infrastructure as Code
- **UAT Web Servers** - 2 RHEL 8 instances for testing
- **Static Assignments** - Modular playbook organization
- **Webserver Role** - Reusable Apache configuration


## Implementation Steps

### Step 1: Refactor Ansible Code with Static Assignments

#### 1.1 Create Static Assignments Structure
The first step involves organizing our Ansible code by moving from a single playbook approach to a modular static assignments structure.

```bash
# Create static-assignments directory
mkdir static-assignments

# Move existing common.yml to static-assignments
mv playbooks/common.yml static-assignments/
```

#### 1.2 Create Site.yml Entry Point
Create the main entry point for all playbook configurations:

```yaml
# playbooks/site.yml
---
- hosts: all
- import_playbook: ../static-assignments/common.yml
```


#### 1.3 Create Wireshark Deletion Playbook
Since Wireshark was previously installed, create a playbook to remove it:

![Common Delete YAML Configuration](screenshots/common-delete.yml-config-Screenshot.png)

#### 1.4 Update Site.yml for Wireshark Deletion
```yaml
# playbooks/site.yml
---
- hosts: all
- import_playbook: ../static-assignments/common-del.yml
```

#### 1.5 Execute Wireshark Deletion
```bash
cd /home/ubuntu/ansible-config-mgt/
ansible-playbook -i inventory/dev.yml playbooks/site.yml
```

![Confirming Wireshark Deletion](screenshots/confirming%20wireshark-deletion-on-websever-Screenshot%20.png)

### Step 2: Configure Jenkins for Artifact Management

#### 2.1 Install Copy Artifact Plugin
Install the Copy Artifact plugin in Jenkins to enable artifact copying between jobs.

![Copy Artifact Plugin Download Success](screenshots/copy-artifact-plugging-download-success-Screenshot.png)

#### 2.2 Create Save Artifacts Job
Create a new Jenkins freestyle project named `save_artifacts`:

**Job Configuration:**
- **Project Name**: save_artifacts
- **Description**: Save artifacts from ansible-config-mgt builds
- **Build Triggers**: Build after other projects are built
- **Projects to watch**: ansible-deployment
- **Trigger condition**: Stable builds only

![Configuring New Job](screenshots/configuring%20new%20job-Screenshot%20.png)

#### 2.3 Configure Copy Artifacts Build Step
**Build Steps Configuration:**
- **Build Step**: Copy artifacts from another project
- **Project name**: ansible-deployment
- **Which build**: Latest successful build
- **Artifacts to copy**: `**` (all files)
- **Target directory**: `/home/ubuntu/ansible-config-mgt-artifact/$BUILD_NUMBER`

---

### Step 3: Launch UAT Environment

#### 3.1 Launch UAT Web Servers
Launch 2 fresh RHEL 8 EC2 instances for the UAT environment:
- **web1-UAT**: 172.31.35.153
- **web2-UAT**: 172.31.35.251

![AWS Console UAT Servers](screenshots/aaws-console-of-uat-servers-Screenshot%20.png)

#### 3.2 Configure UAT Inventory
Create inventory file for UAT servers:

```yaml
# inventory/uat.yml
[uat-webservers]
web1-uat ansible_host=172.31.35.153 ansible_ssh_user=ec2-user
web2-uat ansible_host=172.31.35.251 ansible_ssh_user=ec2-user

[all:vars]
ansible_ssh_private_key_file=~/.ssh/oregon-keypair.pem
ansible_ssh_common_args='-o StrictHostKeyChecking=no'
```

![UAT Servers IP Configuration](screenshots/uat-servers-IP-configuration-Screenshot%202025-09-24%20084121.png)

#### 3.3 Test UAT Connectivity
```bash
ansible uat-webservers -i inventory/uat.yml -m ping
```

![Successfully Ping UAT Servers](screenshots/successsfully-ping-uat-servers-Screenshot%202025-09-24%20082642.png)

### Step 4: Create Webserver Role

#### 4.1 Create Role Structure
```bash
# Create roles directory structure
mkdir -p roles/webserver/{tasks,handlers,templates,defaults,meta}
```

#### 4.2 Configure Webserver Tasks
```yaml
# roles/webserver/tasks/main.yml
---
- name: install apache
  become: true
  ansible.builtin.yum:
    name: "httpd"
    state: present

- name: install git
  become: true
  ansible.builtin.yum:
    name: "git"
    state: present

- name: clone a repo
  become: true
  ansible.builtin.git:
    repo: https://github.com/anyanpee/Jenkins-CI-CD-Pipeline-for-DevOps-Tooling-Website.git
    dest: /tmp/tooling
    force: yes

- name: copy website files to apache directory
  become: true
  ansible.builtin.copy:
    src: /tmp/tooling/
    dest: /var/www/html/
    remote_src: yes

- name: Start service httpd, if not started
  become: true
  ansible.builtin.service:
    name: httpd
    state: started

- name: Enable httpd service
  become: true
  ansible.builtin.service:
    name: httpd
    enabled: yes
```

#### 4.3 Update Ansible Configuration
```ini
# ansible.cfg
[defaults]
host_key_checking = False
inventory = inventory/dev.yml
remote_user = ec2-user
private_key_file = ~/.ssh/oregon-keypair.pem
timeout = 30
roles_path = ./roles

[ssh_connection]
ssh_args = -o ControlMaster=auto -o ControlPersist=60s -o StrictHostKeyChecking=no

[privilege_escalation]
become = True
become_method = sudo
become_user = root
become_ask_pass = False
```

---

### Step 5: Deploy to UAT Environment

#### 5.1 Create UAT Webservers Playbook
```yaml
# static-assignments/uat-webservers.yml
---
- hosts: uat-webservers
  roles:
     - webserver
```

#### 5.2 Update Site.yml
```yaml
# playbooks/site.yml
---
- hosts: uat-webservers
- import_playbook: ../static-assignments/uat-webservers.yml
```

#### 5.3 Execute UAT Deployment
```bash
ansible-playbook -i inventory/uat.yml playbooks/site.yml
```

![Ansible Apache Git Clone Repo Deployment](screenshots/ansible-apache-git-clone-repo-deployment-to-uat-servers-on-terminal-Screenshot%20.png)

#### 5.4 Verify Apache Service
```bash
ansible uat-webservers -i inventory/uat.yml -m shell -a "systemctl status httpd"
```

![Apache Active in UAT Server](screenshots/apache-active-in-uat-server-Screenshot%20.png)

### Step 6: Jenkins Automation Success

#### 6.1 Verify Jenkins Pipeline
The complete Jenkins automation pipeline should now work:
1. Git push triggers Jenkins build
2. Main ansible project builds successfully
3. Save artifacts job triggers automatically
4. Artifacts copied to designated directory

![Ansible Deployment and Save Artifact Success](screenshots/ansible%20deployment%20and%20save%20artifact%20success%20on%20jenkins-Screenshot%202025-09-24%20074001.png)

### Step 7: Git Workflow with Pull Requests

#### 7.1 Create Feature Branch
```bash
git checkout -b feature/uat-webserver-deployment
git add .
git commit -m "Complete UAT webserver deployment with role-based configuration"
git push origin feature/uat-webserver-deployment
```

#### 7.2 Create Pull Request
Create a pull request on GitHub with detailed description of changes.

![Pull Request](screenshots/pull-request-Screenshot%202025-09-24%20094324.png)

#### 7.3 Merge Pull Request
Review and merge the pull request to main branch.

![Pull Request Merging Success](screenshots/pull%20request-merging%20success-Screenshot%202025-09-24%20094555.png)

### Step 8: Verify Website Deployment

#### 8.1 Access UAT Websites
Access both UAT servers via their public IP addresses:
- `http://[web1-uat-public-ip]/`
- `http://[web2-uat-public-ip]/`

![DevOps Tooling Website Front Page Success](screenshots/devops%20tooling%20website%20front-page%20sucess-Screenshot%202025-09-24%20092922.png)


## Project Benefits

### Scalability
- **Modular Design**: Easy to add new roles and playbooks
- **Reusable Components**: Webserver role can be used across environments
- **Environment Separation**: Clear distinction between dev, staging, and production

### Automation
- **CI/CD Integration**: Seamless Jenkins automation
- **Artifact Management**: Automated build artifact preservation
- **Infrastructure as Code**: Version-controlled infrastructure configuration

### Maintainability
- **Organized Structure**: Clear separation of concerns
- **Documentation**: Self-documenting code with proper naming
- **Version Control**: Complete change tracking and rollback capability


---

## Directory Structure

```
ansible-config-mgt/
├── ansible/
│   ├── inventory/
│   │   ├── dev.yml
│   │   └── uat.yml
│   ├── playbooks/
│   │   └── site.yml
│   ├── roles/
│   │   └── webserver/
│   │       ├── tasks/
│   │       │   └── main.yml
│   │       ├── handlers/
│   │       │   └── main.yml
│   │       ├── templates/
│   │       ├── defaults/
│   │       │   └── main.yml
│   │       └── meta/
│   │           └── main.yml
│   ├── static-assignments/
│   │   ├── common-del.yml
│   │   └── uat-webservers.yml
│   └── ansible.cfg
└── scripts/
    └── deploy.sh
```

---

## Key Achievements

✅ **Ansible Refactoring**: Successfully migrated from single playbook to modular approach
✅ **Static Assignments**: Implemented organized, reusable playbook structure
✅ **Jenkins Integration**: Complete CI/CD pipeline with artifact management
✅ **Role-Based Configuration**: Created reusable webserver role
✅ **UAT Environment**: Successfully deployed and configured 2 web servers
✅ **Website Deployment**: Live DevOps tooling website on UAT servers
✅ **Git Workflow**: Proper branching and pull request process
✅ **Infrastructure as Code**: Complete automation of infrastructure provisioning

---

## Author
Peter Anyankpele

## License
This project is for educational and demonstration purposes.

---

## Next Steps
- Implement database role for complete LAMP stack
- Add monitoring and logging capabilities
- Implement blue-green deployment strategy
- Add automated testing in the CI/CD pipeline

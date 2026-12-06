# DevOps Environment Setup – Installation & Configuration Notes

## 1. Objective

Set up a local DevOps working environment on Windows for AWS and DevOps practicals.

### Tools required

1. IntelliJ IDEA – IDE for editing code and configuration files.
2. AWS CLI – Interact with AWS services through commands.
3. Git – Version control system.
4. Git Bash – Execute Linux-like commands on Windows.
5. Terraform – Infrastructure as Code (IaC) tool.
6. Ansible – Configuration management and automation tool.
7. SSH – Secure authentication for accessing private Git repositories.

---

# 2. Install IntelliJ IDEA

### What is IntelliJ IDEA?

IntelliJ IDEA is an Integrated Development Environment (IDE) used to write, edit, debug and manage application code.

In DevOps, we can use it to:

- Write Terraform configuration files.
- Write Ansible playbooks.
- Edit YAML files.
- Write Python and Shell scripts.
- Manage Git repositories.
- Work with project files.

### Installation steps

1. Visit https://www.jetbrains.com/idea/download/
2. Download IntelliJ IDEA.
3. Run the installer.
4. Complete the installation.
5. Open IntelliJ IDEA.
6. Create a new project or open an existing project.

### Verify installation

Open IntelliJ IDEA and create a sample file:

`main.tf`

Example:

```hcl
terraform {
  required_version = ">= 1.0"
}
```

---

# 3. Install AWS CLI

### What is AWS CLI?

AWS CLI (Command Line Interface) is a tool that allows us to interact with AWS services through terminal commands.

Instead of manually performing operations in the AWS Management Console, we can use AWS CLI commands.

### Common use cases

- Create EC2 instances.
- Create S3 buckets.
- Manage IAM users and roles.
- Configure VPC resources.
- Retrieve CloudWatch metrics.
- Manage AWS infrastructure.

### Installation steps – Windows

1. Visit:

https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html

2. Download the AWS CLI Windows MSI installer.
3. Run the installer.
4. Complete the installation.

### Verify installation

Open PowerShell or Git Bash:

```bash
aws --version
```

Expected output:

```text
aws-cli/2.x.x Python/3.x Windows/...
```

### Configure AWS CLI

Run:

```bash
aws configure
```

It asks for four inputs:

```text
AWS Access Key ID:
AWS Secret Access Key:
Default region name:
Default output format:
```

Example:

```text
AWS Access Key ID: YOUR_ACCESS_KEY
AWS Secret Access Key: YOUR_SECRET_KEY
Default region name: ap-south-1
Default output format: json
```

Important:

Never commit AWS credentials to GitHub.

Prefer IAM Identity Center or another approved short-lived credential mechanism for regular work. Use IAM access keys only when appropriate.

### Verify AWS authentication

```bash
aws sts get-caller-identity
```

This command returns:

- AWS Account ID
- IAM User or Role ARN
- User ID

### Useful AWS CLI commands

```bash
aws ec2 describe-instances

aws s3 ls

aws iam list-users

aws configure list
```

---

# 4. Install Git

### What is Git?

Git is a distributed version control system.

It tracks changes in source code and allows developers to collaborate on projects.

### Why do DevOps engineers use Git?

- Track infrastructure code changes.
- Maintain Terraform configurations.
- Version control Ansible playbooks.
- Store Shell and Python scripts.
- Collaborate with development teams.
- Integrate with CI/CD pipelines.

### Installation steps

1. Visit https://git-scm.com/downloads
2. Download Git for Windows.
3. Run the installer.
4. Complete installation using the default settings.

### Verify Git installation

```bash
git --version
```

Expected output:

```text
git version 2.x.x
```

---

# 5. Install Git Bash

### What is Git Bash?

Git Bash is a command-line environment provided by Git for Windows.

It provides a Bash shell and several Unix-like commands on Windows.

### Why do we use Git Bash?

We can execute commands such as:

```bash
ls
pwd
mkdir
touch
cat
rm
cp
mv
ssh
```

It is useful for practising Linux-like commands and Git operations on Windows.

### Open Git Bash

1. Open Windows Start Menu.
2. Search for Git Bash.
3. Open Git Bash.

### Verify

```bash
pwd

git --version

ssh -V
```

---

# 6. Install Terraform

### What is Terraform?

Terraform is an Infrastructure as Code (IaC) tool developed by HashiCorp.

It allows us to provision and manage infrastructure using configuration files written in HCL (HashiCorp Configuration Language).

### Why do we use Terraform?

Instead of manually creating AWS resources through the console, we can define infrastructure using code.

Examples:

- EC2
- VPC
- Subnets
- Internet Gateway
- Route Tables
- Security Groups
- Load Balancers
- RDS
- S3

### Installation steps – Windows

1. Visit https://developer.hashicorp.com/terraform/install
2. Select Windows.
3. Download the appropriate AMD64 or ARM64 ZIP package depending on your system architecture.
4. Extract the ZIP file.
5. Place `terraform.exe` in a permanent directory.

Example:

```text
C:\Terraform
```

### Configure Terraform Environment Variable

Why do we configure an environment variable?

Windows needs to know where the Terraform executable is located.

Adding the Terraform directory to PATH allows us to execute Terraform commands from any directory.

#### GUI configuration

1. Open Windows Search.
2. Search for Environment Variables.
3. Select Edit the system environment variables.
4. Click Environment Variables.
5. Under User variables or System variables, find `Path`.
6. Click Edit.
7. Click New.
8. Add:

```text
C:\Terraform
```

9. Click OK and save all changes.
10. Close and reopen Git Bash or PowerShell.

#### Verify Terraform

```bash
terraform -version
```

Expected output:

```text
Terraform v1.x.x
```

### Common Terraform commands

```bash
terraform init

terraform fmt

terraform validate

terraform plan

terraform apply

terraform destroy
```

---

# 7. Install Ansible

### What is Ansible?

Ansible is an open-source automation and configuration management tool.

It is used to automate server configuration, software installation and application deployment.

### Why do we use Ansible?

- Install packages on remote servers.
- Configure Linux servers.
- Manage users and permissions.
- Deploy applications.
- Configure web servers.
- Automate repetitive administration tasks.

### Important Windows consideration

Ansible's normal control node is Linux, macOS or another supported Unix-like environment.

For Windows users, the recommended approach is to install Ansible inside WSL2 using Ubuntu.

### Step 1: Install WSL

Open PowerShell as Administrator:

```powershell
wsl --install
```

Restart Windows if requested.

### Step 2: Open Ubuntu

Search for Ubuntu in Windows Start Menu.

Complete the initial Linux username and password setup.

### Step 3: Update Ubuntu

```bash
sudo apt update

sudo apt upgrade -y
```

### Step 4: Install Ansible

```bash
sudo apt install ansible -y
```

### Step 5: Verify installation

```bash
ansible --version
```

Expected output:

```text
ansible [core 2.x.x]
```

### Important commands

```bash
ansible --version

ansible-inventory --list

ansible-playbook --syntax-check playbook.yml

ansible all -m ping
```

Note: Ansible should generally be installed inside the WSL Ubuntu environment, not directly in native Windows PowerShell. For managing Windows hosts, Ansible uses Windows-specific connection requirements such as WinRM or PSRP.

---

# 8. Configure Git Username and Email

### Why do we configure Git username and email?

Git records the author information for every commit.

When we commit code, Git associates the commit with the configured username and email address.

### Configure global username

```bash
git config --global user.name "Your Name"
```

### Configure global email

```bash
git config --global user.email "your-email@example.com"
```

Example:

```bash
git config --global user.name "Varun"

git config --global user.email "your-github-email@example.com"
```

Use an email associated with your GitHub account, or your GitHub-provided no-reply email if you prefer to keep your personal email private.

### Verify configuration

```bash
git config --global --list
```

Expected output:

```text
user.name=Varun
user.email=your-github-email@example.com
```

### Understand global and local Git configuration

Global configuration:

```bash
git config --global user.name "Varun"
```

Applies to all repositories for the current operating-system user.

Local configuration:

```bash
git config --local user.name "Project User"
```

Applies only to the current repository.

Local repository configuration overrides the global setting.

---

# 9. Git Local Repository

### What is a local repository?

A local repository is a Git repository stored on our local computer.

It maintains the project files, commit history and Git metadata.

### Create a project directory

```bash
mkdir devops-project

cd devops-project
```

### Initialize Git repository

```bash
git init
```

This creates a hidden `.git` directory.

### Check repository status

```bash
git status
```

### Create a file

```bash
touch README.md
```

### Add content

```bash
echo "# DevOps Project" > README.md
```

### Stage the file

```bash
git add README.md
```

### Commit the changes

```bash
git commit -m "Initial commit"
```

### View commit history

```bash
git log

git log --oneline
```

### Important Git commands

```bash
git init

git status

git add .

git commit -m "Commit message"

git log

git diff

git branch

git remote -v
```

---

# 10. Git Remote Repository

### What is a remote repository?

A remote repository is a Git repository hosted on another server or platform.

Examples:

- GitHub
- GitLab
- Bitbucket

It allows developers to share and collaborate on project code.

### Local repository vs Remote repository

| Local Repository | Remote Repository |
|---|---|
| Stored on our computer | Hosted on GitHub or another server |
| Managed using local Git | Accessed through network |
| Contains local commits | Contains shared project history |
| Used for local development | Used for collaboration |

### Create a GitHub repository

1. Open https://github.com
2. Sign in.
3. Click New repository.
4. Enter repository name.

Example:

```text
devops-learning-journal
```

5. Select Private or Public.
6. Create repository.

### Connect local repository to remote repository

Copy the GitHub repository URL.

Example HTTPS URL:

```text
https://github.com/USERNAME/devops-learning-journal.git
```

Add the remote:

```bash
git remote add origin https://github.com/USERNAME/devops-learning-journal.git
```

Verify remote:

```bash
git remote -v
```

Push local code:

```bash
git branch -M main

git push -u origin main
```

### Understand Git remote commands

```bash
git remote

git remote -v

git remote add origin REPOSITORY_URL

git remote remove origin

git remote set-url origin NEW_URL
```

---

# 11. Generate SSH Key for GitHub

### What is SSH?

SSH stands for Secure Shell.

It is a network protocol used to establish secure communication between systems.

In Git, SSH authentication allows us to access remote repositories without entering our GitHub username and password for every Git operation.

### Why do we use SSH keys?

- Secure authentication.
- Access private repositories.
- Push and pull code securely.
- Avoid repeated password prompts.
- Authenticate using a public/private key pair.

### Understand SSH key architecture

SSH uses two keys:

**1. Private Key**

- Stored on our local machine.
- Must remain secret.
- Never upload it to GitHub.
- Never share it with anyone.

**2. Public Key**

- Can be shared with GitHub.
- Added to GitHub account settings.
- Used by GitHub to verify authentication.

Example key files:

```text
~/.ssh/id_ed25519

~/.ssh/id_ed25519.pub
```

The first file is the private key.

The second file is the public key.

### Step 1: Generate SSH key

Open Git Bash.

Execute:

```bash
ssh-keygen -t ed25519 -C "your-email@example.com"
```

It asks:

```text
Enter file in which to save the key:
```

Press Enter to use the default location.

Then enter a passphrase or leave it empty if appropriate.

### Step 2: Verify SSH key files

```bash
ls -la ~/.ssh
```

Expected files:

```text
id_ed25519
id_ed25519.pub
```

### Step 3: Start SSH agent

```bash
eval "$(ssh-agent -s)"
```

### Step 4: Add private key to SSH agent

```bash
ssh-add ~/.ssh/id_ed25519
```

### Step 5: Display public key

```bash
cat ~/.ssh/id_ed25519.pub
```

Copy the complete public key output.

Important: Copy only the `.pub` file contents. Never copy or upload the private key.

### Step 6: Add SSH key to GitHub

1. Open GitHub.
2. Click your profile picture.
3. Open Settings.
4. Select SSH and GPG keys.
5. Click New SSH key.
6. Enter a title.

Example:

```text
Windows DevOps Laptop
```

7. Select Authentication Key.
8. Paste your public key.
9. Click Add SSH key.

---

# 12. Test SSH Authentication with GitHub

Execute:

```bash
ssh -T git@github.com
```

On first connection, SSH may ask you to verify GitHub's host fingerprint.

Verify the fingerprint against GitHub's published SSH host key fingerprints before accepting.

Expected successful authentication:

```text
Hi USERNAME! You've successfully authenticated,
but GitHub does not provide shell access.
```

This confirms that SSH authentication is working.

---

# 13. Access Private GitHub Repository Using SSH

### Step 1: Open your private GitHub repository

Navigate to your private repository.

### Step 2: Click Code

Select SSH.

Copy the repository URL.

Example:

```text
git@github.com:USERNAME/private-repo.git
```

### Step 3: Clone the repository

Open Git Bash.

```bash
git clone git@github.com:USERNAME/private-repo.git
```

### Step 4: Enter the repository directory

```bash
cd private-repo
```

### Step 5: Verify remote repository

```bash
git remote -v
```

Expected output:

```text
origin git@github.com:USERNAME/private-repo.git (fetch)

origin git@github.com:USERNAME/private-repo.git (push)
```

### Step 6: Pull latest changes

```bash
git pull origin main
```

### Step 7: Push changes

```bash
git add .

git commit -m "Update project documentation"

git push origin main
```

Important: Your GitHub account must have access to the private repository. Adding an SSH key authenticates your account; it does not independently grant repository permissions.

---

# 14. Common Git and SSH Troubleshooting

### Error 1: Permission denied (publickey)

Possible reasons:

- SSH key not added to GitHub.
- SSH agent not running.
- Private key not added to SSH agent.
- Wrong SSH repository URL.
- GitHub account does not have repository access.

Troubleshooting:

```bash
ssh-add -l

ssh -T git@github.com

ssh -vT git@github.com
```

### Error 2: Repository not found

Possible reasons:

- Incorrect repository URL.
- Repository is private.
- GitHub account does not have access.
- Repository was deleted or renamed.

Verify:

```bash
git remote -v
```

### Error 3: Git username or email not configured

Error:

```text
Author identity unknown
```

Solution:

```bash
git config --global user.name "Varun"

git config --global user.email "your-email@example.com"
```

### Error 4: Terraform command not found

Possible reasons:

- Terraform executable not installed.
- Incorrect installation path.
- PATH not configured.
- Terminal was not restarted after updating PATH.

Verify:

```bash
terraform -version

echo $PATH
```

### Error 5: AWS credentials not configured

Verify:

```bash
aws configure list

aws sts get-caller-identity
```

---

# 15. Complete DevOps Environment Verification

Execute the following commands to verify the installed tools.

```bash
git --version

ssh -V

aws --version

terraform -version

```

For Ansible, execute inside WSL Ubuntu:

```bash
ansible --version
```

For Git identity:

```bash
git config --global --list
```

For SSH authentication:

```bash
ssh -T git@github.com
```

For AWS authentication:

```bash
aws sts get-caller-identity
```

For Git remote configuration:

```bash
git remote -v
```

---

# 16. Final DevOps Setup Checklist

- [ ] Install IntelliJ IDEA.
- [ ] Install AWS CLI.
- [ ] Configure AWS CLI credentials.
- [ ] Install Git.
- [ ] Install Git Bash.
- [ ] Install Terraform.
- [ ] Configure Terraform PATH.
- [ ] Install WSL2 and Ubuntu.
- [ ] Install Ansible inside Ubuntu.
- [ ] Configure Git global username.
- [ ] Configure Git global email.
- [ ] Create a local Git repository.
- [ ] Create a GitHub remote repository.
- [ ] Connect local and remote repositories.
- [ ] Generate SSH key pair.
- [ ] Add public SSH key to GitHub.
- [ ] Verify SSH authentication.
- [ ] Clone a private repository.
- [ ] Push and pull repository changes.
- [ ] Verify all tools.

---

# 17. Important Interview Questions

1. What is Git and why do we use it?
2. What is the difference between Git and GitHub?
3. What is a local repository?
4. What is a remote repository?
5. What is the difference between `git init` and `git clone`?
6. What is the difference between `git add` and `git commit`?
7. What is the difference between `git pull` and `git fetch`?
8. What is the difference between SSH and HTTPS authentication?
9. What is a public key and private key?
10. Why should we never share an SSH private key?
11. What is an environment variable?
12. Why do we add Terraform to PATH?
13. What is AWS CLI?
14. What is the purpose of `aws configure`?
15. What is Terraform?
16. What is Ansible?
17. Why do we use WSL to run Ansible on Windows?
18. What is the difference between global and local Git configuration?

## Final Practical Outcome

After completing this setup, your Windows machine will be ready for AWS and DevOps hands-on practice.

You can write Terraform infrastructure code, execute AWS CLI commands, create Ansible automation, manage code using Git, and securely access private GitHub repositories using SSH authentication.
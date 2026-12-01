cat > linux/2026-12-01-linux-devops-interview-preparation.md <<'EOF'
# Linux and DevOps Interview Preparation

**Date:** 1 December 2026  
**Target Role:** Linux Engineer  
**Company:** Mobatia Technology Private Limited

---

## 1. Linux Fundamentals

Linux is an open-source operating system based on the Linux kernel.

It is widely used in:
- Servers
- Cloud computing
- DevOps
- Application hosting
- System administration

Linux provides a command-line interface (CLI), which is commonly used to manage servers. It also supports graphical user interfaces (GUI).

---

## 2. File and Directory Management

| Command | Purpose |
|---|---|
| `mkdir directory_name` | Create a directory |
| `touch filename` | Create an empty file |
| `nano filename` | Create or edit a file |
| `cat filename` | Display file contents |
| `cat > filename` | Create or overwrite a file using terminal input |

### Nano shortcuts

- Ctrl + O: Save the file
- Enter: Confirm filename
- Ctrl + X: Exit Nano

For `cat > filename`, press Ctrl + D to finish entering content.

---

## 3. Linux File Permissions

Linux uses three permission types:

| Permission | Value | Meaning |
|---|---:|---|
| Read (r) | 4 | Read a file |
| Write (w) | 2 | Modify a file |
| Execute (x) | 1 | Execute a file |

### Permission combinations

| Permission | Numeric value |
|---|---:|
| rwx | 7 |
| rw- | 6 |
| r-x | 5 |
| -wx | 3 |
| r-- | 4 |

Linux permissions apply to:
- Owner
- Group
- Others

### Example

```bash
chmod 755 deploy.sh
ls -l deploy.sh
```

Meaning of `755`:

- Owner: Read, write and execute (7)
- Group: Read and execute (5)
- Others: Read and execute (5)

---

## 4. Process Management

A process is a running instance of a program.

| Command | Purpose |
|---|---|
| `ps` | Display process information |
| `ps aux` | List running processes |
| `top` | Monitor processes and resource usage |
| `kill PID` | Send SIGTERM to a process |
| `kill -9 PID` | Forcefully terminate a process |

Important:
- `top` provides continuously updated process information.
- `kill PID` requests graceful termination.
- `kill -9 PID` sends SIGKILL and should be used only when necessary.

---

## 5. Linux Service Management

Linux services can be managed using `systemctl`.

Example: SSH service on Ubuntu.

```bash
sudo systemctl status ssh
sudo systemctl start ssh
sudo systemctl enable ssh
sudo systemctl restart ssh
```

| Command | Purpose |
|---|---|
| `systemctl status` | Check service status |
| `systemctl start` | Start a service |
| `systemctl enable` | Enable automatic startup at boot |
| `systemctl restart` | Restart a service |

### Understanding SSH service

- SSH stands for Secure Shell.
- It provides secure remote access to another machine.
- The SSH server daemon (`sshd`) listens for incoming connections.
- The usual SSH port is TCP 22.
- On Ubuntu, the service is commonly managed using `ssh`.

### SSH troubleshooting scenario

If the AWS Security Group allows inbound TCP port 22 but the SSH service is stopped, remote SSH access will normally fail.

The service must be started using another available management method, such as SSM or another administrative access path.

---

## 6. Logs and Troubleshooting

Logs help identify errors and understand what happened in an application or service.

Useful commands:

```bash
sudo journalctl -u nginx
sudo journalctl -u nginx -n 50
sudo journalctl -u nginx -f
sudo journalctl -xe
sudo systemctl status nginx
```

| Command | Purpose |
|---|---|
| `journalctl -u nginx` | View Nginx service logs |
| `journalctl -u nginx -n 50` | View the latest 50 log entries |
| `journalctl -u nginx -f` | Follow new log entries |
| `journalctl -xe` | View recent system journal messages |
| `systemctl status nginx` | Check Nginx service status |

### Website not loading: troubleshooting process

Suppose Nginx is running, but the website is not loading.

Follow these steps:

1. Check whether the Nginx service is running.
2. Check Nginx logs for errors.
3. Check the Nginx configuration.
4. Check listening ports.
5. Check backend application and dependencies.
6. Check CPU and RAM usage.
7. Check disk space.
8. Check firewall and AWS Security Group rules.
9. Check file and directory permissions.
10. Fix the identified issue.
11. Test and verify website accessibility.

### Validate Nginx configuration

```bash
sudo nginx -t
```

This checks the Nginx configuration for syntax errors.

---

## 7. Disk and Memory Management

### Check disk usage

```bash
df -h
```

- `df`: Displays filesystem disk usage.
- `-h`: Displays sizes in human-readable format.

It shows:
- Filesystem size
- Used space
- Available space
- Usage percentage

### Check RAM usage

```bash
free -m
free -h
```

- `free`: Displays memory usage.
- `-m`: Displays values in MB.
- `-h`: Displays human-readable values.

### Identify large files and directories

```bash
sudo du -ah --max-depth=1 | sort -hr
```

Explanation:

- `du`: Disk usage.
- `-a`: Includes files and directories.
- `-h`: Human-readable sizes.
- `--max-depth=1`: Displays immediate files and directories only.
- `sort -hr`: Sorts from largest to smallest.

Check the size of a particular directory:

```bash
sudo du -sh /var/log
```

### Disk full troubleshooting

If the root filesystem reaches 100%:

1. Confirm disk usage using `df -h`.
2. Identify large files and directories using `du`.
3. Investigate what is consuming the space.
4. Check whether files are necessary or actively used.
5. Identify safe cleanup candidates.
6. Remove unnecessary files or clean old logs according to retention policies.
7. Verify disk space again using `df -h`.

Important:
- Do not delete files without checking their purpose.
- `kill PID` terminates a process; it does not directly free disk space.
- Disk cleanup must be performed carefully, especially on production servers.

---

## 8. Linux Users and Groups

Linux supports multiple users and groups to manage access and permissions.

### Create a new user

Using `useradd`:

```bash
sudo useradd john
```

Alternatively, on Ubuntu:

```bash
sudo adduser john
```

`useradd` is a lower-level command, whereas `adduser` provides an interactive user-creation process on Ubuntu.

### Set a user password

```bash
sudo passwd john
```

### Add a user to an existing group

```bash
sudo usermod -aG developers john
```

Explanation:

- `usermod`: Modify an existing user.
- `-a`: Append group membership.
- `-G`: Specify supplementary groups.
- `developers`: Existing group name.
- `john`: Username.

Using `-aG` preserves the user's existing supplementary group memberships.

### Verify group membership

```bash
groups john
```

Or:

```bash
id john
```

### Check whether a group exists

```bash
getent group developers
```

### Example scenario

A new employee named John joins the company.

1. Create John using `sudo useradd john`.
2. Add John to the developers group using `sudo usermod -aG developers john`.
3. Verify using `groups john` or `id john`.

---

## 9. Linux Networking and Ports

Ports allow applications and services to communicate over a network.

### Check listening ports

```bash
sudo ss -tulnp
```

Explanation:

| Option | Meaning |
|---|---|
| `-t` | TCP |
| `-u` | UDP |
| `-l` | Listening sockets |
| `-n` | Numeric addresses and ports |
| `-p` | Process information |

### Alternative command

```bash
sudo netstat -tulnp
```

`netstat` provides similar information but may require the `net-tools` package.

### Common ports

| Port | Service |
|---|---|
| 22 | SSH |
| 80 | HTTP |
| 443 | HTTPS |

### Ping command

```bash
ping google.com
```

Ping checks network connectivity using ICMP.

Important: A server may block ping requests and still serve websites successfully.

---

## 10. SSH Remote Access to AWS EC2

SSH is used to securely connect to remote Linux servers.

### Example command

```bash
ssh -i key.pem ubuntu@PUBLIC_IP
```

Explanation:

- `ssh`: Starts a secure remote connection.
- `-i`: Specifies the private key.
- `key.pem`: EC2 private key file.
- `ubuntu`: Username for an Ubuntu EC2 instance.
- `PUBLIC_IP`: Public IP address of the EC2 instance.

### Requirements for SSH connection

1. EC2 public IP address.
2. Correct private PEM key.
3. Correct username.
4. AWS Security Group allowing inbound TCP port 22 from the user's IP.
5. SSH server running on the EC2 instance.

### Practical experience

I have connected remotely to my AWS EC2 Ubuntu instance using SSH and a private PEM key during my AI Document Assistant deployment.

---

## 11. Jenkins Fundamentals

Jenkins is an open-source automation server used to automate software building, testing and deployment.

It is commonly used in CI/CD pipelines.

### Why Jenkins is used

Without automation, developers or administrators may need to perform these tasks manually:

1. Download the latest source code.
2. Install application dependencies.
3. Build the application.
4. Run tests.
5. Deploy the application.

Jenkins can automate these tasks through a pipeline.

### Typical Jenkins workflow

1. Developer pushes code to GitHub.
2. Jenkins detects the code change.
3. Checkout: Downloads the source code.
4. Build: Builds the application.
5. Test: Runs automated tests.
6. Deploy: Deploys the application to a server.

### Jenkins terminology

| Term | Meaning |
|---|---|
| Job | A task configured in Jenkins |
| Pipeline | A sequence of automated stages |
| Jenkinsfile | File defining pipeline stages |
| Plugin | Extends Jenkins functionality |
| Agent | Machine that executes pipeline tasks |
| Controller | Manages Jenkins and schedules jobs |

### Simple Jenkins pipeline example

```groovy
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Downloading source code'
            }
        }

        stage('Build') {
            steps {
                echo 'Building application'
            }
        }

        stage('Test') {
            steps {
                echo 'Running automated tests'
            }
        }
    }
}
```

This is an illustrative pipeline for understanding Jenkins stages. It does not perform an actual application build or deployment.



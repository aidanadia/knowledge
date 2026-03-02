# Linux Commands Cheatsheet

**Quick reference for terminal operations on your VPS**

---

## 📁 File & Directory Operations

### Navigation
```bash
pwd                    # Print working directory (where am I?)
ls                     # List files in current directory
ls -la                 # List all files (including hidden) with details
cd /path/to/directory  # Change directory
cd ~                   # Go to home directory
cd ..                  # Go up one directory
cd -                   # Go to previous directory
```

### File Management
```bash
touch filename.txt     # Create empty file
cp source dest         # Copy file
cp -r source dest      # Copy directory (recursive)
mv old new             # Move/rename file
rm filename            # Delete file
rm -rf directory       # Delete directory (BE CAREFUL!)
mkdir dirname          # Create directory
rmdir dirname          # Remove empty directory
```

### File Viewing
```bash
cat filename           # Display entire file
less filename          # View file (page by page, q to quit)
head filename          # Show first 10 lines
tail filename          # Show last 10 lines
tail -f filename       # Follow file (live updates)
```

---

## ✏️ Text Editing

### Micro Editor (Recommended)
```bash
micro filename         # Edit file with Micro
```

**Micro shortcuts:**
- `Ctrl+S` - Save
- `Ctrl+Q` - Quit
- `Ctrl+F` - Find
- `Ctrl+A` - Select all
- `Ctrl+C` - Copy
- `Ctrl+V` - Paste
- `Ctrl+Z` - Undo

### Nano (Fallback)
```bash
nano filename          # Edit file with Nano
```

**Nano shortcuts:**
- `Ctrl+O` - Save (then Enter)
- `Ctrl+X` - Exit
- `Ctrl+K` - Cut line
- `Ctrl+U` - Paste
- `Ctrl+W` - Search

---

## 🔍 Search & Find
```bash
grep "search term" filename              # Search in file
grep -r "search term" /path/             # Search recursively in directory
grep -i "search term" filename           # Case-insensitive search
find /path -name "filename"              # Find file by name
find /path -type f -name "*.md"          # Find all .md files
which command                            # Find location of command
```

---

## 🔧 System Operations

### Process Management
```bash
ps aux                 # List all running processes
ps aux | grep name     # Find specific process
top                    # Interactive process viewer (q to quit)
htop                   # Better process viewer (if installed)
kill PID               # Stop process by ID
kill -9 PID            # Force stop process
pkill name             # Kill process by name
killall name           # Kill all processes with name
```

### Service Management (systemd)
```bash
systemctl --user start service-name     # Start service
systemctl --user stop service-name      # Stop service
systemctl --user restart service-name   # Restart service
systemctl --user status service-name    # Check service status
systemctl --user enable service-name    # Auto-start on boot
systemctl --user disable service-name   # Disable auto-start
```

### Disk Usage
```bash
df -h                  # Show disk space (human readable)
du -sh directory       # Show directory size
du -h --max-depth=1    # Show size of subdirectories
```

---

## 🌐 Network Operations
```bash
ping example.com       # Test connectivity
curl https://url       # Fetch URL content
wget https://url       # Download file
ip addr                # Show IP addresses
netstat -tulpn         # Show open ports
ss -tulpn              # Modern netstat alternative
```

---

## 📦 Package Management (Debian/Ubuntu)
```bash
apt update             # Update package list
apt upgrade            # Upgrade installed packages
apt install package    # Install package
apt remove package     # Remove package
apt search keyword     # Search for package
apt show package       # Show package details
```

---

## 🔐 Permissions & Users
```bash
chmod 755 filename     # Change file permissions
chmod +x filename      # Make file executable
chown user:group file  # Change file owner
sudo command           # Run command as root
su - username          # Switch to user
whoami                 # Show current user
groups                 # Show user groups
```

---

## 📊 System Information
```bash
uname -a               # System information
cat /etc/os-release    # OS version details
uptime                 # System uptime
free -h                # RAM usage
lscpu                  # CPU information
```

---

## 🗜️ Archives & Compression
```bash
tar -czvf archive.tar.gz directory/    # Create tar.gz archive
tar -xzvf archive.tar.gz               # Extract tar.gz archive
zip -r archive.zip directory/          # Create zip archive
unzip archive.zip                      # Extract zip archive
```

---

## 🔄 OpenClaw Specific
```bash
openclaw --version                     # Check OpenClaw version
openclaw configure                     # Configure OpenClaw
openclaw gateway status                # Check gateway status
openclaw gateway restart               # Restart gateway
openclaw pairing list                  # List paired devices
openclaw pairing approve telegram CODE # Approve Telegram pairing
openclaw logs                          # View logs
openclaw doctor                        # System health check
```

---

## 🔗 Tailscale Specific
```bash
tailscale status                       # Check VPN status
tailscale up                           # Start Tailscale
tailscale down                         # Stop Tailscale
tailscale ip                           # Show Tailscale IP
```

---

## 💡 Useful Shortcuts
```bash
Ctrl+C                 # Cancel current command
Ctrl+D                 # Exit/logout
Ctrl+L                 # Clear screen (or type: clear)
Ctrl+A                 # Move to beginning of line
Ctrl+E                 # Move to end of line
Ctrl+R                 # Search command history (type to search)
!!                     # Repeat last command
!$                     # Last argument of previous command
```

---

## 🎯 Common Workflows

### Check if service is running
```bash
ps aux | grep openclaw
systemctl --user status openclaw-gateway
```

### Restart AIDAN completely
```bash
systemctl --user stop openclaw-gateway
pkill -f openclaw
systemctl --user start openclaw-gateway
openclaw gateway status
```

### View recent logs
```bash
openclaw logs --tail 50
tail -f /tmp/openclaw/openclaw-*.log
```

### Check API connectivity
```bash
curl https://openrouter.ai/api/v1/models \
  -H "Authorization: Bearer YOUR_API_KEY"
```

---

## 🔧 Troubleshooting Commands

### Disk full?
```bash
df -h
du -sh /* | sort -h
```

### Network issues?
```bash
ping 8.8.8.8
tailscale status
systemctl status networking
```

### Process using too much CPU?
```bash
top
# Press 'P' to sort by CPU
# Press 'M' to sort by memory
```

---

## 📚 Learning More
```bash
man command            # Manual for command (q to quit)
command --help         # Quick help for command
whatis command         # One-line description
```

---

**Related Notes:**
- [[Micro-Editor-Guide]] - Detailed editor shortcuts
- [[AIDAN-Setup-Guide]] - Complete setup reference
- [[AIDAN-Troubleshooting]] - Common issues

---

**Tags:** #quick-ref #linux #commands #terminal #cheatsheet

**Last updated:** 2026-02-16
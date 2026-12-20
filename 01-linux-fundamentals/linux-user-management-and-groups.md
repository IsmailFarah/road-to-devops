
# Linux Fundamentals: User Management, Sudo and Groups

## Introduction

Linux is a multi-user operating system. Managing users, permissions and groups is an important part of Linux system administration and DevOps.

In this practical session, I explored how to create users, manage administrative privileges and organise users into groups.

## 1. Understanding sudo and root

The `sudo` command allows an authorised user to execute commands with elevated privileges.

For example:

```bash
sudo apt-get update
```

To switch into a root shell:

```bash
sudo su
```

The root account has administrative privileges across the system.

To leave the root shell:

```bash
exit
```

**Key learning:** Use `sudo` for individual administrative commands where possible. A root shell gives you broader privileges, so it should be used carefully.

## 2. Creating and managing users

Linux provides commands for creating and managing user accounts.

### Creating a user

```bash
sudo useradd -m username
```

The `-m` option creates a home directory for the new user.

### Setting a password

```bash
sudo passwd username
```

This allows an administrator to set or change the user's password.

### Switching between users

```bash
su - username
```

The `-` starts a login shell, loading the target user's login environment.

To check the current user:

```bash
whoami
```

### Understanding home directories

During my practical exercise, I initially created a user without the `-m` option:

```bash
sudo useradd newuser
```

When switching to the account, Linux displayed a warning because `/home/newuser` did not exist.

This helped me understand why creating users with `-m` is useful when a home directory is required.

## 3. Managing sudo permissions

Users who need administrative privileges can be added to the sudo group.

### Adding a user to sudo

```bash
sudo usermod -aG sudo username
```

The options mean:

- `-a`: Append the group without replacing existing supplementary groups.
- `-G`: Specify supplementary groups.

### Removing sudo access

```bash
sudo deluser username sudo
```

This removes the user from the sudo group without deleting their account.

**Important:** Group membership changes normally require the user to start a fresh login session before the updated membership is reflected.

## 4. Understanding Linux groups

Groups allow administrators to organise users and manage permissions collectively.

Linux stores group information in:

```text
/etc/group
```

To inspect the file:

```bash
cat /etc/group
```

### Creating a group

```bash
sudo groupadd devops
```

### Deleting a group

```bash
sudo groupdel devops
```

Group deletion should be performed carefully, especially if the group is still used by users or system resources.

## 5. Adding and removing users from groups

### Adding a user to a group

```bash
sudo usermod -aG devops username
```

### Checking group membership

```bash
groups username
```

### Removing a user from a group

```bash
sudo gpasswd -d username devops
```

These commands allow administrators to control which groups users belong to.

## 6. Adding users to multiple groups

A user can belong to multiple supplementary groups.

For example, to add a user to both `admin2` and `devops2`:

```bash
sudo usermod -aG admin2,devops2 username
```

Group names must be separated by commas without spaces.

Verify the result:

```bash
groups username
```

## 7. Common mistakes and troubleshooting

During practical exercises, I encountered several command errors.

| Mistake | Correction |
|---|---|
| `audo su` | `sudo su` |
| `groupdadd` | `groupadd` |
| `cat /etc/groups` | `cat /etc/group` |
| `sudo usermod -aG admin2, devops2 username` | Remove the space after the comma |
| Creating a user without a home directory | Use `useradd -m` when a home directory is required |

These exercises reinforced the importance of command syntax, correct file paths and understanding Linux command options.

## 8. Key takeaways

Through this practical exercise, I learned how to:

- Create Linux user accounts.
- Set and manage user passwords.
- Switch between user accounts.
- Grant and remove sudo permissions.
- Create and delete Linux groups.
- Add users to supplementary groups.
- Manage multiple group memberships.
- Verify group membership and troubleshoot command errors.

## Conclusion

User and group management is an important part of Linux administration.

Understanding how `sudo`, `usermod`, `useradd` and group-management commands work provides a foundation for managing Linux environments securely.

I'm continuing to build my Linux knowledge through practical exercises, troubleshooting and documenting what I learn.

**Onwards with the Road to DevOps. Inshallah!**

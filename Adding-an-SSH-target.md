This page explains the process of adding a new SSH target host to Warpgate and allowing users to connect to it.

# Authentication setup

## Preferred: public-key auth

Warpgate has its own set of SSH keys which the target host must trust in order for connections to work.

You can view these keys on the `Config` -> `SSH keys` page of the Admin UI, or via the `warpgate client-keys` CLI command:

<img width="500" alt="image" src="https://github.com/user-attachments/assets/04dc9570-2e93-40f2-88e7-5c6504714f59">


```
$ warpgate client-keys
13:59:41  INFO Using config: "/etc/warpgate.yaml" (users: 1, targets: 2, roles: 1)
Warpgate SSH client keys:
(add these to your target's authorized_keys file)

ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAINt47WEjoLc62RyZkSD5IDkyLjdgq2Kbq+UaM+3RBsT5
rsa-sha2-256 AAAADHJzYS[...]
```

The keys are listed in the order of preference. Copy one of them and paste it at the end of the `~/.ssh/authorized_keys` file on the other side (each target host OS' user has their own `authorized_keys` file and you will need to create it if it doesn't exist yet).

## Alternative: password authentication

Although not recommended, you can use a password to authenticate against a target instead.

> _Isn't storing plaintext passwords unsafe_? 
> 
> It's not as long as the config file itself is secure. Warpgate automatically locks down the config file permissions to the bare minimum required.

# Connection setup

[Log into the Warpgate admin UI](https://github.com/warp-tech/warpgate/wiki/Accessing-the-admin-UI) and navigate to `Config` > `Targets` > `Add target` and give the new target a name:

<img width="500" alt="image" src="https://github.com/user-attachments/assets/0952299a-9dde-464c-8005-26aaf2da428f">

Fill out the connection and authentication info and click `Update configuration`, for example:

<img width="500" alt="image" src="https://github.com/user-attachments/assets/c5e01543-a94f-4e25-93a7-dfb3ec5303d9">

The target should show up on the Warpgate homepage for users that are allowed to access it: 

<img width="500" alt="image" src="https://github.com/user-attachments/assets/ba5a470a-975d-4f85-878b-6f1c0b8a994a">

Users will be able to click the entry to obtain connection instructions:

<img width="500" alt="image" src="https://github.com/user-attachments/assets/68f2cb5c-2626-4c56-b46a-98d33faf8624">

# Client setup

Now, fire up your favorite SSH client and try connecting to Warpgate:

* Host: the Warpgate host
* Port: the Warpgate SSH port (default: 2222)
* Username: `admin:<target-name>`, in this example: `admin:vm1`
* Password: your Warpgate admin password

When connecting for the first time, Warpgate will ask you to check and confirm the target host's SSH host key fingerprint (which you really should do).

Here's what it looks like with OpenSSH:

```
$ ssh admin:vm1@192.168.77.253 -p 2222
admin:vm1@192.168.77.253's password: 

 Warpgate  Selected target: vm1
 Warpgate  Host key (ssh-ed25519): AAAAC3[...]
 Warpgate  There is no trusted ssh-ed25519 key for this host.
 Warpgate  Trust this key? (y/n)

 ✓ Warpgate connected   
                        
 root ~   $       
```

From this point on, you can use this as a normal SSH connection, including SFTP etc.

While your SSH session is running, you'll be able to see its status in the Admin UI: 

<img width="500" alt="image" src="https://github.com/user-attachments/assets/ead7e880-04d8-4ab0-b16f-3c16e6b3ce0e">

Click the shell session entry in the _Recordings_ section for a live view and replay of the terminal session:

<img width="500" alt="image" src="https://github.com/user-attachments/assets/0e0142d0-5703-45c7-8005-180e5e5824b4">


# Up next

* [[User authentication and roles]]

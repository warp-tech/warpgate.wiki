This page explains the process of adding a new SSH target host to Warpgate and allowing users to connect to it.

# Authentication setup

## Preferred: public-key auth

Warpgate has its own set of SSH keys which the target host must trust in order for connections to work.

You can view these keys on the _SSH_ page of the Admin UI, or via the `warpgate client-keys` CLI command:

<img width="500" alt="image" src="https://user-images.githubusercontent.com/161476/177407816-4b055316-6a46-476b-8ad7-e00cbb173dec.png">


```
$ warpgate client-keys
13:59:41  INFO Using config: "/etc/warpgate.yaml" (users: 1, targets: 2, roles: 1)
Warpgate SSH client keys:
(add these to your target's authorized_hosts file)

ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAINt47WEjoLc62RyZkSD5IDkyLjdgq2Kbq+UaM+3RBsT5
rsa-sha2-256 AAAADHJzYS[...]
```

The keys are listed in the order of preference. Copy one of them and paste it at the end of the `~/.ssh/authorized_hosts` file on the other side (each target host OS' user has their own `authorized_hosts` file and you will need to create it if it doesn't exist yet).

## Alternative: password authentication

Although not recommended, you can use a password to authenticate against a target:

```diff
  [...]
  - name: my-switch
    allow_roles: 
    - warpgate:admin
    ssh:
      host: 192.168.10.2
      username: cisco
+     auth:
+       password: super-secret-password
  [...]
```

> _Isn't storing plaintext passwords unsafe_? 
> 
> It's not as long as the config file itself is secure. Warpgate automatically locks down the config file permissions to the bare minimum required.

# Connection setup

Add the target host to the targets list in the Warpgate config file (default: `/etc/warpgate.yaml`), for example:

```diff
[...]
  targets:
+   - name: gitlab
+     allow_roles:
+       - "warpgate:admin"
+     ssh:
+       host: 192.168.10.20
+       username: root  # optional
+       port: 22  # optional

    - name: web-admin
      allow_roles:
        - "warpgate:admin"
      web_admin: {}
  users:
[...]
```

Warpgate will automatically pick up any changes to the config file if it's valid, so give it a quick check:

```
$ warpgate check
14:06:56  INFO Using config: "/etc/warpgate.yaml" (users: 1, targets: 2, roles: 1)
14:06:56  INFO No problems found
```

The target should show up on the Warpgate homepage as well as on the _Targets_ admin UI page: 

<img width="500" alt="image" src="https://user-images.githubusercontent.com/161476/177408013-3f9c94bd-5941-445f-a316-9451f09c06cc.png">

Users will be able to click the entry to obtain connection instructions:

<img width="500" alt="image" src="https://user-images.githubusercontent.com/161476/177408219-e6b750e9-f1c4-478c-8035-44d2acb5e30e.png">

# Client setup

Now, fire up your favorite SSH client and try connecting to Warpgate:

* Host: the Warpgate host
* Port: the Warpgate SSH port (default: 2222)
* Username: `admin:<target-name>`, in this example: `admin:gitlab`
* Password: your Warpgate admin password

When connecting for the first time, Warpgate will ask you to check and confirm the target host's SSH host key fingerprint (which you really should do).

Here's what it looks like with OpenSSH:

```
$ ssh admin:gitlab@192.168.77.253 -p 2222
admin:gitlab@192.168.77.253's password: 

 Warpgate  Selected target: gitlab
 Warpgate  Host key (ssh-ed25519): AAAAC3[...]
 Warpgate  There is no trusted ssh-ed25519 key for this host.
 Warpgate  Trust this key? (y/n)

 ✓ Warpgate connected   
                        
 root ~   $       
```

From this point on, you can use this as a normal SSH connection, including SFTP etc.

While your SSH session is running, you'll be able to see its status in the Admin UI: 

<img width="500" alt="image" src="https://user-images.githubusercontent.com/161476/177408495-80268a91-1a21-43bf-b171-2a563a322f5f.png">

Click the shell session entry in the _Recordings_ section for a live view and replay of the terminal session:

<img width="500" alt="image" src="https://user-images.githubusercontent.com/161476/177408609-8fd3dbe9-f5b2-4c16-9599-1e57d07fb03f.png">


# Up next

* [[User authentication and roles]]
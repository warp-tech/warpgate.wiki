In the [previous example](Adding-an-SSH-target), we've reused the Warpgate's `admin` user, which only had a password as its only way to authenticate. Currently, Warpgate supports passwords, public keys or password+public key as authentication methods.

# Changing a user's password

* Generate a new password hash by running `warpgate hash`:

```
$ warpgate hash
✔ Password to be hashed · ********
$argon2id$v=19$m=4096,t=3,p=1$TTUpgSH9+kCF5IEmgFHQOw$i68/xlyobdKwlpH6Ij8FJ/0RzGVmZvNQhISNlHOPQX8
```

_(it can also run in unattended mode: `echo -n 123 | warpgate hash`)_

* Copy the hash (e.g.: `$argon2id$v=19$m=4096,t=3,p=1$TTUpgSH9+kCF5IEmgFHQOw$i68/xlyobdKwlpH6Ij8FJ/0RzGVmZvNQhISNlHOPQX8`) and replace it in the user's entry in the Warpgate config file:

```diff
  users:
    - username: admin
      credentials:
        - type: password
-         hash: "$argon2id$v=19$m=4096,t=3,p=1$59TZnCPSbNg1jL9yAx45bg$UG77LJ9zOYo+elLYmP7D+mGZGexHo0dORYEXueq6Hog"
+         hash: "$argon2id$v=19$m=4096,t=3,p=1$TTUpgSH9+kCF5IEmgFHQOw$i68/xlyobdKwlpH6Ij8FJ/0RzGVmZvNQhISNlHOPQX8"
      roles:
        - "warpgate:admin"
```

* Validate with `warpgate check`.
* Reminder: Warpgate will automatically pick up any changes to the config file as long as it's valid.

# Adding a public key for a user

* Grab the user's public key in OpenSSH format (normally, you can just copy the `~/.ssh/id_<type>.pub` file contents and strip the name, leaving just `<key type> <public key bytes>`, e.g.:

```
ssh-ed25519 AAAAC...bD4I
```

* Now add this key to the user's entry in the Warpgate config file:

```diff
  [...]
  users:
    - username: admin
      credentials:
        - type: password
          hash: "$argon2id$v=19$m=4096,...eq6Hog"
+       - type: publickey
+         key: ssh-ed25519 AAAAC3Nz...D4I
      roles:
        - "warpgate:admin"
  roles:
  [...]
```

* Validate with `warpgate check`

# Requiring multiple authentication factors

Warpgate can require a client to present both a public key and a password.

* Set the `require` property on the user's entry:

```diff
  [...]
  users:
    - username: admin
      credentials:
        - type: password
          hash: "$argon2id$v=19$m=4096,...eq6Hog"
        - type: publickey
          key: ssh-ed25519 AAAAC3Nz...D4I
+     require: [publickey, password]
      roles:
        - "warpgate:admin"
  roles:
  [...]
```

In v0.3+, you can also specify different policies for different protocols, e.g.:

```diff
[...]
  users:
  - username: admin
    credentials:
    - type: publickey
      key: ssh-ed25519 AAAAC3Nz[...]bD4I
    - type: otp
      key: H6fcmPkkQ1d7Y/pDlnGvdJYeyc+xeSbDi52Lgjlf1bA=
+   require:
+     ssh: [publickey, otp]
+     http: [password, otp]
    roles:
    - "warpgate:admin"
[...]
```

# Using roles to assign access

You can use _roles_ to grant a new user access to multiple targets at once (or assign multiple users to a target).

## Adding a new role

* Add it to the `roles:` list:

```diff
  [...]
  roles:
  - name: warpgate:admin
+ - name: qa
  [...]
```

## Assigning a role to a user

* Add the role name to the user's `roles` list:

```diff
  [...]
  users:
    - username: admin
      credentials:
        - type: password
          hash: "$argon2id$v=19$m=4096,...eq6Hog"
      roles:
        - "warpgate:admin"
+       - qa
  roles:
  [...]
```

## Granting all role members access to a target

* Add the role name to the target's `allow_roles`:

```diff
  [...]
  - name: my-target
    allow_roles: 
+   - qa
    - "warpgate:admin"
    ssh:
      host: 192.168.10.20
  [...]
```
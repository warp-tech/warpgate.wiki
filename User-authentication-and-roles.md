In the [previous example](Adding-an-SSH-target), we've reused the Warpgate's `admin` user, which only had a password as its only way to authenticate. Currently, Warpgate supports passwords, public keys or password+public key as authentication methods.

# Changing a user's password

[Log into the Warpgate admin UI](https://github.com/warp-tech/warpgate/wiki/Accessing-the-admin-UI) and navigate to `Config` > `Users` > `admin`, delete the old password and click `Add password` to add a new one. 

<img width="500" alt="image" src="https://github.com/user-attachments/assets/c38d1c73-73f2-4199-93c8-85dba0413c5d">

Users can also manage their own password by clicking their username in the top right corner. This can be globally disabled via `Config` > `Global parameter`.

# Adding a public key for a user

* Grab the user's public key in OpenSSH format (normally, you can just copy the `~/.ssh/id_<type>.pub` file contents and strip the name, leaving just `<key type> <public key bytes>`, e.g.:

```
ssh-ed25519 AAAAC...bD4I
```

* Click `Add public key` and paste it:

<img width="500" alt="image" src="https://github.com/user-attachments/assets/466a509b-88e2-4b1a-a1e6-5c9e7a2064ad">

# Requiring multiple authentication factors

Warpgate can require a client to present both a public key and a password.

* In the `Auth policy` > `SSH` section, uncheck `Any credential` and select both `Password` and `Key`:

<img width="500" alt="image" src="https://github.com/user-attachments/assets/60e3e8cc-0892-453a-b866-20033c4c8988">

# Using roles to assign access

You can use _roles_ to grant a new user access to multiple targets at once (or assign multiple users to a target). 

* Create and remove roles under `Config` > `Roles`.
* Assign roles to users and targets on their respective configuration pages.

This page explains the process of adding a new MySQL target host to Warpgate and allowing users to connect to it.

# Authentication setup

Currently, Wargate can connect to MySQL and MariaDB servers with a username/password via the `mysql_native_password` auth mode.

As a MySQL protocol server, Warpgate only allows secure (TLS) connections and uses `mysql_clear_password` auth mode.

# Enabling MySQL listener

Enable the MySQL protocol in your config file (default: `/etc/warpgate.yaml`) if you didn't do so during the initial setup:

```diff
+ mysql:
+   enable: true
+   certificate: /var/lib/warpgate/tls.certificate.pem
+   key: /var/lib/warpgate/tls.key.pem
```

You can reuse the same certificate and key that are used for the HTTP listener.

# Connection setup

[Log into the Warpgate admin UI](https://github.com/warp-tech/warpgate/wiki/Accessing-the-admin-UI) and navigate to `Config` > `Targets` > `Add target` and give the new MySQL target a name:

<img width="500" alt="image" src="https://github.com/user-attachments/assets/6713615e-3777-4882-a9bc-df2d7109ec53">

Fill out the configuration:

<img width="500" alt="image" src="https://github.com/user-attachments/assets/e2dbc2b0-7ff3-4fcc-87c2-41b9101c97e4">

The target should show up on the Warpgate's homepage:

<img width="500" alt="image" src="https://github.com/user-attachments/assets/deb0af5b-ec4a-46ff-bd76-4339af3d1ba9">

Users will be able to click the entry to obtain connection instructions:

<img width="500" alt="image" src="https://github.com/user-attachments/assets/eeeb7a42-b1dd-45e4-9290-cd3d527e01d7">

# Client setup

You can now use any MySQL/MariaDB client applications to connect through Warpgate with the following settings:

* Host: the Warpgate host
* Port: the Warpgate MySQL port (default: 33306)
* Username: `admin#<target-name>` or `admin:<target-name>`, in this example: `admin#db1`
* Password: your Warpgate admin password
* TLS: enabled
* Cleartext password authentication: allowed

If your client uses a database URL, use: `mysql://<username>#<target>:<password>@<warpgate host>:<warpgate mysql port>?sslMode=required`

While your MySQL session is running, you'll be able to see its status in the Admin UI, including the query log: 

<img width="500" alt="image" src="https://github.com/user-attachments/assets/993f464a-8bf3-4c47-b1d6-c60d06cb6501">


# Up next

* [[User authentication and roles]]
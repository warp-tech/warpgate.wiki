This page explains the process of adding a new HTTP target host to Warpgate and allowing users to connect to it.

> This feature is available in v0.3+

# Connection setup

Add the target host to the targets list in the Warpgate config file (default: `/etc/warpgate.yaml`), for example:

```diff
[...]
  targets:
+   - name: Gitlab
+     allow_roles:
+       - "warpgate:admin"
+     http:
+       url: http://192.168.10.20:8080

    - name: web-admin
      allow_roles:
        - "warpgate:admin"
      web_admin: {}
  users:
[...]
```

In v0.4+, Warpgate you can also include [[Target TLS options]].

Warpgate will automatically pick up any changes to the config file if it's valid, so give it a quick check:

```
$ warpgate check
14:06:56  INFO Using config: "/etc/warpgate.yaml" (users: 1, targets: 2, roles: 1)
14:06:56  INFO No problems found
```

The target should show up on the Warpgate's homepage:

<img width="500" alt="image" src="https://user-images.githubusercontent.com/161476/177399252-d93ea3b7-f348-4aa0-bf6f-16a8ebb439bd.png">


# Accessing the target

Users can either access the target by selecting it on the Warpgate's homepage, with a direct URL:

```
https://<warpgate host>:<port>/?warpgate-target=<name>
```

You can also find a copyable URL in the _Targets_ section of the admin UI:

<img width="500" alt="image" src="https://user-images.githubusercontent.com/161476/177399499-eff2ab23-d878-46bc-9147-b792ed5ee5e0.png">

While the target is active, Warpgate will pass-through all HTTP traffic in this session straight to it. You can return back to the homepage by manually navigating to `/@warpgate`, or by using the injected session menu (shown below). The menu button can be dragged around to stay out of the way and will remember its location.

<img width="500" alt="image" src="https://user-images.githubusercontent.com/161476/177399700-45131120-abe8-4868-b797-1636c9006b7c.png">


# Up next

* [[User authentication and roles]]
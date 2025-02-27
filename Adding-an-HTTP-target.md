This page explains the process of adding a new HTTP target host to Warpgate and allowing users to connect to it.

# Connection setup

[Log into the Warpgate admin UI](https://github.com/warp-tech/warpgate/wiki/Accessing-the-admin-UI) and navigate to `Config` > `Targets` > `Add target` and give the new HTTP target a name:

<img width="500" alt="image" src="https://github.com/user-attachments/assets/65ec9ea0-6294-48ca-ada0-00351a85458d">

Fill out the configuration:

* Target URL: the destination web service, including the protocol (`http://` or `https://`).
* TLS mode: whether to ignore, prefer or require TLS (overrides the URL's protocol).
* Verify certificate: whether to reject untrusted certificates.
* Bind to a domain: link this target to a specific sub-domain of the domain Warpgate is on - see [[HTTP targets on separate domains]]

Example:

<img width="500" alt="image" src="https://github.com/user-attachments/assets/486d0b53-a061-47fb-b901-c29f9e3206fe">

The target should show up on the Warpgate's homepage:

<img width="500" alt="image" src="https://github.com/user-attachments/assets/8a3b036a-c3ff-4720-9255-79b5da6c1c53">

# Accessing the target

Users can either access the target by selecting it on the Warpgate's homepage, with a direct URL:

```
https://<warpgate host>:<port>/?warpgate-target=<name>
```

You can also find a copyable URL in the _Targets_ section of the admin UI:

<img width="500" alt="image" src="https://user-images.githubusercontent.com/161476/189970476-768135f6-80de-451f-86f8-c836e78071de.png">

While the target is active, Warpgate will pass-through all HTTP traffic in this session straight to it. You can return back to the homepage by manually navigating to `/@warpgate`, or by using the injected session menu (shown below). The menu button can be dragged around to stay out of the way and will remember its location.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/65c3604a-173c-43bb-9ec9-59ae29578d75">

# Up next

* [[User authentication and roles]]
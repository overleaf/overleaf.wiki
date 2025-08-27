> [!IMPORTANT] 
> 
> This page has been moved. Please update your bookmarks.
>
> Click [here](https://docs.overleaf.com/on-premises/installation/using-the-toolkit) to be redirected to our new on-premises documentation.

---
<details closed>
<summary>View outdated content </summary>

----

## ! Announcing the Overleaf Toolkit !

The [Overleaf Toolkit](https://github.com/overleaf/toolkit) is the new way to deploy and manage Overleaf Community Edition and Server Pro.

We encourage new Overleaf users to get started with the Toolkit [Quick Start Guide](https://github.com/overleaf/toolkit/blob/master/doc/quick-start-guide.md), instead of using this guide. The instructions on this wiki will remain in place for existing docker-compose based deployments.

----


The Overleaf Server Pro image is used and configured in the same way as the open-source Overleaf Docker image. Instead, use the image `quay.io/sharelatex/sharelatex-pro` in your [docker-compose.yml](https://github.com/sharelatex/sharelatex/blob/master/docker-compose.yml).

Overleaf Toolkit users: Please see the [Toolkit documentation for switching to Server Pro](https://github.com/overleaf/toolkit/blob/master/doc/getting-server-pro.md#switching-your-installation-to-server-pro).


## Obtaining Server Pro Image

First use your Server Pro credentials to log in:

```
docker login quay.io
Username: <sharelatex+your_key_name>
Password: <your key>
```

Then you can pull the image using Docker:

```
$ docker pull quay.io/sharelatex/sharelatex-pro:latest
```

## A Note on the Host Environment and Support

We _strongly_ recommend you run Server Pro on a recent version of Ubuntu, with a recent version of Docker. It's possible to run Server Pro on many other systems, but it will be much more difficult for us to offer support for systems that are far from the default Ubuntu/Docker setup. We also can't offer support for problems with Docker itself.


## Updating Image versions

First of all, read the instructions in [Upgrading Containers](https://github.com/overleaf/overleaf/wiki/Upgrading-Containers) section.

If you're explicit version numbering for the Docker images in [docker-compose.yml](https://github.com/sharelatex/sharelatex/blob/master/docker-compose.yml). For example, `quay.io/sharelatex/sharelatex-pro:2.0.0`. In this case, use the new version number should be enough.

If you're not using any version number (as in `quay.io/sharelatex/sharelatex-pro`), or you're using `latest` (`quay.io/sharelatex/sharelatex-pro:latest`), you need to `pull` again the latest version of the image before restarting Server Pro:

```
$ docker pull quay.io/sharelatex/sharelatex-pro:latest
```

## Where to go next

The basic configuration can be found on the [quickstart guide](https://github.com/sharelatex/sharelatex/wiki/Quick-Start-Guide) page, with customizations such as [LDAP](https://github.com/sharelatex/sharelatex/wiki/Server-Pro:-LDAP-Config) and [Sandboxed Compiles](https://github.com/sharelatex/sharelatex/wiki/Server-Pro:-sandboxed-compiles) available in the Server Pro image.

</details>
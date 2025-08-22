> [!IMPORTANT] 
> 
> This page has been moved. Please update your bookmarks.
>
> Click [here](https://docs.overleaf.com/on-premises/getting-started/server-pro-infrastructure) to be redirected to our new on-premises documentation.

---
<details closed>
<summary>View outdated content </summary>

## Services ##
The Server Pro infrastructure comprises four primary services: `sharelatex`, `git-bridge` (optional), `mongo` and `redis`. The `sharelatex` service, which runs the main Server Pro application, depends on the `mongo` and `redis` services for its database and caching/real-time functionalities and the `git-bridge` to handle the [Git integration ](https://github.com/overleaf/overleaf/wiki/Git-Integration) (optional). The only port published on the host machine is port 80, which is by the `sharelatex` container. 

Server Pro also optionally supports [S3 compatible storage](https://github.com/overleaf/overleaf/wiki/S3) for project files and full project history as well as being able to proxy access to the main [Overleaf documentation site](https://www.overleaf.com/learn). For more information, see our guide on [Adding learn pages](https://github.com/overleaf/overleaf/wiki/Server-Pro:-Adding--learn-pages).

**Note:** If required, MongoDB and Redis can be externalised using environment variables to point to external services. For more information, see [Configuring Overleaf](https://github.com/overleaf/overleaf/wiki/Configuring-Overleaf) if you are using Docker Compose and [overleaf.rc](https://github.com/overleaf/toolkit/blob/master/doc/overleaf-rc.md) if using the Toolkit. 

## Compiling ##
For [Sandboxed Compiles](https://github.com/overleaf/toolkit/blob/master/doc/sandboxed-compiles.md), the `sharelatex` container will orchestrate the creation of new containers to handle project compiles, it does this via the Docker socket on the host machine. You can read more about the editor and end-to-end compile/caching process [here](https://github.com/overleaf/overleaf/wiki/Editor-and-Compile-Process).

## Networking ##
Communication between containers is facilitated through Docker's internal DNS resolution via a dedicated bridge network, and no firewalls are enabled. By default, the above services use their respective standard ports but are configurable by environment variables. The `sharelatex` container uses port 80 for external web access (served by Nginx), the `mongo` container uses port 27017 and `redis` uses port 6379. 

For customers using our managed solution [Overleaf Toolkit](https://github.com/overleaf/toolkit), you can optionally [enable a TLS proxy](https://github.com/overleaf/toolkit/blob/master/doc/tls-proxy.md) for terminating HTTPS connections using Nginx via an environment variable. Alternatively, you can use your existing TLS proxy. 

**Note:** You can view a diagram explaining the flow of requests [here](https://github.com/overleaf/toolkit/blob/master/doc/tls-proxy.md).

## Summary ##
* Outside the Docker network, only port 80 is accessible and bound to Nginx.

  **Note:** The `sharelatex` container runs many [services](https://github.com/overleaf/overleaf/tree/main/services) that communicate with each other via HTTP. However, these ports are **not** accessible from outside the Docker network. 

* Inside the Docker network, Overleaf services, MongoDB, Redis and Git Bridge can talk to each other freely.
* Inside [Sandboxed Compiles](https://github.com/overleaf/toolkit/blob/master/doc/sandboxed-compiles.md) containers, no network is available.

</details>
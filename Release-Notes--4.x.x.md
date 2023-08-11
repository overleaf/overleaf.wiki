# Server Pro 4.0.6

Release date: 2023-08-10

Image ID: `da6f6f617532` (Community Edition Image ID: `504b19c82c27`)

- Bring back the [History Migration Cleanup Script](https://github.com/overleaf/overleaf/wiki/Full-Project-History-Migration#clean-up-legacy-history-data) with a fix to free up mongo storage space.

  > [!NOTE]
  > We advise customers to re-run the script again as per the documentation.

# Server Pro 4.0.5

Release date:  2023-07-20

- Server Pro Image ID: `bd37a572f01a`
- Community Edition Image ID: `883bb853c896`
- Git Bridge Image ID: `9bfd98050a43`

### Bugfixes

- Fixes numbers replaced by underscores when downloading projects ([overleaf/overleaf/issues/1133](https://github.com/overleaf/overleaf/issues/1133)).

### Other changes

- Security updates.

# Server Pro 4.0.4

Release date: 2023-07-14

- Server Pro Image ID: `bcec664460d0`
- Community Edition Image ID: `1cf00822f942`
- Git Bridge Image ID: `9bfd98050a43`

This release includes security updates.

# Server Pro 4.0.3

Release date: 2023-06-29

- Server Pro Image ID: `963eb95c3c86`
- Community Edition Image ID: `380e3cb72a42`
- Git Bridge Image ID: `9bfd98050a43`

Fixes a bug preventing anonymous users from adding changes to the Project History.

# Server Pro 4.0.2

Release date: 2023-06-08

- Server Pro Image ID: `aa27991a39a7`
- Community Edition Image ID: `26c75dfb6485`
- Git Bridge Image ID: `9bfd98050a43`

Fixes a bug navigating through the documentation pages when `SHARELATEX_PROXY_LEARN=true`.


# Server Pro 4.0.1

Release date: 2023-05-30

- Server Pro Image ID: `3014d696b579` 
- Community Edition Image ID: `26c75dfb6485`
- Git Bridge Image ID: `9bfd98050a43`

**Important**: Before upgrading to this new major version you will need to first upgrade your Overleaf Server Pro instance to version [3.5.10](https://github.com/overleaf/overleaf/wiki/Release-Notes-3.x.x#server-pro-3510) and migrate your projects to the new Full Project History system. Server Pro 4.0.0 will fail to start unless all the projects have been migrated.

Read [Full Project History migration instructions](https://github.com/overleaf/overleaf/wiki/Full-Project-History-Migration).

This major release includes database migrations. Please ensure you have a [database backup](https://github.com/overleaf/overleaf/wiki/Data-and-Backups) before upgrading.

MongoDB now needs to run as a Replica Set. If you use an external Mongo database, you might already be running a replica set. If you use the Overleaf Toolkit you just need to pull the Toolkit's latest version. If you don't use the Toolkit, please see the instructions at the end of these release notes.

We’ve also updated the version of Redis to `6.2`. This change requires no action other than updating the image version. If you’re using the Overleaf Toolkit, add the environment variable `REDIS_IMAGE=redis:6.2` to config/overleaf.rc (or update the version, if it was already defined). If you’re using a custom `docker-compose.yml`, change the `redis` container image to `redis:6.2`.

### New Features (Server Pro only)

- [Overleaf Git integration](https://www.overleaf.com/learn/how-to/Using_Git_and_GitHub#The_Overleaf_Git-Bridge) – See the documentation for [instructions](https://github.com/overleaf/overleaf/wiki/Git-Integration) to set up the git-bridge in your Server Pro install. 
- [Enhanced Rich Text functionality](https://www.overleaf.com/blog/the-updated-rich-text-editor-simplifies-team-collaboration) – Rich-text commenting and tracked changes.
- Support documentation for [horizontal scaling](https://github.com/overleaf/overleaf/wiki/Horizontal-Scaling), which allows for increased computing resources for large deployments

### New Features for Overleaf Community Edition and Server Pro

- A new [Source editor](https://www.overleaf.com/blog/were-retiring-our-legacy-source-editor) in addition to the Legacy editor will be available to users. (The Legacy editor will eventually be retired. If users have any feedback or issues, [please fill out this form](https://forms.gle/cf8UNM4kdorpYTmK9).) The new Source editor provides better accessibility, and better support for non-latin text.

- Deleted projects and users can be automatically cleaned up after 90 days. This is an opt-in feature that can be enabled by setting the `ENABLE_CRON_RESOURCE_DELETION` environment variable. See the [configuration documentation](https://github.com/overleaf/overleaf/wiki/Configuring-Overleaf). 


### Other changes

- TeXLive 2023 is now the default version for instances not running Sandboxed Compiles.
- The limit on a project’s editable content size (the sum of sizes of all editable files) has been increased from 5MB to 7MB.
- General performance and stability improvements to the application, along with many small improvements and bug fixes.

### Manually setting up MongoDB as a replica set

The following instructions are not necessary if you use the Overleaf Toolkit or if you use an external Mongo database already configured as a replica set.

If you run MongoDB with `docker-compose`, add the following command to the `mongo` container configuration:

```
mongo:
    command: "--replSet overleaf"
```

Restart the mongo container then start a mongo shell with `docker-compose exec -it mongo mongo`. In that shell, run the following command to initiate the replica set:

```
rs.initiate({ _id: "overleaf", members: [ { _id: 0, host: "mongo:27017" } ] })
```
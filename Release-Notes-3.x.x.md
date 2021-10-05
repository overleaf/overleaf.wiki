# Server Pro 3.0.1

Release date: 2021-10-05

Image ID: `5e87b3c5ad41` (Community Edition Image ID: `9155d8a13aaa`)

This major release includes migrations that update the database in a backwards incompatible format. **Please ensure you have a [database backup](https://github.com/overleaf/overleaf/wiki/Backup-of-Data) before upgrading**, in case of roll-back you will not be able to read data in the new format.

This update brings general performance and stability improvements to the application, along with many small improvements and bugfixes. 

We've recently updated the way we tag our docker images. In addition to `3.0.1`, we're also tagging the new version as `3` and `3.0`, representing the latest major and minor versions for the `3.x.x` branch respectively. These new tags will be updated again when a new minor or hotfix version is published.

`latest` tag won't be immediately updated to this new major version. If you're using a `docker-compose.yml` please update your `image` tag to `3`, `3.0` or `3.0.1`. [Toolkit](https://github.com/overleaf/toolkit) users can continue using the [`bin/upgrade`](https://github.com/overleaf/toolkit/blob/master/doc/upgrading.md) script as usual.

**Important**: before upgrading to this new major version you need to upgrade to version `2.7.1` first.
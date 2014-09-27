Welcome to SpaceGDN a central game server repository.

## FAQ

#### What is SpaceGDN?

SpaceGDN is an application aimed at providing a central source for otherwise decentralized, non-standard game packs - such as Minecraft modpacks. It can list pack information, as well as downloading, compiling, and modifying packs to prepare them for production. For example, the Minecraft Feed The Beast packs require Forge data to be loaded into them in order to run. SpaceGDN can download these packs, patch in the Forge data, and then serve them from the local filesystem.

#### Is SpaceGDN Production-Ready?

Yes! It has been in use for many months now, at commercial providers such as [MCProHosting](https://mcprohosting.com/) and [Host-Blaze](http://host-blaze.net/), and in SaaS applications, namely [SpaceCP](http://spacecp.xereo.net/)! Since June, when [Sentry](http://getsentry.com/)-based tracking began, there have been zero fatal errors which occurred on any properly set-up SpaceGDN instance.

#### How do I report errors?

You have a couple options:

 - Open an issue on this repository.
 - Message connor [at] peet.io to get a Sentry DSN, if you want to send Sentry errors directly to us.

#### Where can I find implementations/client libraries?

There have been several implementations of SpaceGDN client APIs in various languages:

##### Version 2 Clients:

 * **Python**: [totokaka/pySpaceGDN#v2.0.0](https://github.com/totokaka/pySpaceGDN/tree/v2.0.0)
 * **PHP**: [mcprohosting/spacegdn-bridge#2.0](https://github.com/MCProHosting/spacegdn-bridge/tree/2.0)

##### Version 1 (deprecated) Clients:

 * **PHP**: [mcprohosting/spacegdn-bridge](https://github.com/MCProHosting/spacegdn-bridge)
 * **JavaScript**: [connor4312/spacegdn-bridge](https://github.com/connor4312/spacegdn-bridge)
 * **Python**: [totokaka/pySpaceGDN](https://github.com/totokaka/pySpaceGDN)
 * **Java**: [boboman13/SpaceGDN-Java](https://github.com/boboman13/SpaceGDN-Java)
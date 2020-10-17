To use ban you need the following requirements:
* An **online mode** [Velocity](https://www.velocitypowered.com/) server.
* A [permissions plugin](https://forums.velocitypowered.com/search?q=permission%20category%3A6).
* A MariaDB instance.
  There will be support for PostgreSQL and more in the future.

## Installation

1. Download the latest version of ban from our [Jenkins](https://ci.incendo.org/job/ban/),
   or [build it yourself](https://github.com/Incendo/ban#building)
1. Drop the ban jar into Velocity's `plugins` folder.
1. Start the proxy.
   You *will* receive an error message. This is expected, as you have not
   yet configured a database.
1. Configure the database details in `plugins/ban/config.conf`. See the
   [configuration page](https://github.com/aurorasmiles/ban/wiki/Configuration#sql-configuration)
   for more information about configuration.
1. Restart your proxy.

If you have any questions about the installation process, feel free to join our
[Discord](https://discord.incendo.org).

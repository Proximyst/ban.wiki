To use ban you need the following requirements:
* An **online mode** [Velocity](https://www.velocitypowered.com/) server
* A [permission plugin](https://forums.velocitypowered.com/search?q=permission%20category%3A6)
* A MariaDB instance

## Installation
1. Download the latest version of ban (insert download link here) or [build ban yourself](https://github.com/Incendo/ban#building)
2. Drop the ban jar into velocitys `plugins` folder
3. Start the proxy (you will receive an error message, this is normal since you have not configured a database yet.)
4. Configure the MariaDB details in `plugins/ban/config.conf`. See the [configuration page](https://github.com/aurorasmiles/ban/wiki/Configuration#sql-configuration) for more information about that
5. Restart your proxy  

Done!  
If you have any questions about the installation process, feel free to join our [Discord](https://discord.gg/aykZu32)
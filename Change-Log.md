## 1.0.1

* Fix #312 for Mailcatcher - Install ruby-1.9.1-dev
* Added mpm_event for Apache - better performance with PHP-FPM
* Fix #357 for MongoDB - Install correct package due to updates in how MongoDB distributes its deb package
* Changed PHP-FPM run-as user/group to `vagrant` to handle permissions better when writing to files (not a good setting for production use!)
* Added user `vagrant` to secondary group `www-data` within Apache and Nginx installs.

## 1.0.0

* Stable 1.0.0 release to kick off semver.
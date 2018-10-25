Install using Chassis http://docs.chassis.io/en/latest/quickstart/

- http://docs.chassis.io/en/latest/quickstart/

1. `git clone --recursive https://github.com/Chassis/Chassis chassis-helphub`

1. `cd chassis-helphub`

1. `git clone https://github.com/Kenshino/HelpHub.git wp-content`

1. `cd wp-content`

1. Run `npm install`

1. Run `grunt`

1. Run `cd ..`

1. Run `vagrant up`

1. Copy this [config.local.yaml](https://gist.github.com/carl-alberto/5fc898ae35ed2912d0e12676f6fd4f95) configuration file in the chassis-helphub folder. 

1. Create a new `extensions/phpini/modules/phpini/templates/custom.ini.erb` file and add `allow_url_include = On` on a line of its own.

1. Run `vagrant up --provision`

1. Visit `http://helphub.local/phpinfo.php` to confirm `allow_url_fopen` and `allow_url_include` are both `On`

1. Login via `http://helphub.local/wp/wp-login.php` using `admin` and `password` :boom:

1. Activate the bbPress plugin.

1. Activate the Support HelpHub plugin.

1. Activate the WordPress.org Support theme.

1. Under `Settings -> Permalinks` in the dashboard, change to the "Post Name" option and save changes.

1. Open `http://helphub.local`.At this point you will have something like this: https://cloudup.com/iiHKmB0XGvF

1. Follow the [import database instructions](https://github.com/Kenshino/HelpHub/blob/master/CONTRIBUTING.md#import-database) to import the data

1. Done, what do you think? If things don't work as you hoped please create an issue, or a pull request :smile:
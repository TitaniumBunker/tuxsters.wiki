Tuxsters is based on Composer and Laravel - these instructions are Linux (ubuntu) related.

so - first up : Install php

    sudo apt-get install php5-cli
    sudo apt-get install php5-mcrypt
    sudo php5enmod mcrypt
    sudo apt-get install -y php5-sqlite
    sudo apt-get install sqlite3

now install composer : 

    curl -sS https://getcomposer.org/installer | php

to make it globally accessible, you can move Composer to /use/local/bin
 
    sudo mv composer.phar /usr/local/bin/composer

meaning that commands can be run by issuing composer, rather than composer.phar


## setting up a blank database ##
    sqlite3 storage/database.sqlite ""

## Running the database migrations - generating a basic structure
    php artisan migrate



## ok - so i downloaded it all - how to I blast the database and get it all running : 

    sqlite3 storage/database.sqlite ""
    php artisan migrate
    php artisan db:seed



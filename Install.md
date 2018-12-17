# Required
* php 7.2
* node v10.11.0
* yarn 1.12.3
* PostgreSQL 10.5 

# Install
* `git clone https://github.com/afanasiev-vo/calories.git`
* `cd calories`
* `composer install`
* `yarn install`
* `composer dump-autoload`
* `cp .env.exmaple .env` and edit `.env`
* `php artisan key:generate`
* `php artisane migrate`
* `php artisan db:seed`
* `php artisan storage:link`
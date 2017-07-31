# Setup

## Steps:
 - `git clone https://github.com/anthonybeckford/app4.git`
 - `composer install`

### .env[.local|.staging|].php
The below file must be created on local  (no env specification) if it does not exist. The required values, with examples, are shown below.
    <?php
    
    return [
    'DB_HOST' => '127.0.0.1',
    'DB_USER' => 'root',
    'DB_PASS' => '',
    'DB_NAME' => 'sony'
    ];

#### run the following artisan commands:-
* php artisan migrate
* php artisan db:seed --class=ResourcesTableSeeder




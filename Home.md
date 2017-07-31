# Setup

## Steps:
 - `git clone https://github.com/anthonybeckford/app4.git`
 - `composer install`

### .env.local.php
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

#### Security Info
Only a logged in and paid member will have access to the 'Paid Members Only' section of the site. This area of the site will give access to protected images. The user model has the business logic which enforces this.

The 'precious' members only images are protected and not visible from the public directory.  The protected image directory is setup in the root directory of Laravel.  
The animal images are only visible via the site and cannot be downloaded.  Protected images are embedded directly into the web page itself and right clicking of images is disabled.  This adds further protection to stop the illegal distribution of members only assets.



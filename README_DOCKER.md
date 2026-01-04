Docker setup for Laravel

1) Build and start containers:
   docker-compose up --build -d

2) Follow logs for the app to complete initialization:
   docker-compose logs -f app

3) The application will be available at http://localhost:28000
   MySQL is reachable on port 23306 (host) -> 3306 (container)

Notes:
- init.sh will attempt to create a new Laravel project in the mounted directory if none exists and run composer require for spatie/laravel-permission and the xentixar plugin.
- If Laravel Boost has a different composer package name, install it manually inside the app container:
   docker exec -it laravel_app bash
   cd /var/www
   composer require <correct-package-name>
- After packages are installed, run migrations and publish vendor assets as needed inside the container.

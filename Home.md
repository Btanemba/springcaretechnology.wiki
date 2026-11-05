Welcome to the springcaretechnology wiki!

# 1. Copy all updated files into your live application root
cp -r springcaretechnology/PERSISTENCE/SpringCare_Technology/* .

# 2. Run your new database migrations
php artisan migrate

# 3. Clear Laravel caches so it detects the new routes & views
php artisan optimize:clear

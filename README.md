# Redis Set-up for Laravel
- install Redis 
```bash
sudo apt update
sudo apt install php8.4-redis
```

- Verify installation
```bash
php8.4 -m | grep redis
```
the result should be: redis

- Edit the .env to be like this
```text
SESSION_DRIVER=redis
QUEUE_CONNECTION=redis
CACHE_STORE=redis

REDIS_CLIENT=phpredis
REDIS_HOST=127.0.0.1
REDIS_PASSWORD=null
REDIS_PORT=6379
```
- Then run
```bash
php artisan config:clear
php artisan optimize:clear
```

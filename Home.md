# Queue Management System

ubuntu 18.04 | php7.2 | laravel 5.8

1. sudo apt install php<your-version>-bcmath 
2. install RabbitMQ (https://computingforgeeks.com/how-to-install-latest-rabbitmq-server-on-ubuntu-18-04-lts/)
3. create database named `qms`
4. create `.env` file and copy `.env.example` to `.env`
5. run `php artisan migrate`
6. run `php artisan db:seed`
7. run `php artisan db:seed --class=CustomersTableSeeder`. This will start Stored Procedure which will insert 30.000 test customers. it will take some time((.
8. run `composer install`

## Home page

On the left side you can see Customer filters and message group creation section

On the right side you can see Active Queues

![main window](https://i.ibb.co/LnYssmQ/Screenshot-from-2019-06-17-23-45-10.png)

## How It Works

1. Filter customers
2. Add message group name 
3. Press `Send Messages`
4. Open terminal and go to project root directory 
5. Run `php artisan queue:work`
6. Open Another terminal go to project root directory
7. Run `php artisan rabbit-worker`

If there will be queued messages the worker will start to process them.
Go to home page and check `Current Jobs`. Number of messages will start decrease. 
**No need to reload page.**

## RabbitMQ Dashboard
Open RabbitMQ dashboard with `http://localhost:15672` url 

![Rabbit MQ](https://i.ibb.co/8jHmmWf/Screenshot-from-2019-06-17-23-45-29.png)
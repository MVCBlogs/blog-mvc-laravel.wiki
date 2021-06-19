# Requirements
* Visual Studio Code
* PHP (Programming Language) and Composer (Dependencies Manager)
* Wampserver
# Installation
## Wampserver
1. Get Visual C++ library: https://support.microsoft.com/es-es/topic/descargas-m%C3%A1s-recientes-compatibles-de-visual-c-2647da03-1eea-4433-9aff-95f26a218cc0, it’s recommended to install both versions (x86 and x64):

<a href="https://imgbb.com/"><img src="https://i.ibb.co/QvgM0KN/visual.png" alt="visual" border="0"></a>

2. Download WampServer: https://www.wampserver.com/en/, and install it:

* Choose the language.
* Accept the license.
* Choose these components: PHP, MariaDB, and MySQL

<a href="https://imgbb.com/"><img src="https://i.ibb.co/6bSd2Mc/val2.png" alt="val2" border="0"></a>

* Choose folder destination (it should be Local Disk C) and then install.

* Change the browser (**Optional step**): 

<a href="https://imgbb.com/"><img src="https://i.ibb.co/jJR9chf/val3.png" alt="val3" border="0"></a>

<a href="https://imgbb.com/"><img src="https://i.ibb.co/KGfHKkT/val4.png" alt="val4" border="0"></a>


3. Start WampServer and wait for a few minutes until all services are running (green color means it):

<a href="https://imgbb.com/"><img src="https://i.ibb.co/g4h7vHM/Imagen5.png" alt="Imagen5" border="0"></a>

_If it does not work, **restart all services** or use another program:_
Xampp -> https://www.apachefriends.org/es/download.html 

4. Create a database, go to http://127.0.0.1/phpmyadmin/ and write in username **root** and we’ll get access:

<a href="https://imgbb.com/"><img src="https://i.ibb.co/cQWLxkH/Imagen6.png" alt="Imagen6" border="0"></a>

5. Click on **New**, write the name **blog_laravel** and create it.

<a href="https://ibb.co/mC78NXv"><img src="https://i.ibb.co/KjHwKLN/Imagen7.png" alt="Imagen7" border="0"></a>

## PHP Configuration

1. Search for environment variables on your O.S:

<a href="https://imgbb.com/"><img src="https://i.ibb.co/zr7x2cF/Imagen8.png" alt="Imagen8" border="0"></a>

2. Follow the next steps:

<a href="https://imgbb.com/"><img src="https://i.ibb.co/mGyWjK8/nuev.png" alt="nuev" border="0"></a>

<a href="https://imgbb.com/"><img src="https://i.ibb.co/4WTg5cZ/varia2.png" alt="varia2" border="0"></a>

<a href="https://imgbb.com/"><img src="https://i.ibb.co/vdQzyN4/varia3.png" alt="varia3" border="0"></a>

3. Go to _Local Disk C->WAMP64->BIN->PHP->PHP7.3.21_ and select the address:

<a href="https://imgbb.com/"><img src="https://i.ibb.co/wpZqKSk/Imagen12.png" alt="Imagen12" border="0"></a>

4. Copy here and accept:

<a href="https://imgbb.com/"><img src="https://i.ibb.co/sws1gLk/Imagen13.png" alt="Imagen13" border="0"></a>

5. Check if it’s really installed by opening **System Symbol** and writing: `php --version`

<a href="https://imgbb.com/"><img src="https://i.ibb.co/9Yq54Np/Imagen14.png" alt="Imagen14" border="0"></a>

## Composer

1. Download Composer, https://getcomposer.org/download/ and **install for all users**:

<a href="https://imgbb.com/"><img src="https://i.ibb.co/TwtLjS8/Imagen15.png" alt="Imagen15" border="0"></a>

2. Click **"next"** until installation is over. Then check in your System Symbol by writing: `composer --version`

<a href="https://imgbb.com/"><img src="https://i.ibb.co/jbQPk7p/Imagen16.png" alt="Imagen16" border="0"></a>

## Visual Studio Code

1. Download and install Visual Studio Code (Select your current O.S): https://code.visualstudio.com/download.

## Blog MVC Laravel

1. Download the project from GitHub: https://github.com/MVCBlogs/blog-mvc-laravel/ (download it as a .zip):

<a href="https://imgbb.com/"><img src="https://i.ibb.co/xMsPBPT/Imagen17.png" alt="Imagen17" border="0"></a>

2. Open Visual Studio and open the project folder (once you have unzipped it), on left side should look like this:

<a href="https://imgbb.com/"><img src="https://i.ibb.co/27X6CRW/laravel-vs.png" alt="laravel-vs" border="0">

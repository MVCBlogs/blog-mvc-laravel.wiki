# Requirements
* Visual Studio Code
* PHP (Programming Language) and Composer (Dependencies Manager)
* Wampserver
# Installation
## Wampserver
(PHP comes included), Before to install it, you need to get first Visual C++ library: https://support.microsoft.com/es-es/topic/descargas-m%C3%A1s-recientes-compatibles-de-visual-c-2647da03-1eea-4433-9aff-95f26a218cc0, it’s recommended to install both versions:

<a href="https://imgbb.com/"><img src="https://i.ibb.co/QvgM0KN/visual.png" alt="visual" border="0"></a>

Now download wampserver, https://www.wampserver.com/en/, and install it:

* Choose the language.
* Accept the license.
* Choose these components: PHP, MariaDB, MySQL

<a href="https://imgbb.com/"><img src="https://i.ibb.co/6bSd2Mc/val2.png" alt="val2" border="0"></a>

* Choose folder destination (Should be Local Disk C:) and now install.

* **Optional**, Change the browser: 

<a href="https://imgbb.com/"><img src="https://i.ibb.co/jJR9chf/val3.png" alt="val3" border="0"></a>
<a href="https://imgbb.com/"><img src="https://i.ibb.co/KGfHKkT/val4.png" alt="val4" border="0"></a>


Now Start WampServer and wait for a few minutes until all services are running (green color means it):

<a href="https://imgbb.com/"><img src="https://i.ibb.co/g4h7vHM/Imagen5.png" alt="Imagen5" border="0"></a>

_If it does not work, **restart all services** or use another program:_
Xampp -> https://www.apachefriends.org/es/download.html 

Now we need to create a database, so we need to go to http://127.0.0.1/phpmyadmin/ and write in username **“root”** and we’ll get access:

<a href="https://imgbb.com/"><img src="https://i.ibb.co/cQWLxkH/Imagen6.png" alt="Imagen6" border="0"></a>

Then, we click in “**New**” and write the name **blog_laravel** and create it.

<a href="https://ibb.co/mC78NXv"><img src="https://i.ibb.co/KjHwKLN/Imagen7.png" alt="Imagen7" border="0"></a>

## PHP Configuration

Now PHP is installed but we need to configurate it in our system like this, search for:

<a href="https://imgbb.com/"><img src="https://i.ibb.co/zr7x2cF/Imagen8.png" alt="Imagen8" border="0"></a>

Then, follow the next steps:

<a href="https://imgbb.com/"><img src="https://i.ibb.co/mGyWjK8/nuev.png" alt="nuev" border="0"></a>

<a href="https://imgbb.com/"><img src="https://i.ibb.co/4WTg5cZ/varia2.png" alt="varia2" border="0"></a>

<a href="https://imgbb.com/"><img src="https://i.ibb.co/vdQzyN4/varia3.png" alt="varia3" border="0"></a>

To add PHP, go to _Local Disk C->WAMP64->BIN->PHP->PHP7.3.21_ and select the address:

<a href="https://imgbb.com/"><img src="https://i.ibb.co/wpZqKSk/Imagen12.png" alt="Imagen12" border="0"></a>

Copy here and accept:

<a href="https://imgbb.com/"><img src="https://i.ibb.co/sws1gLk/Imagen13.png" alt="Imagen13" border="0"></a>

Check if it’s really installed by opening **System Symbol** and writing: _**php --version**_

<a href="https://imgbb.com/"><img src="https://i.ibb.co/9Yq54Np/Imagen14.png" alt="Imagen14" border="0"></a>

## Composer

Download Composer, https://getcomposer.org/download/, and **install for all users**:

<a href="https://imgbb.com/"><img src="https://i.ibb.co/TwtLjS8/Imagen15.png" alt="Imagen15" border="0"></a>

Then just click **"next"** until installation is over. Then check in your System Symbol by writing: **_composer --version_**

<a href="https://imgbb.com/"><img src="https://i.ibb.co/jbQPk7p/Imagen16.png" alt="Imagen16" border="0"></a>

## Visual Studio Code

Download and install Visual Studio Code(Select your current O.S): https://code.visualstudio.com/download.

## GitHub

Download the project from GitHub -> https://github.com/MVCBlogs/blog-mvc-laravel (Download it as a .zip):

<a href="https://imgbb.com/"><img src="https://i.ibb.co/xMsPBPT/Imagen17.png" alt="Imagen17" border="0"></a>

Open Visual Studio and open the project folder (Once you have unzipped it), on left side should look like this:

<a href="https://imgbb.com/"><img src="https://i.ibb.co/jHkNFKh/Imagen18.png" alt="Imagen18" border="0"></a>

Now go to “**Terminal**” and click in “**New terminal**” And write **_composer install_**:

<a href="https://ibb.co/PZhjCvK"><img src="https://i.ibb.co/7JWCydP/terminalpython.png" alt="terminalpython" border="0"></a>

<a href="https://imgbb.com/"><img src="https://i.ibb.co/sKRZ4pQ/Imagen19.png" alt="Imagen19" border="0"></a>

Now we need to create a **_.env_** file:

<a href="https://ibb.co/sbwHtBT"><img src="https://i.ibb.co/0mMtQw0/Imagen20.png" alt="Imagen20" border="0"></a>

After creating it, copy everything what’s inside “_**.env.example**_” in “_**.env**_” and save it(Ctrl+S):

<a href="https://imgbb.com/"><img src="https://i.ibb.co/gzk4P03/Imagen21.png" alt="Imagen21" border="0"></a>

Now go back to terminal and write _**php artisan key:generate**_:

<a href="https://imgbb.com/"><img src="https://i.ibb.co/qnRYhkr/Imagen22.png" alt="Imagen22" border="0"></a>

Then write **_php artisan migrate_** to create database tables.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/Gp7H6SJ/Imagen23.png" alt="Imagen23" border="0"></a>

Finally, write _**php artisan serve**_ to run the application and copy that URL on your browser:

<a href="https://imgbb.com/"><img src="https://i.ibb.co/tzf320J/Imagen24.png" alt="Imagen24" border="0"></a>

<a href="https://imgbb.com/"><img src="https://i.ibb.co/jDXmLkG/Imagen25.png" alt="Imagen25" border="0"></a>
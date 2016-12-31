Chivalry Engine has some requirements for your server. Luckily for you, they're pretty standard for most hosts. The idea was to allow users to even host the game on free hosts, which we don't recommend, but it is possible.  
  
**REQUIREMENTS**  
1. Web-server with PHP Version 5.5.0 or newer.  
2. Database with MySQLi support! (MySQL will **never** be supported)  
3. Writable game folder  
4. OpenSSL access.  
5. Password Hash access.  
  
On the hardware side of things, more is usually better. If your game starts to lag, it likely means you need to adopt faster storage (Solid State Drives) or add more RAM.  
  
**NOTE:** If you're getting errors about fields not having a default value, turn off STRICT_TRANS_TABLES in PHPMyAdmin.
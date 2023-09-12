Setting Up and Use
1. [XAMPP](#xampp)
## XAMPP
XAMPP is a free PHP develop environment which can be used as a server for SQL databases. 

### Setting up
1. XAMPP can be downloaded from: https://www.apachefriends.org/index.html
2. Follow the download instructions and ensure MySQL package is downloaded.
3. Access and control XAMPP using the **XAMPP Control Panel**
4. Under Actions start Apache and MySQL
> * Default Apache server = localhost:80
> * Default MySQL server = localhost:3306
5. Go to [localhost:80](http://localhost/dashboard/)
6. Click "phpMyAdmin" on the Navigation Bar
7. Click "Databases" and create a new database called "dragon_boat"

`config = { user: 'root', 
password: '',
server: 'localhost',
database: 'dragon_boat' }`

### Changing Password
1. Enter "phpMyAdmin" from Apache dashboard
2. Click "User accounts" 
3. Click "Edit priviledges" for root:localhost
4. Click "Change password"
5. After writing the new password, click "Go"

After changing your password: 
`config = { user: 'root', 
password: 'your password',
server: 'localhost',
database: 'dragon_boat' }`
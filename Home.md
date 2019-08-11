Instalar Complementos:

npm install --save express body-parser

npm install nodemon --save-dev

npm install --save sequelize mysql2

npm install passport jsonwebtoken passport-jwt --save


-- Importamos comandos mysql 
export PATH="/usr/local/mysql/bin:$PATH”

-- Accedemos a mysql 
mysql -u root -p

-- Configuramos el nombre usuario root de acceso a mysql 
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY ‘mysql123';

'mysql123' -- Nueva contraseña

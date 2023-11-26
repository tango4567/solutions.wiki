1. SHOW DATABASE;
2. CREATE USER 'new_user'@'localhost' IDENTIFIED BY 'password';
3. GRANT ALL PRIVILEGES ON your_database.* TO 'new_user'@'localhost';
4. FLUSH PRIVILEGES;
5. EXIT;
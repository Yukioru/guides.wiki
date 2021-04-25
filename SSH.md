1. Генерируем SSH ключ
   ```
   ssh-keygen -o -a 100 -t ed25519 -C "name@email.com"
   ```
   Указываем passphrase

2. Передаём сгенерированный ключ на сервер
   ```
   cat id_ed25519.pub | ssh user@hostname "cat >> ~/.ssh/authorized_keys"
   ```

3. Указываем в конфиге .ssh/config алиас
   ```
   HOST name
     HostName ip
     USER username
   ```

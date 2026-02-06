
## Генерація SSH ключа локально (PowerShell або CMD)
Win + R, пишемо PowerShell або CMD:
```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```
## Windows :: додавання SSH ключа (Powershell або CMD)
```bash
ssh-add.exe C:\Users\user\.ssh\id_ed25519
```
Перевірка стану, вибір ручного запуску, запуск SSH агента
```powershell
Get-Service ssh-agent | Set-Service -StartupType Manual
Start-Service ssh-agent
```
## Гарний посібник по запуску SSH на  Windows Server (Powershell)
```powershell
https://hostpro.ua/wiki/vps/how-to-set-up-ssh-server-on-windows/
```

# AMI-worker
AMI timeline e Presença/WS

# az-mongo-kit (mini)
Endpoints PHP prontos para ler **AMI Timeline** e **Presença Online** direto do **MongoDB**, com escopo simples por `condominio_id` (admin vê tudo, usuário comum vê apenas o próprio).

## Requisitos
- PHP 8.1+
- Extensão **mongodb** habilitada (driver nativo)
- MongoDB 5.0+ (usa `$dateTrunc` no pipeline)
- Servidor web (Apache/Nginx) com PHP-FPM ou mod_php

### Instalação do driver MongoDB (Debian/Ubuntu – exemplo)
```bash
sudo apt-get update
sudo apt-get install -y php-dev php-pear libssl-dev
sudo pecl install mongodb
# Ative a extensão (ajuste a versão do PHP conforme seu ambiente)
echo "extension=mongodb.so" | sudo tee /etc/php/$(php -r 'echo PHP_MAJOR_VERSION.".".PHP_MINOR_VERSION;')/mods-available/mongodb.ini
sudo phpenmod mongodb
sudo systemctl reload apache2 || sudo systemctl reload php*-fpm
```

## Estrutura
```
az-mongo-kit/
  ├─ .env.example
  ├─ README.md
  └─ api/
     ├─ auth.php
     ├─ ami_timeline.php
     └─ presenca_online.php
```

## Configuração
1. Copie a pasta `az-mongo-kit` para o seu servidor web (ex.: `/var/www/html`).
2. Duplique `.env.example` para **`.env`** e ajuste o `MONGO_DSN`:
   ```env
   MONGO_DSN=mongodb://azuser:azpass@127.0.0.1:27017/?authSource=admin
   DEBUG_AUTH=1          # para testar sem sessão
   DEBUG_IS_ADMIN=1      # 1 = admin (vê tudo), 0 = user
   DEBUG_CONDOMINIO_ID=12
   ```
3. (Depois) Em produção, defina `DEBUG_AUTH=0` e use **sessão PHP**:
   - `$_SESSION['perfil'] = 'admin'|'user'`
   - `$_SESSION['condominio_id'] = 12` (se 'user')

## Endpoints
- **AMI Timeline** (agrupa por minuto + tipo)
  - `GET /az-mongo-kit/api/ami_timeline.php?minutes=30&type=QueueMember&queue=portaria&interface=SIP/4202`
  - Parâmetros: `minutes` (int, padrão 30), `type`, `queue`, `interface`

- **Presença Online** (últimos N segundos)
  - `GET /az-mongo-kit/api/presenca_online.php?sinceSec=120`
  - Parâmetro: `sinceSec` (int, padrão 120)

## Testes rápidos (cURL)
> Com `DEBUG_AUTH=1`, não precisa de sessão.

```bash
# 1) AMI timeline últimos 15 minutos, filtrando por tipo e fila
curl -s "http://localhost/az-mongo-kit/api/ami_timeline.php?minutes=15&type=QueueMember&queue=portaria" | jq

# 2) Presença online últimos 180s
curl -s "http://localhost/az-mongo-kit/api/presenca_online.php?sinceSec=180" | jq
```

## Observações
- Certifique-se de que seus documentos no Mongo tenham o campo `ts` como **Date** (não string). O worker/outbox que propusemos já grava desse jeito.
- Índices esperados (crie no seu bootstrap/worker):
  - `ami_events`: `{ condominio_id:1, ts:-1 }`, TTL opcional em `ts`
  - `presenca`: `{ condominio_id:1, user_id:1 } (unique)`, TTL em `last_seen`
- Produção: desligue `DEBUG_AUTH`, aplique sessão real e controle por perfil.

## Licença
MIT

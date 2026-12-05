# DanSofTech Hosting Platform

**Infrastructure Lab | Windows Server 2025 | Cloudflare Tunnel | Apache | Multi-Site Hosting**

> Plataforma de infraestrutura e hospedagem desenvolvida no ambiente DanSofTech, com publicação de sites, provisionamento de subdomínios, acesso SFTP e gerenciamento centralizado.

## Currículo profissional

[Acesse o currículo profissional de Daniel Cerri Ribeiro](https://danieldansoft.github.io/DanSoftTech-Hosting-Platform/curriculo/).

### DanSoftTech Infrastructure Lab

[Acesse a documentação HTML do laboratório de infraestrutura](https://danieldansoft.github.io/DanSoftTech-Hosting-Platform/laboratorio/).

---

## 1. Visão Geral

O DanSofTech Hosting Platform documenta a infraestrutura utilizada para hospedagem e publicação de sites, integrando:

- Windows Server 2025
- Apache / XAMPP
- Cloudflare Tunnel
- VirtualHosts
- OpenSSH / SFTP
- Symlinks para diretórios de hospedagem
- Active Directory
- MikroTik RouterOS
- FileZilla
- Visual Studio Code

O projeto registra procedimentos operacionais, configuracoes e validacoes utilizadas no ambiente.

---

## 2. Infraestrutura

### 2.1 Ambiente Fisico

| Componente | Especificacao |
|---|---|
| Servidor | SERVER2025 |
| Armazenamento | NVMe Kingston 1TB |
| Memória | 16GB RAM |
| Energia | Nobreak PW 2000 |
| Ambiente | Climatizado |
| Estacao de gerenciamento | AMD Ryzen 7 5700G |
| Memória da estacao | 32GB RAM |

### 2.2 Servidor

| Componente | Configuração |
|---|---|
| Sistema operacional | Windows Server 2025 |
| Armazenamento | NVMe SSD 1TB |
| Memória | 16GB RAM |
| Web Server | Apache / XAMPP |
| Conectividade externa | Cloudflare Tunnel |
| Acesso remoto a arquivos | OpenSSH Server / SFTP |
| Diretorio de hospedagem | C:\xampp\htdocs |
| Integração de diretórios | Symlinks |
| Servicos de rede | Active Directory |

### 2.3 Estacao de Gerenciamento

- AMD Ryzen 7 5700G
- 32GB RAM
- FileZilla
- Visual Studio Code
- PowerShell 7

---

## 3. Arquitetura de Publicação

```text
                    INTERNET
                       |
                       v
               CLOUDFLARE EDGE
                       |
                       v
              CLOUDFLARE TUNNEL
                       |
                       v
             WINDOWS SERVER 2025
                       |
                       v
                 APACHE / XAMPP
                       |
                       v
                VIRTUALHOSTS
                       |
                       v
               C:\xampp\htdocs
                       |
                       v
                 SYMLINK SFTP
                       |
                       v
                 C:\SFTP\htdocs
```

### Fluxo operacional

1. O dominio e configurado no Cloudflare.
2. O hostname e associado ao Cloudflare Tunnel.
3. O Apache recebe a requisicao HTTP local.
4. O VirtualHost direciona a requisicao para o DocumentRoot.
5. Os arquivos do site ficam em `C:\xampp\htdocs`.
6. O acesso SFTP utiliza os diretórios disponibilizados por Symlink.

---

## 4. Provisionamento de Sites e Subdomínios

Este procedimento descreve a criacao de um novo site no ambiente Windows Server 2025.

### 4.1 Criar rota DNS no Cloudflare Tunnel

Exemplo para o subdominio `suporte.dansoftech.com.br`:

```powershell
cloudflared tunnel route dns dansoftech suporte.dansoftech.com.br
```

Reiniciar o servico:

```powershell
taskkill /F /IM cloudflared.exe

Start-Service Cloudflared

sc query Cloudflared

Get-Service Cloudflared
```

> Execute a interrupcao do processo somente quando necessario e em janela operacional apropriada.

### 4.2 Criar diretorio do site

CMD:

```cmd
cmd /c mkdir C:\xampp\htdocs\suporte
```

PowerShell:

```powershell
New-Item -ItemType Directory -Path C:\xampp\htdocs\suporte
```

### 4.3 Configurar Cloudflare Tunnel

Arquivo:

```text
C:\Program Files (x86)\cloudflared\config.yml
```

Adicionar a entrada correspondente ao hostname na lista `ingress`, respeitando a ordem das regras e mantendo a regra final existente:

```yaml
- hostname: suporte.dansoftech.com.br
  service: http://127.0.0.1:80
```

### 4.4 Backup do VirtualHost

```powershell
if (!(Test-Path "C:\Backup")) {
    New-Item -ItemType Directory -Path "C:\Backup"
}

$Data = Get-Date -Format "yyyy-MM-dd_HH-mm"

Copy-Item `
"C:\xampp\apache\conf\extra\httpd-vhosts.conf" `
"C:\Backup\httpd-vhosts_$Data.bak"
```

### 4.5 Configurar Apache VirtualHost

Arquivo:

```text
C:\xampp\apache\conf\extra\httpd-vhosts.conf
```

Exemplo:

```apache
<VirtualHost *:80>
    ServerName suporte.dansoftech.com.br

    DocumentRoot "C:/xampp/htdocs/suporte"

    <Directory "C:/xampp/htdocs/suporte">
        AllowOverride All
        Require all granted
        Options -Indexes
    </Directory>

    ErrorLog "logs/suporte_error.log"
    CustomLog "logs/suporte_access.log" combined
</VirtualHost>
```

### 4.6 Validar e reiniciar Apache

```powershell
Stop-Service Apache2.4 -Force -ErrorAction SilentlyContinue

C:\xampp\apache\bin\httpd.exe -t
```

Resultado esperado:

```text
Syntax OK
```

Reiniciar:

```powershell
Restart-Service Apache2.4 -Force -ErrorAction SilentlyContinue

Get-Service Apache2.4
```

### 4.7 Reiniciar Cloudflare Tunnel

```powershell
taskkill /F /IM cloudflared.exe

Start-Service Cloudflared

sc query Cloudflared

Get-Service Cloudflared
```

### 4.8 Validar DNS

```powershell
nslookup suporte.dansoftech.com.br
```

Alternativa:

```powershell
Resolve-DnsName suporte.dansoftech.com.br
```

### 4.9 Criar Symlink SFTP

CMD:

```cmd
cmd /c mklink /D C:\SFTP\htdocs\suporte C:\xampp\htdocs\suporte
```

Validar:

```powershell
Get-ChildItem C:\SFTP\htdocs

Test-Path C:\SFTP\htdocs\suporte
```

---

## 5. Estrutura de Diretórios

### Hospedagem Apache

```text
C:\xampp\htdocs\
    |
    +-- suporte\
    |
    +-- tecnetsys\
    |
    +-- formulario\
```

### Acesso SFTP

```text
C:\SFTP\htdocs\
    |
    +-- suporte  -> C:\xampp\htdocs\suporte
    |
    +-- tecnetsys -> C:\xampp\htdocs\tecnetsys
    |
    +-- formulario -> C:\xampp\htdocs\formulario
```

> Os destinos dos Symlinks devem corresponder aos diretórios efetivamente existentes no servidor.

---

## 6. Segurança e Boas Praticas

- Realizar backup antes de modificar configuracoes.
- Validar a sintaxe do Apache antes de reiniciar.
- Preservar o arquivo `config.yml` do Cloudflare Tunnel.
- Manter a regra final de ingress do Tunnel.
- Evitar exposicao desnecessaria de diretórios.
- Utilizar `Options -Indexes` nos VirtualHosts.
- Preservar permissões e restricoes dos usuarios SFTP.
- Validar DNS, HTTP e SFTP apos cada provisionamento.
- Manter histórico das alteracoes e backups.
- Nao versionar credenciais, tokens ou arquivos secretos.

---

## 7. Checklist Operacional

### Provisionamento

- [x] DNS Cloudflare criado
- [x] Pasta HTDOCS criada
- [x] config.yml atualizado
- [x] Backup realizado
- [x] VirtualHost criado
- [x] Apache validado (Syntax OK)
- [x] Apache reiniciado
- [x] Cloudflared reiniciado
- [x] Symlink SFTP criado
- [x] Teste HTTP OK
- [x] Teste SFTP OK

---

## 8. Dominios Oficiais

| Dominio | Finalidade |
|---|---|
| https://dansoftech.com.br | Dominio principal DanSofTech |
| https://www.dansoftech.com.br | Acesso WWW DanSofTech |
| https://criscerri.com.br | Dominio principal CrisCerri |
| https://www.criscerri.com.br | Acesso WWW CrisCerri |

---

## 9. Subdomínios Ativos

| Subdominio | Projeto |
|---|---|
| https://suporte.dansoftech.com.br | Suporte DanSofTech |
| https://tecnetsys.dansoftech.com.br | TecNetSys |
| https://formulario.dansoftech.com.br | Formularios |

---

## 10. Status da Infraestrutura

**Status documentado:** domínios e subdomínios online e funcionais.

```text
DanSofTech Hosting Platform
Windows Server 2025
Apache / XAMPP
Cloudflare Tunnel
OpenSSH / SFTP
Multi-Site Hosting
```

---

## 11. Histórico e Governanca

Este README constitui a documentacao principal do projeto DanSofTech Hosting Platform.

Alteracoes de infraestrutura devem ser acompanhadas de:

- Backup de configuracoes.
- Registro da modificacao.
- Validacao tecnica.
- Atualizacao documental.
- Revisão antes de commit e push.

---

## 12. Creditos

**Autor:** Daniel Cerri Ribeiro
**Projeto:** DanSofTech Infrastructure Lab
**Organização:** DanSofTech & Cobaltech

---

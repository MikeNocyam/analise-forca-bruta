# Análise de Ataques de Força Bruta e Medidas de Mitigação

> Projeto desenvolvido como parte de um desafio prático da formação em Cibersegurança da DIO.

## 📌 Sobre o projeto

Este projeto tem como objetivo estudar o funcionamento dos ataques de força bruta e password spraying, compreender os riscos associados à autenticação de serviços e conhecer medidas que ajudam a proteger sistemas e organizações.

O estudo utiliza como referência ferramentas e ambientes abordados no desafio, como Kali Linux, Medusa, Metasploitable 2 e DVWA.

As análises são realizadas com finalidade educacional. Não são realizadas tentativas de acesso a contas ou sistemas reais.

## 🎯 Objetivos

- Compreender o conceito de força bruta.
- Entender a diferença entre força bruta e password spraying.
- Conhecer os riscos relacionados à autenticação em serviços FTP, aplicações Web e SMB.
- Conhecer a finalidade da ferramenta Medusa.
- Identificar medidas de prevenção contra tentativas indevidas de autenticação.
- Documentar o aprendizado de maneira organizada.

## 🧰 Ferramentas e tecnologias estudadas

| Ferramenta | Finalidade |
|---|---|
| Kali Linux | Distribuição Linux voltada a estudos e auditorias de segurança. |
| VirtualBox | Software para criação e gerenciamento de máquinas virtuais. |
| Medusa | Ferramenta de auditoria de autenticação que permite avaliar a resistência de serviços a tentativas de login. |
| Metasploitable 2 | Ambiente intencionalmente vulnerável para estudos de segurança. |
| DVWA | Aplicação Web vulnerável desenvolvida para fins educacionais. |
| Wireshark | Ferramenta para captura e análise de tráfego de rede. |

## 📚 Conceitos estudados

### 1. Ataque de força bruta

A força bruta é uma técnica na qual são realizadas diversas tentativas de autenticação utilizando diferentes combinações de usuário e senha, até que uma combinação válida seja encontrada.

Esse tipo de ataque pode ocorrer quando um serviço não possui mecanismos adequados de proteção contra tentativas repetidas.

### 2. Password spraying

O password spraying é uma técnica na qual uma mesma senha é testada em diferentes contas de usuário.

Diferentemente da força bruta tradicional, que pode testar muitas senhas para uma única conta, essa técnica distribui as tentativas entre várias contas.

### 3. Medusa

O Medusa é uma ferramenta utilizada em auditorias de segurança para avaliar mecanismos de autenticação em serviços compatíveis.

Seu uso deve ocorrer somente em ambientes próprios, controlados e com autorização.

---

## 🔍 Análise dos três cenários

### Cenário 1 — Serviço FTP

**O que é FTP?**

FTP (File Transfer Protocol) é um protocolo utilizado para transferir arquivos entre computadores por meio de uma rede.

**Relação com ataques de força bruta:**

Um serviço FTP com autenticação fraca ou sem proteção contra tentativas repetidas pode ficar exposto a tentativas indevidas de descoberta de credenciais.

**Riscos identificados:**

- Utilização de senhas fracas.
- Contas sem necessidade de acesso.
- Falta de monitoramento das tentativas de autenticação.
- Exposição de serviços sem necessidade.

**Medidas de prevenção:**

- Utilizar senhas fortes e exclusivas.
- Restringir o acesso ao serviço.
- Desabilitar contas desnecessárias.
- Monitorar registros de autenticação.
- Preferir protocolos seguros de transferência, como SFTP.

**Evidência do cenário:**

![Mapa mental sobre FTP](images/Mapa%20Mental-%20FTP.jpg)

## Arquitetura do Cenário

```text
[Cliente / Aplicação / ERP]
        │
        ├── Canal de Controle: TCP 21 (FTP/FTPS) ou TCP 22 (SFTP)
        ▼
[Firewall / DMZ / NAT]
        │
        ├── Canal de Dados (Modo Passivo): TCP [50000-51000]
        ▼
[Servidor FTP / SFTP] ──► [Armazenamento / Volume / Object Storage]
```

## Estrutura de Pastas

```bash
mkdir -p /srv/sftp/parceiro_a/{inbox,outbox,archive}
chmod 600 ~/.ssh/authorized_keys
```
### Cenário 2 — Formulário Web (DVWA)

**O que é DVWA?**

DVWA (Damn Vulnerable Web Application) é uma aplicação Web intencionalmente vulnerável, criada para fins de estudo e treinamento em segurança.

**Relação com ataques de força bruta:**

Formulários de login podem estar sujeitos a tentativas repetidas de autenticação quando não possuem controles adequados.

**Riscos identificados:**

- Ausência de limitação de tentativas.
- Senhas previsíveis.
- Falta de monitoramento.
- Mensagens de erro que revelam informações desnecessárias.

**Medidas de prevenção:**

- Limitar tentativas consecutivas de login.
- Implementar atrasos progressivos.
- Utilizar autenticação multifator.
- Registrar tentativas suspeitas.
- Evitar mensagens de erro que revelem se determinado usuário existe.

**Evidência do cenário:**

![DVWA](images/dvwa.png)

### Cenário 3 — Serviço SMB

**O que é SMB?**

SMB (Server Message Block) é um protocolo utilizado para compartilhamento de arquivos, impressoras e outros recursos em redes.

**Relação com password spraying:**

Contas que utilizam senhas fracas podem ficar expostas a tentativas de autenticação distribuídas entre diferentes usuários.

A enumeração de usuários também pode revelar informações que auxiliam um invasor a compreender quais contas existem em um ambiente.

**Riscos identificados:**

- Senhas fracas ou reutilizadas.
- Contas antigas ainda habilitadas.
- Permissões excessivas.
- Falta de monitoramento de autenticações.
- Exposição desnecessária do serviço na rede.

**Medidas de prevenção:**

- Aplicar políticas de senhas fortes.
- Utilizar autenticação multifator quando disponível.
- Restringir o acesso ao SMB.
- Revisar contas e permissões periodicamente.
- Monitorar eventos de autenticação.
- Desabilitar versões antigas e inseguras do protocolo.

**Evidência do cenário:**

[Cliente Windows / Linux / Aplicação]
        │
        ├── Sessão SMB sobre TCP: 445/TCP (Direct Hosting)
        ▼
[Firewall / VLAN / VPN Interna]
        │
        ▼
[Servidor SMB / NAS / Samba] ──► [Sistema de Arquivos / ZFS / NTFS / XFS]

# Linux (Ubuntu/Debian): montar compartilhamento SMBv3 com credenciais em arquivo
sudo mount -t cifs //servidor-smb.local/projetos /mnt/projetos \
  -o credentials=/etc/smb-credentials,vers=3.1.1,seal,uid=1000,gid=1000

---

## 🛡️ Recomendações gerais de segurança

Com base nos conceitos estudados, algumas medidas ajudam a reduzir os riscos de ataques contra mecanismos de autenticação:

1. Criar senhas fortes e diferentes para cada serviço.
2. Ativar autenticação multifator sempre que possível.
3. Limitar tentativas consecutivas de autenticação.
4. Implementar bloqueios temporários ou atrasos progressivos.
5. Monitorar logs e identificar padrões suspeitos.
6. Manter sistemas e serviços atualizados.
7. Remover contas desnecessárias.
8. Aplicar o princípio do menor privilégio.

## 🧠 Aprendizados

Durante este estudo, compreendi que mecanismos de autenticação precisam de proteção adequada para evitar acessos indevidos.

Também aprendi a diferenciar força bruta de password spraying e a identificar como esses conceitos se relacionam com serviços como FTP, aplicações Web e SMB.

O estudo de ferramentas como Kali Linux e Medusa ajudou a compreender o contexto das auditorias de segurança e a importância de utilizar ferramentas técnicas de maneira responsável e autorizada.

## 📷 Evidências do projeto

As capturas de tela serão adicionadas nesta seção conforme o laboratório for documentado.

- [ ] Ambiente de máquinas virtuais no VirtualBox.
- [ ] Kali Linux iniciado.
- [ ] Ambiente Metasploitable 2 identificado.
- [ ] Interface do DVWA.
- [ ] Documentação do cenário FTP.
- [ ] Documentação do cenário SMB.
- [ ] Registro das medidas de prevenção estudadas.

## 📖 Referências

- [Kali Linux — Site oficial](https://www.kali.org/)
- [DVWA — Damn Vulnerable Web Application](http://www.dvwa.co.uk/)
- [Medusa — Documentação](http://www.foofus.net/jmk/medusa/medusa.html)
- [Nmap — Manual oficial](https://nmap.org/book/)
- [GitHub — Documentação](https://docs.github.com/)


---

**Autor:** MikeNocyam

**Formação:** Cibersegurança — DIO

**Status:** Em desenvolvimento.


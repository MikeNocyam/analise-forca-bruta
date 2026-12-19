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
![KaliLinux](images/Kalilinux.png)
| VirtualBox | Software para criação e gerenciamento de máquinas virtuais. |
![MaquinaVirtual](images/MaquinaVirtual.png)
| Medusa | Ferramenta de auditoria de autenticação que permite avaliar a resistência de serviços a tentativas de login. |
![medusa](images%20/medusaicon.png)
| Metasploitable 2 | Ambiente intencionalmente vulnerável para estudos de segurança. |
![Metasploitable2](images/Metaspoitable-2.png)
| DVWA | Aplicação Web vulnerável desenvolvida para fins educacionais. |
![DVWA](images/dvwa.png)
| Wireshark | Ferramenta para captura e análise de tráfego de rede. |
![Wireshark](images/wireshark.png)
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

![Medusa](images/medusaicon.png)
![Teste Medusa](images/01%20teste%20medusa.webp.png)
![Versão Medusa](images/02-versao-medusa.webp.png)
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

# Documentação do Serviço SMB (Server Message Block)

## 1. Visão Geral e Objetivo
Esta documentação descreve a arquitetura, os protocolos, os requisitos de rede, a segurança e os procedimentos operacionais de um serviço **SMB (Server Message Block)** — também conhecido historicamente como **CIFS** em implementações mais antigas.

* **Finalidade:** Compartilhamento de arquivos, diretórios, impressoras e recursos de rede entre estações de trabalho, servidores e aplicações (muito comum em ambientes Windows, Linux via **Samba** e NAS).
* **Premissa de Segurança:** Versões legadas do protocolo (SMBv1 e, em muitos cenários, SMBv2 sem assinatura/criptografia) apresentam falhas críticas de segurança. Em ambientes produtivos, deve-se exigir **SMBv3.1.1**, bloquear o **SMBv1** e evitar exposição direta na internet.

> ⚠️ **Atenção:** Evite expor a porta `445/TCP` diretamente na internet. Sempre que possível, isole o acesso em VLAN corporativa, rede local ou VPN.

## 2. Arquitetura do Cenário

```text
[Cliente Windows / Linux / Aplicação]
        │
        ├── Sessão SMB sobre TCP: 445/TCP (Direct Hosting)
        ▼
[Firewall / VLAN / VPN Interna]
        │
        ▼
[Servidor SMB / NAS / Samba] ──► [Sistema de Arquivos / ZFS / NTFS / XFS]
```

### Componentes Principais
1. **Servidor SMB:** Serviço responsável por autenticação (NTLM/Kerberos), negociação de dialeto, bloqueio de arquivos (locks) e controle de permissões.
2. **Cliente SMB:** Sistemas operacionais, scripts, montagens automáticas (`fstab`, unidades mapeadas) ou conectores de backup.
3. **Camada de Identidade e Acesso:** Diretório (ex.: Active Directory / LDAP) ou contas locais, além de ACLs de compartilhamento e de sistema de arquivos.
4. **Camada de Rede:** Segmentação por VLAN, VPN site-to-site ou IPsec para tráfego entre sites.

## 3. Portas, Dialetos e Recursos

| Versão / Componente | Porta / Transporte | Criptografia / Segurança | Observações |
| :--- | :--- | :--- | :--- |
| **SMBv1 (CIFS)** | `445/TCP` (e legado `139/TCP` NetBIOS) | Fraca / sem suporte moderno | **Desativar obrigatoriamente** (vulnerabilidades históricas e baixa performance). |
| **SMBv2** | `445/TCP` | Assinatura opcional/exigível | Introduziu melhorias de desempenho e *compound requests*. |
| **SMBv3 / SMBv3.1.1** | `445/TCP` | AES-128/256 (criptografia e assinatura) | **Recomendado para produção**; suporta *SMB Direct* e *Multichannel*. |

### Controle de Acesso em Duas Camadas
* **Permissões de Compartilhamento (Share ACL):** Definem quem pode conectar ao recurso (`Leitura`, `Alteração`, `Controle Total`).
* **Permissões do Sistema de Arquivos (NTFS / POSIX ACL):** Definem o acesso efetivo em pastas e arquivos.
* **Regra prática:** A permissão final resulta da interseção mais restritiva entre compartilhamento e sistema de arquivos (com atenção especial a *Deny* e mapeamentos no Samba).

## 4. Estrutura de Compartilhamentos e Pastas

```text
/srv/smb/
├── dept_ti/          # Uso interno da equipe (acesso restrito por grupo)
├── projetos/         # Arquivos colaborativos com auditoria de alterações
├── ingestao_erp/     # Troca automatizada com sistemas internos
└── quarentena/       # Revisão de arquivos suspeitos / bloqueados
```

### Boas Práticas de Segurança
* **Bloqueio perimetral:** Nunca expor a porta `445/TCP` diretamente à internet; usar rede local, VLAN corporativa ou VPN.
* **Assinatura e criptografia:** Exigir assinatura SMB (*SMB Signing*) e habilitar criptografia em compartilhamentos sensíveis.
* **Princípio do menor privilégio:** Usar grupos de segurança (ex.: `GRP_SMB_PROJETOS_RW`, `GRP_SMB_PROJETOS_RO`) em vez de permissões individuais soltas.
* **Higiene de credenciais:** Evitar senhas fixas em scripts; usar cofres de segredos ou contas de serviço isoladas.
* **Proteção contra ransomware:** Aplicar *Snapshots* imutáveis/somente leitura, *Shadow Copies* e restrição de extensões/comportamento quando suportado.

## 5. Fluxo Operacional (Montagem, Uso e Retenção)

1. **Autenticação e Negociação:** O cliente conecta em `445/TCP`, negocia o dialeto SMB mais alto suportado e autentica.
2. **Montagem / Acesso:** O recurso é mapeado (ex.: letra de unidade no Windows ou `mount -t cifs` no Linux) com credenciais válidas.
3. **Operação de Arquivos:** Leitura, escrita concorrente com *oplocks/leases* e bloqueios de registro.
4. **Backup e Retenção:** Rotinas incrementais/snapshots preservam versões anteriores e permitem restauração granular.

## 6. Comandos e Configuração de Exemplo

```bash
# Linux (Ubuntu/Debian): montar compartilhamento SMBv3 com credenciais em arquivo
sudo mount -t cifs //servidor-smb.local/projetos /mnt/projetos \
  -o credentials=/etc/smb-credentials,vers=3.1.1,seal,uid=1000,gid=1000
```

```ini
# Exemplo conceitual de seção no smb.conf (Samba)
[projetos]
   path = /srv/smb/projetos
   browseable = yes
   read only = no
   guest ok = no
   smb encrypt = desired
```

## 7. Monitoramento, Logs e Auditoria

* **Eventos a registrar:** data/hora, IP de origem, conta/usuário, compartilhamento acessado, operações (`CREATE`, `READ`, `WRITE`, `RENAME`, `DELETE`, `LOGON_FAIL`).
* **Alertas:** tentativas repetidas de falha de autenticação, acessos fora do horário esperado, alterações em massa de arquivos ou saturação de disco/IOPS.
* **Conformidade:** Manter rastreabilidade de acessos a dados sensíveis alinhada a políticas internas e à LGPD.

## 8. Contingência e Troubleshooting Rápido

* **Acesso negado (`Access Denied`):** Conferir tanto a ACL do compartilhamento quanto a ACL do sistema de arquivos (e no Samba, opções como `valid users`, `read only` e máscara de criação).
* **Falha de conexão / timeout:** Validar bloqueio de `445/TCP` no firewall/host, resolução DNS e serviços SMB ativos.
* **Conflito de bloqueio / arquivo travado:** Verificar sessões abertas e *handles* ativos no servidor antes de forçar reinício.
* **Lentidão em transferências:** Checar latência de rede, negociação de versão (evitar fallback para SMBv1), antivírus em tempo real e gargalos de disco/IOPS.

## 9. Template de Preenchimento do Seu Ambiente

* **Nome do servidor / appliance:**
* **Host / IP / FQDN:**
* **Dialeto mínimo/máximo exigido:**
* **Compartilhamentos e grupos de acesso:**
* **VLAN / sub-rede / VPN permitida:**
* **Política de snapshot, backup e retenção:**
* **Responsável / equipe de suporte (on-call):**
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


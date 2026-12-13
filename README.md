# Auditoria de Segurança: Simulação de Ataques Brute Force com Kali Linux e Medusa

## 1. Introdução

A segurança da informação é um dos principais desafios da área de Tecnologia da Informação. Entre as ameaças mais comuns estão os ataques de força bruta (*Brute Force*), que consistem em realizar diversas tentativas de autenticação até encontrar uma combinação válida de usuário e senha.

Neste projeto, será desenvolvido um laboratório controlado utilizando Kali Linux, Medusa, Metasploitable 2 e DVWA, com o objetivo de compreender como esses ataques funcionam, identificar vulnerabilidades em mecanismos de autenticação e estudar medidas de prevenção.

Todos os procedimentos serão realizados em máquinas virtuais próprias, utilizando uma rede isolada, garantindo que os testes não afetem sistemas externos.

## 2. Objetivos

### Objetivo geral

Compreender e demonstrar, na prática, como funcionam os ataques de força bruta em diferentes serviços de rede, utilizando ferramentas de auditoria de segurança.

### Objetivos específicos

- Configurar um laboratório de testes utilizando VirtualBox.
- Instalar e utilizar o Kali Linux.
- Conhecer e utilizar a ferramenta Medusa.
- Realizar simulações de força bruta em serviços FTP.
- Automatizar tentativas de autenticação em formulários web utilizando DVWA.
- Compreender o conceito de Password Spraying em serviços SMB.
- Realizar enumeração de usuários em ambientes controlados.
- Identificar vulnerabilidades relacionadas ao uso de senhas fracas.
- Apresentar recomendações para prevenir ataques de autenticação.

## 3. Fundamentação teórica

### 3.1. O que é Brute Force?

Brute Force, ou força bruta, é uma técnica utilizada para tentar descobrir credenciais de acesso por meio de diversas combinações de senhas.

O objetivo é encontrar uma senha válida explorando situações como:

- Senhas curtas ou previsíveis.
- Utilização de informações pessoais nas senhas.
- Reutilização de senhas.
- Ausência de bloqueio após tentativas incorretas.
- Falta de mecanismos de proteção na autenticação.

### 3.2. O que é Medusa?

Medusa é uma ferramenta de auditoria de segurança utilizada para testar mecanismos de autenticação em diferentes serviços de rede.

Entre os serviços suportados estão:

- FTP.
- HTTP.
- SMB.
- SSH.
- Telnet.
- MySQL.

A ferramenta permite utilizar listas de usuários e senhas para verificar a resistência dos mecanismos de autenticação.

### 3.3. O que é Password Spraying?

Password Spraying é uma técnica na qual uma senha é testada contra diferentes contas de usuários.

Diferentemente da força bruta tradicional, que pode testar diversas senhas para uma única conta, o Password Spraying utiliza uma ou poucas senhas em vários usuários.

Essa técnica demonstra a importância de políticas de senhas fortes e mecanismos de detecção de tentativas suspeitas.

### 3.4. O que é enumeração de usuários?

É o processo de identificar contas existentes em determinado serviço ou sistema.

Em uma auditoria, essa informação ajuda a identificar possíveis exposições e compreender quais mecanismos de autenticação precisam de proteção adicional.

## 4. Ambiente de laboratório

Para realizar os testes, será utilizado um ambiente virtualizado com duas máquinas principais.

### Ferramentas utilizadas

| Ferramenta | Finalidade |
|---|---|
| Kali Linux | Sistema operacional para auditoria |
| Medusa | Testes de autenticação |
| VirtualBox | Virtualização das máquinas |
| Metasploitable 2 | Ambiente vulnerável para testes |
| DVWA | Aplicação web vulnerável |
| Nmap | Identificação de serviços e portas |
| Enum4linux | Enumeração de informações SMB |

### Configuração das máquinas

**Máquina 1 – Kali Linux**

Sistema utilizado para executar as ferramentas de auditoria e realizar os testes.

**Máquina 2 – Metasploitable 2**

Sistema vulnerável utilizado como alvo controlado para os testes de segurança.

**DVWA**

Aplicação web vulnerável utilizada para estudar falhas de autenticação e tentativas automatizadas de acesso. Pode ser executada em uma máquina virtual própria, com servidor web e PHP.

### Configuração de rede

As máquinas deverão utilizar uma rede isolada do VirtualBox, preferencialmente uma rede interna ou Host-only.

Essa configuração permite a comunicação entre as máquinas de laboratório sem expor os serviços vulneráveis à internet.

Antes de iniciar, devem ser identificados os endereços IP de cada máquina.

No Kali Linux:

```bash
ip addr
```

Para verificar a conectividade com a máquina de testes:

```bash
ping IP_DO_METASPLOITABLE
```

## 5. Preparação do Kali Linux

Inicialmente, será realizada a atualização dos pacotes:

```bash
sudo apt update
sudo apt upgrade -y
```

Instalação do Medusa:

```bash
sudo apt install medusa -y
```

Instalação das ferramentas complementares:

```bash
sudo apt install nmap enum4linux -y
```

Verificação da instalação:

```bash
medusa -h
```

Listagem dos módulos disponíveis:

```bash
medusa -d
```

Verificação dos parâmetros do módulo FTP:

```bash
medusa -M ftp -q
```

Verificação dos parâmetros do módulo SMB:

```bash
medusa -M smbnt -q
```

## 6. Preparação das wordlists

Wordlists são arquivos que armazenam combinações de usuários e senhas utilizadas em testes de autenticação.

Para este laboratório, serão utilizadas listas pequenas, criadas exclusivamente para fins educacionais.

Criação da lista de usuários:

```bash
nano usuarios.txt
```

Exemplo de conteúdo:

```text
admin
msfadmin
usuario_teste
```

Criação da lista de senhas:

```bash
nano senhas.txt
```

Exemplo de conteúdo:

```text
123456
admin123
senha123
Lab@2026
```

As credenciais acima são exemplos fictícios para o laboratório. Uma conta de teste deverá ser criada no ambiente vulnerável com uma das combinações utilizadas.

## 7. Desenvolvimento dos testes práticos

### 7.1. Teste 1 – Simulação de Brute Force em FTP

**Objetivo:** Demonstrar como um serviço FTP pode ficar vulnerável quando utiliza senhas fracas e não possui mecanismos adequados de proteção.

Primeiramente, será realizada uma identificação dos serviços disponíveis na máquina de testes.

```bash
nmap -sV IP_DO_METASPLOITABLE
```

O objetivo é identificar se o serviço FTP está ativo e qual porta está utilizando.

Em seguida, será realizada uma simulação controlada utilizando o Medusa:

```bash
medusa -h IP_DO_METASPLOITABLE -u usuario_teste -P senhas.txt -M ftp
```

**Explicação do comando:**

- `-h`: endereço IP da máquina de destino.
- `-u`: usuário utilizado no teste.
- `-P`: arquivo contendo as senhas de teste.
- `-M ftp`: seleciona o módulo responsável pelo serviço FTP.

**Validação:**

Após a execução, será analisado o resultado apresentado pelo Medusa para verificar se alguma combinação de credenciais foi aceita.

Caso uma credencial de teste seja validada, será realizada uma verificação de acesso ao serviço FTP dentro do laboratório.

**Resultado esperado:**

Demonstrar que senhas fracas podem permitir acessos não autorizados quando não existem mecanismos adequados de proteção.

### 7.2. Teste 2 – Automação de tentativas em formulário web (DVWA)

**Objetivo:** Compreender como formulários de autenticação podem ser submetidos a tentativas automatizadas de acesso.

O DVWA será configurado em ambiente local, com o nível de segurança ajustado para Low, exclusivamente para demonstrar a vulnerabilidade.

A aplicação poderá ser acessada pelo navegador através do endereço:

```text
http://IP_DO_SERVIDOR/DVWA/
```

Após acessar a aplicação, será necessário:

1. Realizar a configuração inicial do banco de dados.
2. Efetuar login na aplicação.
3. Acessar a seção Brute Force.
4. Identificar os campos de usuário e senha.
5. Observar a resposta apresentada após uma tentativa incorreta.

**Identificação dos parâmetros do formulário**

Com as ferramentas de desenvolvedor do navegador, na aba Network, será possível observar os parâmetros enviados pelo formulário.

No exemplo didático, os campos podem utilizar os seguintes nomes:

```text
username
password
Login
```

O Medusa possui um módulo chamado `web-form`, que permite realizar testes automatizados em formulários HTTP.

Primeiro, será verificada a disponibilidade e a sintaxe do módulo:

```bash
medusa -M web-form -q
```

Exemplo de comando para o formulário de teste, após confirmar os parâmetros e a mensagem de falha na versão instalada:

```bash
medusa -h IP_DO_SERVIDOR \
-u usuario_teste \
-P senhas.txt \
-M web-form \
-m FORM:/DVWA/vulnerabilities/brute/ \
-m DENY-SIGNAL:"incorrect" \
-m FORM-DATA:"post?username=MEDUSA_USERNAME&password=MEDUSA_PASSWORD&Login=Login"
```

**Observação técnica:** O DVWA pode exigir cookie de sessão, token de segurança e parâmetros adicionais. Por isso, o comando acima é um modelo inicial, não uma garantia de execução imediata. É necessário verificar a requisição HTTP real e os parâmetros exigidos pela versão instalada. Se houver proteção CSRF ou outro mecanismo de sessão, o teste deverá considerar esses requisitos.

**Validação:**

Será observado se as tentativas são identificadas corretamente e se o sistema diferencia uma autenticação válida de uma inválida.

**Resultado esperado:**

Compreender como a ausência de proteção contra tentativas repetidas pode facilitar ataques automatizados em aplicações web.

### 7.3. Teste 3 – Password Spraying em SMB

**Objetivo:** Demonstrar o conceito de Password Spraying utilizando uma senha de teste em diferentes contas de usuários de um ambiente SMB controlado.

Inicialmente, será realizada a identificação das portas e serviços SMB:

```bash
nmap -p 139,445 -sV IP_DO_METASPLOITABLE
```

Em seguida, será realizada a enumeração de usuários:

```bash
enum4linux -U IP_DO_METASPLOITABLE
```

Essa etapa permite identificar informações de usuários disponibilizadas pelo serviço SMB, dependendo da configuração do sistema.

Para organizar os usuários identificados e autorizados para o teste:

```bash
nano usuarios.txt
```

Exemplo:

```text
usuario_teste
admin
msfadmin
```

Será utilizada uma senha de laboratório previamente definida:

```bash
medusa -h IP_DO_METASPLOITABLE \
-U usuarios.txt \
-p Lab@2026 \
-M smbnt
```

**Explicação do comando:**

- `-h`: endereço IP do servidor SMB.
- `-U`: arquivo com os usuários de teste.
- `-p`: senha única utilizada na simulação.
- `-M smbnt`: módulo responsável pelos testes de autenticação SMB/NTLM.

**Validação:**

Os resultados serão analisados para verificar se alguma conta de teste aceita a senha utilizada.

**Resultado esperado:**

Demonstrar como a reutilização de senhas fracas entre diferentes contas pode representar um risco à segurança da organização.

## 8. Análise dos resultados

Após a realização dos três cenários, deverão ser registrados os resultados observados.

| Cenário | Serviço | O que foi analisado |
|---|---|---|
| Teste 1 | FTP | Resistência das credenciais |
| Teste 2 | DVWA | Proteção do formulário web |
| Teste 3 | SMB | Exposição de usuários e resistência das senhas |

A análise deverá considerar:

- Se o serviço estava ativo.
- Se as tentativas foram processadas.
- Se houve identificação de credenciais válidas.
- Se existia algum mecanismo de bloqueio.
- Se o sistema apresentou registros das tentativas.
- Quais vulnerabilidades foram identificadas.

Os resultados efetivos deverão ser preenchidos após a execução dos testes. Não se deve considerar uma credencial válida apenas porque uma ferramenta apresentou uma mensagem de sucesso: é necessário confirmar o acesso no serviço correspondente.

## 9. Medidas de prevenção e mitigação

Com base nos cenários estudados, são recomendadas as seguintes medidas:

### 9.1. Políticas de senhas

- Exigir senhas fortes e difíceis de adivinhar.
- Evitar senhas comuns e sequências numéricas.
- Não reutilizar a mesma senha em diferentes serviços.
- Utilizar gerenciadores de senhas.

### 9.2. Proteção contra tentativas repetidas

- Implementar limitação de tentativas de autenticação.
- Aplicar bloqueios temporários após sucessivas falhas.
- Utilizar mecanismos de detecção de comportamentos suspeitos.
- Registrar tentativas de login malsucedidas.

### 9.3. Segurança em aplicações web

- Implementar autenticação multifator (MFA).
- Utilizar tokens CSRF.
- Implementar controles de sessão.
- Aplicar limitação de requisições.
- Monitorar tentativas repetitivas de autenticação.

### 9.4. Segurança em SMB

- Desabilitar protocolos SMB obsoletos, especialmente SMBv1.
- Restringir o acesso às portas 139 e 445.
- Utilizar senhas fortes para todas as contas.
- Desabilitar contas desnecessárias.
- Aplicar políticas de bloqueio e monitoramento.
- Restringir o acesso ao compartilhamento de arquivos.

## 10. Conclusão

O desenvolvimento deste projeto proporciona uma compreensão prática sobre os riscos relacionados à autenticação em serviços de rede e aplicações web.

Por meio da utilização do Kali Linux e da ferramenta Medusa, foi possível estruturar um ambiente de auditoria para estudar diferentes cenários de ataques de força bruta, incluindo FTP, formulários web e SMB.

A utilização do Metasploitable 2 e do DVWA permite compreender como falhas de configuração, senhas fracas e ausência de mecanismos de proteção podem comprometer a segurança dos sistemas.

Além da identificação das vulnerabilidades, o projeto destaca a importância da prevenção, do monitoramento e da adoção de boas práticas de segurança da informação.

Conclui-se que a realização de auditorias controladas é fundamental para identificar riscos antecipadamente e fortalecer os mecanismos de proteção de uma infraestrutura tecnológica.

## 11. Referências

- KALI LINUX. Site oficial. https://www.kali.org/
- FOOfus Networking Services. Medusa Documentation. http://www.foofus.net/jmk/medusa/medusa.html
- DVWA. Damn Vulnerable Web Application. http://www.dvwa.co.uk/
- NMAP. Documentação oficial. https://nmap.org/book/
- GITHUB. Documentação oficial. https://docs.github.com/
- DIGITAL INNOVATION ONE. Criando um Ataque Brute Force de senhas com Medusa e Kali Linux. Material disponibilizado no desafio.

## 12. Organização do repositório GitHub

A estrutura sugerida para publicação do projeto é:

```text
auditoria-brute-force-medusa/
│
├── README.md
│
├── wordlists/
│   ├── usuarios.txt
│   └── senhas.txt
│
├── evidencias/
│   ├── 01-kali-linux.png
│   ├── 02-configuracao-rede.png
│   ├── 03-nmap-ftp.png
│   ├── 04-medusa-ftp.png
│   ├── 05-dvwa.png
│   ├── 06-medusa-web.png
│   ├── 07-enumeracao-smb.png
│   └── 08-medusa-smb.png
│
└── resultados/
    └── analise-dos-testes.md
```

As capturas de tela deverão apresentar evidências reais da execução dos testes, sem expor credenciais pessoais ou informações sensíveis.

## 13. Considerações finais

Este projeto foi estruturado com finalidade educacional, visando desenvolver conhecimentos em segurança da informação, auditoria de redes e identificação de vulnerabilidades.

Os testes devem permanecer restritos ao laboratório virtual, com autorização e controle sobre os sistemas utilizados.

O conhecimento adquirido pode contribuir para a formação profissional na área de cibersegurança, especialmente em atividades de análise de vulnerabilidades, testes de segurança e prevenção de ataques.

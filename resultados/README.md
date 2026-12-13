Resultados da Auditoria de Segurança

1. Objetivo

Registrar os resultados obtidos durante a realização dos testes práticos de auditoria de autenticação utilizando Kali Linux, Medusa e Metasploitable 2, em um ambiente virtual controlado.

2. Ambiente utilizado

Sistema de auditoria: Kali Linux.

Sistema vulnerável: Metasploitable 2.

IP do Kali Linux: 192.168.56.20.

IP do Metasploitable 2: 192.168.56.10.

Ferramentas utilizadas: Nmap e Medusa.

Ambiente de rede: LAB-SEGURANCA.

3. Teste de conectividade

Foi executado um teste de comunicação entre as máquinas virtuais utilizando o comando:

ping -c 4 192.168.56.10

Resultado: Comunicação estabelecida com sucesso entre o Kali Linux e o Metasploitable 2.

4. Identificação de serviços com Nmap

Foi realizada uma varredura para identificar portas abertas e serviços disponíveis:

sudo nmap -sV -Pn 192.168.56.10

Resultado: A ferramenta identificou serviços de rede disponíveis na máquina de destino, permitindo reconhecer possíveis pontos de exposição para a auditoria.

5. Auditoria de autenticação com Medusa

Foi utilizada a ferramenta Medusa para realizar testes controlados de autenticação nos serviços previstos no projeto.

Serviços avaliados:

FTP.

SMB.

Aplicação web DVWA, quando configurada no laboratório.

Resultados observados:

Registrar para cada serviço:

Quantidade de tentativas realizadas.

Se houve autenticação bem-sucedida ou falha.

Se foram identificadas credenciais válidas.

Comportamento do serviço durante os testes.

As credenciais encontradas, caso existam, não devem ser publicadas em texto aberto.

6. Análise dos resultados

Os testes permitiram avaliar a comunicação entre as máquinas virtuais, identificar serviços disponíveis e verificar o comportamento dos mecanismos de autenticação diante das tentativas controladas.

A auditoria demonstra a importância de utilizar senhas fortes, limitar tentativas de login e monitorar atividades suspeitas.

7. Medidas preventivas recomendadas

Utilizar senhas fortes e exclusivas.

Implementar autenticação multifator (MFA).

Limitar tentativas consecutivas de autenticação.

Monitorar logs de acesso.

Desativar serviços desnecessários.

Restringir o acesso aos serviços por regras de firewall.

Atualizar sistemas e aplicações regularmente.

8. Conclusão

O projeto proporcionou experiência prática com ferramentas de auditoria de segurança, identificação de serviços e avaliação de mecanismos de autenticação.

A utilização do Kali Linux, Nmap e Medusa permitiu compreender como testes controlados podem contribuir para identificar fragilidades e recomendar medidas de proteção em ambientes computacionais.

Todos os procedimentos foram realizados em ambiente virtual de laboratório, com finalidade educacional.










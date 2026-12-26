<img src="assets/cybersecurity-blue.jpg" width="100%" alt="Cybersecurity — Bruno Nunes">

**Cibersegurança · Redes · Infraestrutura**  
Formado em Redes de Computadores, trabalhei com suporte técnico no Brasil e em Portugal. Hoje busco minha primeira oportunidade em segurança cibernética.

Quando um usuário diz que “a rede caiu”, gosto de descobrir em qual etapa a comunicação parou. Nos meus laboratórios, sigo o caminho de uma consulta DNS, comparo eventos do Windows e escrevo pequenos programas em Python para conferir as hipóteses.

[LinkedIn](https://www.linkedin.com/in/bruno-dsnunes/) &nbsp; · &nbsp; [Trilha interativa de estudos](https://github.com/bruno-dsn/trilha-redes-cybersecurity) &nbsp; · &nbsp; [Redes no Packet Tracer](#arquitetura-e-segurança-de-redes)

## Duas investigações para começar

| [Windows · Um alerta às 10h02](https://github.com/bruno-dsn/windows-alerta-4625) | [Redes · A resposta em 14 ms](https://github.com/bruno-dsn/wireshark-diagnostico-dns) |
|:---|:---|
| [![Falhas de autenticação em janela móvel](https://raw.githubusercontent.com/bruno-dsn/windows-alerta-4625/main/resultado.png)](https://github.com/bruno-dsn/windows-alerta-4625) | [![Comparação das respostas de DNS](https://raw.githubusercontent.com/bruno-dsn/wireshark-diagnostico-dns/main/resultado.png)](https://github.com/bruno-dsn/wireshark-diagnostico-dns) |
| Cinco falhas atravessam a mudança de hora. Como contar a sequência inteira? | A consulta que falhou foi a mais rápida. A pista está em duas letras do nome. |

## Laboratórios de cibersegurança

| Projeto | Pergunta que guia a prática |
|:---|:---|
| 01 · [SIEM e coleta no Wazuh](https://github.com/bruno-dsn/wazuh-lab-de-logs) | Como diferenciar silêncio de uma fonte e ausência de alertas? |
| 02 · [Windows e eventos 4625](https://github.com/bruno-dsn/windows-alerta-4625) | Quando vale investigar um sucesso depois de várias falhas? |
| 03 · [Análise de phishing](https://github.com/bruno-dsn/phishing-analise-de-email) | O que os cabeçalhos e três links dizem sobre uma mensagem? |
| 04 · [DNS no Wireshark](https://github.com/bruno-dsn/wireshark-diagnostico-dns) | Como investigar uma falha em seis quadros de uma captura? |
| 05 · [OpenVAS e revisão de correções](https://github.com/bruno-dsn/openvas-revisao-de-correcoes) | Se o achado desapareceu, já posso encerrar o chamado? |
| 06 · [Autorização em uma loja fictícia](https://github.com/bruno-dsn/juice-shop-controle-de-acesso) | Como permitir que cada cliente leia apenas os próprios pedidos? |
| 07 · [Triagem de IPs em Python](https://github.com/bruno-dsn/python-triagem-de-ips) | Duas origens com cinco falhas merecem a mesma prioridade? |

Os sete projetos usam dados de treino e incluem testes e capturas dos relatórios em Python. A coleta com agentes Wazuh ficou como prática guiada. O exercício de OpenVAS usa uma planilha simulada e o de autorização é um modelo independente inspirado no OWASP Juice Shop.

## Suporte e monitoramento

[**Chamado 01**](https://github.com/bruno-dsn/trilha-redes-cybersecurity) &nbsp; · &nbsp; [Caso em PDF](https://github.com/bruno-dsn/trilha-redes-cybersecurity/blob/main/Chamado-01.pdf) &nbsp; · &nbsp; [Exercício em HTML](https://github.com/bruno-dsn/trilha-redes-cybersecurity/blob/main/Chamado-01.html)

Um portal corporativo ficou indisponível. O exercício propõe dez decisões sobre conectividade, identidade, nuvem, logs e resposta a incidentes.

| [Análise de logs de autenticação](https://github.com/bruno-dsn/soc-n1-triagem-de-logs) | [Monitoramento de infraestrutura](https://github.com/bruno-dsn/painel-saude-ti-pme) |
|:---|:---|
| [![Linha do tempo de autenticações sintéticas](https://raw.githubusercontent.com/bruno-dsn/soc-n1-triagem-de-logs/main/SOC.png)](https://github.com/bruno-dsn/soc-n1-triagem-de-logs) | [![Painel de disponibilidade e capacidade de disco](https://raw.githubusercontent.com/bruno-dsn/painel-saude-ti-pme/main/Saude.png)](https://github.com/bruno-dsn/painel-saude-ti-pme) |
| Correlação de eventos em Python, análise de dispositivos e simulação de contenção com reversão. | Inventário, disponibilidade de serviços e alertas que consideram a duração do problema e a validade das coletas. |

## Arquitetura e segurança de redes

[![Modelo de matriz e filial com tráfego pelo enlace de reserva](https://raw.githubusercontent.com/bruno-dsn/packet-tracer-campus-redundante/main/Campus-reserva.png)](https://github.com/bruno-dsn/packet-tracer-campus-redundante)

| Laboratório | Decisão técnica | Conceitos |
|:---|:---|:---|
| [Rede residencial](https://github.com/bruno-dsn/packet-tracer-rede-residencial) | Isolar visitantes dos dispositivos internos | VLAN, ACL, IPv4 e IPv6 |
| [Empresa segmentada](https://github.com/bruno-dsn/packet-tracer-empresa-segmentada) | Localizar falhas de acesso entre segmentos | 802.1Q, DNS e HTTP |
| [Campus redundante](https://github.com/bruno-dsn/packet-tracer-campus-redundante) | Manter a comunicação entre matriz e filial após a perda de um enlace | OSPFv2 e rotas estáticas IPv6 |

Os painéis em Streamlit usam cenários simulados. Os repositórios de redes incluem topologias, configurações IOS e roteiros de teste. A validação no Cisco Packet Tracer está pendente.

[**Rede em Movimento**](https://github.com/bruno-dsn/rede-em-movimento) &nbsp; · &nbsp; Exercícios de fundamentos de redes e diagnóstico

## Formação

- **Redes de Computadores** · Faculdade Anhanguera, concluído em 2016.
- **Segurança Cibernética** · Matrícula na Impacta, com início previsto para fevereiro de 2027. Quero aprofundar meus estudos em segurança de aplicações, nuvem, análise forense e gestão de riscos.
- **Cisco** · Introduction to Cybersecurity e Python Essentials 1.

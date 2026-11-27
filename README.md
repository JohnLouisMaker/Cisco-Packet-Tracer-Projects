# Cisco Packet Tracer Projects

Projetos e laboratórios de redes desenvolvidos no **Cisco Packet Tracer**.

## Projeto 01 — Topologia Principal

Documentação da topologia principal disponível na pasta [projeto01](projeto01/).

### Visão geral

A rede está organizada em áreas funcionais, identificadas por cores no diagrama, e interligadas por quatro roteadores centrais **ISR4331**.

| Área | Cor | Função | Rede | Gateway |
|---|---|---|---|---|
| Externa | Azul | Servidores públicos (Google/Facebook) | 200.0.0.0/27 | 200.0.0.30 |
| Core | Laranja | Roteamento central redundante | Enlaces /30 | Varia por enlace |
| Acesso fixo | Rosa | Servidor local e PCs com DHCP | 172.16.0.0/26 | 172.16.0.62 |
| Local | Amarelo | Dispositivos conectados por Ethernet | 192.168.0.0/26 | 192.168.0.1 |
| Internet | Verde-claro | Saída por Cloud/DSL | Variável | N/A |

### Serviços e roteamento

- **DHCP:** o Servidor0 usa o endereço 172.16.0.1 e distribui endereços a partir de 172.16.0.2.
- **Gateway distribuído por DHCP:** 172.16.0.62.
- **DNS distribuído:** 8.8.8.8.
- **Core:** quatro roteadores ISR4331 (R1, R2, R3 e R4) interligam as sub-redes usando rotas estáticas.
- **Enlaces do core:** redes ponto a ponto com máscara /30.

### Validação

A conectividade foi verificada com testes **ICMP (ping)** entre os dispositivos e segmentos da topologia.

### Arquivos

Consulte a pasta [projeto01](projeto01/) para os arquivos da simulação e materiais relacionados.

## Projeto 02 — Rede Segmentada com VLANs

A pasta [projeto02](projeto02/) contém uma topologia LAN que segmenta os dispositivos por departamento e serviço usando VLANs, com foco em organização, isolamento do tráfego e administração da rede.

### Segmentação

| VLAN/Segmento | Uso | Dispositivos/serviços |
|---|---|---|
| CPD / Servers | Serviços centrais | Servidores DHCP, DNS e WEB |
| VLANs 10, 20 e 30 | Segmentos de serviços de rede | Inclui DHCP para gerenciamento de endereços IP |
| Secretaria | Administrativo | PCs do setor |
| Professores | Docentes | PCs da sala dos professores |
| Alunos | Usuários finais | Laptops, smartphones e ponto de acesso Wi-Fi |
| LAB01 | Laboratório de Informática 1 | PCs do laboratório |
| LAB02 | Laboratório de Informática 2 | PCs do laboratório |

### Componentes e conectividade

- **Switch central Cisco 2960-24TT:** backbone que interliga os segmentos.
- **Switches de borda Cisco 2960-24TT:** fornecem conectividade aos setores e laboratórios.
- **Trunks:** ligações entre o switch central e os switches de borda transportam tráfego de múltiplas VLANs.
- **Servidores DHCP:** fornecem endereços automaticamente para as VLANs 10 e 20.
- **Servidores DNS/WEB:** oferecem resolução de nomes e serviços web.

## Como abrir

1. Instale o [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. Abra o arquivo de simulação dentro da pasta do projeto.
3. Use os modos **Realtime** e **Simulation** para explorar a topologia e acompanhar o tráfego.

## Autor

**John Louis** — [GitHub](https://github.com/JohnLouisMaker)

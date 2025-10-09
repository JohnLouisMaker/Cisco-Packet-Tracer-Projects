# Documentação Simples da Rede - Topologia Principal

## 1. Visão Geral e Endereçamento

Esta rede é dividida em áreas funcionais (cores) interligadas por quatro roteadores centrais (ISR4331).

| Área | Cor | Função | Rede IP/Máscara | Gateway (Interface do Roteador) |
| :---            | :---        | :--- | :--- | :--- |
| **Externa**     | Azul        | Servidores Públicos (Google/Facebook) | `200.0.0.0 /27`      | `200.0.0.30`      |
| **Core**        | Laranja     | Roteamento Central Redundante         | Redes /30            | Variável          |
| **Acesso Fixo** | Rosa        | Servidor Local e PCs (DHCP)           | **`172.16.0.0 /26`** | **`172.16.0.62`** |
| **Wireless**    | Amarelo     | Dispositivos Sem Fio                  | `192.168.0.0 /26`    | `192.168.0.1`    |
| **Internet**    | Verde-Claro | Conexão de Saída (Cloud/DSL)          | Variável             | N/A               |

---

## 2. Configurações Chave por Segmento

### Acesso Fixo (Rosa)

* **Servidor DHCP:** O **Servidor0** (`172.16.0.1`) fornece IPs dinâmicos (DHCP) para os PCs na área rosa.
    * Pool de Endereços Inicia em: `172.16.0.2`
    * Gateway Distribuído: `172.16.0.62`
    * DNS Distribuído: Escolhido (`8.8.8.8`).

### Núcleo de Roteamento (Laranja)

* **Dispositivos:** Roteadores ISR4331 (R1, R2, R3, R4).
* **Protocolo:** *[Estático]*. A função é conectar todas as sub-redes.

### Acesso Wireless (Amarelo)

* **Dispositivo:** Home Router.
* **Serviço:** Atua como roteador/gateway para o segmento.

---

## 3. Testes Realizados

* **Protocolo:** **ICMP (Ping)** utilizado para validar a conectividade.

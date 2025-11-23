# Projeto de Rede Segmentada com VLANs

## 1. Visão Geral

Este projeto descreve a topologia de uma infraestrutura de rede local (**LAN**) que utiliza **VLANs (Redes Virtuais)** para segmentar e organizar o tráfego. O principal objetivo é garantir **segurança**, **melhor desempenho** e **organização** do ambiente, conforme a necessidade de um **projeto comercial**.

## 2. Segmentação (VLANs)

A rede foi dividida logicamente para isolar o tráfego entre diferentes departamentos e serviços.

| Segmento | Tipo de Usuário/Serviço | Dispositivos Incluídos |
| :--- | :--- | :--- |
| **VLAN CPD / Servers** | Servidores (DHCP, DNS, WEB) | Servidores de serviços essenciais. |
| **VLAN 10 / 20/ 30** | Serviços de rede específicos | DHCP para gerenciamento de IPs. |
| **Secretaria** | Administrativo | PCs do setor. |
| **Professores** | Docentes | PCs na Sala de Professores. |
| **Alunos** | Usuários Finais (Wi-Fi e Cabo) | Laptops, Smartphones, Ponto de Acesso (Access Point). |
| **LAB01** | Laboratório de Informática 1 | PCs do laboratório. |
| **LAB02** | Laboratório de Informática 2 | PCs do laboratório. |

## 3. Componentes Chave

* **Switch Central (2960-24TT INST. COMUM):** Atua como o *backbone* (espinha dorsal) central, interligando todas as VLANs.
* **Servidores DHCP:** Atribuem automaticamente endereços IP para as VLANs 10 e 20.
* **Servidor DNS/WEB:** Hospedam serviços de resolução de nomes e aplicações web.
* **Switches de Borda (2960-24TT):** Distribuem a conectividade dentro de cada setor (Secretaria, Professores, Labs).
* **Conexões Trunk:** As ligações entre o switch central e os switches de borda são configuradas como **Trunk** para transportar o tráfego de todas as VLANs simultaneamente.

## Screenshots

![Topologia](./imgs/Topologia.png)
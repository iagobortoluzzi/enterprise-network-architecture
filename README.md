# Arquitetura de Rede Corporativa Segmentada (Multi-VLAN, OSPF, NAT & ACLs)

Projeto prático de infraestrutura de redes desenvolvido no **Cisco Packet Tracer**, simulando o ambiente corporativo de uma empresa distribuída entre **Matriz**, **Filial** e **Acesso Externo (ISP)**.

![Diagrama da Topologia](docs/topologia.png)

## 🎯 Objetivos da Arquitetura

* **Segmentação Lógica e Isolamento:** Separação departamental em Camada 2 via VLANs (802.1Q) e roteamento entre sub-redes via *Router-on-a-Stick*.
* **Otimização de Endereçamento:** Subdivisão do bloco privado `172.16.0.0/16` utilizando **VLSM** (*Variable Length Subnet Mask*).
* **Centralização de Serviços:** Servidor dedicado para DNS interno e DHCP multi-escopo atendendo clientes locais e remotos via **DHCP Relay** (`ip helper-address`).
* **Roteamento Dinâmico:** Convergência automática entre Matriz e Filial utilizando **OSPF (Área 0)** com propagação de rota padrão.
* **Segurança e Hardening:** Controle de tráfego interdepartamental com **ACLs Estendidas**, mitigação de ataques L2 com **Port Security**, desativação de portas ociosas e gerência remota exclusivamente via **SSHv2**.
* **Conectividade Externa:** Tradução de endereços privados para IP público de borda utilizando **PAT (NAT Overload)**.

---

## 📐 Planejamento de Sub-redes (VLSM)

Bloco base: `172.16.0.0/16` (RFC 1918), ordenado do maior para o menor requisito de hosts:

| Setor / Finalidade | VLAN | Rede / Prefixo | Máscara Decimal | Faixa Utilizável | Broadcast | Hosts Máx. |
| :--- | :---: | :--- | :--- | :--- | :--- | :---: |
| **TI & Infraestrutura** | 10 | `172.16.1.0/25` | `255.255.255.128` | `.1` – `.126` | `.127` | 126 |
| **Financeiro** | 20 | `172.16.1.128/26` | `255.255.255.192` | `.129` – `.190` | `.191` | 62 |
| **Recursos Humanos (RH)** | 30 | `172.16.1.192/26` | `255.255.255.192` | `.193` – `.254` | `.255` | 62 |
| **Operações (Filial)** | 40 | `172.16.2.0/26` | `255.255.255.192` | `.1` – `.62` | `.63` | 62 |
| **Servidores (DMZ Interna)** | 50 | `172.16.2.64/28` | `255.255.255.240` | `.65` – `.78` | `.79` | 14 |
| **Gerência de Rede** | 99 | `172.16.2.80/28` | `255.255.255.240` | `.81` – `.94` | `.95` | 14 |
| **Link WAN (Matriz ↔ Filial)** | — | `172.16.255.0/30` | `255.255.255.252` | `.1` – `.2` | `.3` | 2 |
| **Link WAN (Matriz ↔ ISP)** | — | `200.100.50.0/30` | `255.255.255.252` | `.1` – `.2` | `.3` | 2 |

---

## 🖥️ Tabela de Endereçamento por Dispositivo

| Dispositivo | Interface | Endereço IP | Máscara | Gateway Padrão | VLAN | Função |
| :--- | :--- | :--- | :--- | :--- | :---: | :--- |
| **R1-MATRIZ** | `G0/0.10` | `172.16.1.1` | `255.255.255.128` | — | 10 | Gateway VLAN TI (dot1Q) |
| **R1-MATRIZ** | `G0/0.20` | `172.16.1.129` | `255.255.255.192` | — | 20 | Gateway VLAN Financeiro |
| **R1-MATRIZ** | `G0/0.30` | `172.16.1.193` | `255.255.255.192` | — | 30 | Gateway VLAN RH + ACL In |
| **R1-MATRIZ** | `G0/0.50` | `172.16.2.65` | `255.255.255.240` | — | 50 | Gateway VLAN Servidores |
| **R1-MATRIZ** | `G0/0.99` | `172.16.2.81` | `255.255.255.240` | — | 99 | Gateway Gerência (Native VLAN) |
| **R1-MATRIZ** | `G0/1` | `172.16.255.1` | `255.255.255.252` | — | — | Enlace WAN Matriz ↔ Filial |
| **R1-MATRIZ** | `G0/2` | `200.100.50.1` | `255.255.255.252` | — | — | Enlace WAN Matriz ↔ ISP (`nat outside`) |
| **SW1-MATRIZ** | `VLAN 99` | `172.16.2.82` | `255.255.255.240` | `172.16.2.81` | 99 | Interface SVI de gerência SSH |
| **R2-FILIAL** | `G0/0` | `172.16.2.1` | `255.255.255.192` | — | 40 | Gateway LAN Filial |
| **R2-FILIAL** | `G0/1` | `172.16.255.2` | `255.255.255.252` | — | — | Enlace WAN Filial ↔ Matriz |
| **R3-ISP** | `G0/0` | `200.100.50.2` | `255.255.255.252` | — | — | Borda do Provedor (ISP) |
| **R3-ISP** | `G0/1` | `8.8.8.1` | `255.255.255.0` | — | — | Gateway da rede pública simulada |
| **SRV-DHCP-DNS** | `Fa0` | `172.16.2.66` | `255.255.255.240` | `172.16.2.65` | 50 | Servidor Central DHCP e DNS |
| **SRV-WEB-INT** | `Fa0` | `172.16.2.67` | `255.255.255.240` | `172.16.2.65` | 50 | Intranet (`intranet.empresa.local`) |
| **SRV-EXT-WEB** | `Fa0` | `8.8.8.8` | `255.255.255.0` | `8.8.8.1` | — | Servidor Web Público (`www.portalexterno.com`) |
| **Estações (PCs)**| `Fa0` | *Via DHCP* | *Conforme VLAN* | *Conforme VLAN* | 10–40 | `PC-TI`, `PC-FIN`, `PC-RH`, `PC-FILIAL` |

---

## 🔒 Políticas de Segurança Implementadas

* **Segmentação e Controle de Acesso (ACL Estendida):** A lista `BLOQUEIA_RH_FIN` aplicada na entrada da sub-interface `G0/0.30` bloqueia todo o tráfego IP originado na sub-rede do RH (`172.16.1.192/26`) com destino ao Financeiro (`172.16.1.128/26`), mantendo o acesso da TI irrestrito para suporte técnico.
* **Proteção de Camada 2 (Port Security & Hardening):** Portas de acesso configuradas com `port-security` (`maximum 2`, `mac-address sticky`, `violation restrict`) e `spanning-tree portfast`. Todas as interfaces físicas não utilizadas foram administrativamente desabilitadas (`shutdown`), e a VLAN nativa do tronco foi alterada para a `VLAN 99`.
* **Gerência Segura:** Acesso remoto via Telnet bloqueado (`transport input ssh`), exigindo autenticação local criptografada e chaves RSA de 1024 bits sobre SSHv2.
* **Isolamento de Roteamento:** Interfaces de usuários configuradas como `passive-interface` no processo OSPF para impedir injeção ou interceptação de pacotes *Hello* nas LANs.

---

## 🧪 Evidências de Validação

### 1. DHCP Relay e Resolução DNS Interna (Filial ↔ Matriz)
Estação remota da Filial (`PC-FILIAL`) obtendo endereçamento dinâmico (`172.16.2.11/26`) a partir do servidor central na Matriz (`172.16.2.66`) e acessando a intranet corporativa via nome de domínio (`intranet.empresa.local`):

![Configuração DHCP Filial](docs/validacao-dhcp-filial.png)
![Acesso à Intranet](docs/validacao-web-intranet.png)

### 2. Aplicação de Políticas de Firewall (ACL Estendida)
Bloqueio de pacotes ICMP originados no `PC-RH` (`172.16.1.192/26`) com destino ao `PC-FIN` (`172.16.1.135`), enquanto o `PC-TI` (`172.16.1.0/25`) mantém conectividade irrestrita para suporte:

![Bloqueio ACL RH para Financeiro](docs/validacao-acl-bloqueio-rh.png)
![Acesso Liberado TI para Financeiro](docs/validacao-acl-acesso-ti.png)

### 3. Roteamento Dinâmico OSPF, NAT/PAT e Acesso Externo
Rota da Filial (`172.16.2.0/26`) aprendida dinamicamente via OSPF no `R1-MATRIZ`, tradução PAT para o IP público `200.100.50.1` e acesso web ao servidor externo (`www.portalexterno.com` / `8.8.8.8`):

![Validação OSPF e NAT](docs/validacao-nat-ospf.png)
![Acesso ao Portal Externo](docs/acesso-portalexterno.png)

---

## 📂 Estrutura do Repositório

```text
├── configs/                           # Arquivos running-config exportados e roteiro CLI
│   ├── comandos.md                    # Passo a passo de comandos IOS por dispositivo
│   ├── R1-MATRIZ.txt
│   ├── R2-FILIAL.txt
│   ├── R3-ISP.txt
│   ├── SW1-MATRIZ.txt
│   └── SW2-FILIAL.txt
├── docs/                              # Diagrama e evidências de testes
│   ├── topologia.png
│   ├── validacao-dhcp-filial.png
│   ├── validacao-web-intranet.png
│   ├── validacao-acl-bloqueio-rh.png
│   ├── validacao-acl-acesso-ti.png
│   ├── validacao-nat-ospf.png
│   └── acesso-portalexterno.png
├── topology/                          # Arquivo fonte do Cisco Packet Tracer
│   └── empresa-enterprise.pkt
└── README.md
```

## 🚀 Como Executar

1. Faça o download do arquivo `topology/empresa-enterprise.pkt`.
2. Abra o arquivo utilizando o **Cisco Packet Tracer** (versão 8.2 ou superior).
3. Aguarde a convergência do Spanning Tree e do OSPF (ou utilize o atalho `Alt + D` para avançar o tempo de simulação).
4. Caso deseje replicar a configuração do zero em um laboratório limpo, utilize o guia completo em [configs/comandos.md](configs/comandos.md).
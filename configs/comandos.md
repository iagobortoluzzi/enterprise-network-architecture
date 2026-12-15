# comandos

- SW1-MATRIZ
    
    ```
    enable
    configure terminal
    hostname SW1-MATRIZ
    no ip domain-lookup
    service password-encryption
    enable secret Cisco@Admin2026
    
    ! Criacao das VLANs
    vlan 10
     name TI
    vlan 20
     name FINANCEIRO
    vlan 30
     name RH
    vlan 50
     name SERVIDORES
    vlan 99
     name GERENCIA
    exit
    
    ! Porta Trunk para o Roteador R1-MATRIZ
    interface GigabitEthernet0/1
     description TRUNK_R1-MATRIZ
     switchport mode trunk
     switchport trunk native vlan 99
     switchport trunk allowed vlan 10,20,30,50,99
     no shutdown
    exit
    
    ! Portas Access com Port Security (Estacoes de Trabalho)
    interface FastEthernet0/1
     description PC-TI
     switchport mode access
     switchport access vlan 10
     switchport port-security
     switchport port-security maximum 2
     switchport port-security mac-address sticky
     switchport port-security violation restrict
     spanning-tree portfast
     no shutdown
    exit
    
    interface FastEthernet0/5
     description PC-FIN
     switchport mode access
     switchport access vlan 20
     switchport port-security
     switchport port-security maximum 2
     switchport port-security mac-address sticky
     switchport port-security violation restrict
     spanning-tree portfast
     no shutdown
    exit
    
    interface FastEthernet0/10
     description PC-RH
     switchport mode access
     switchport access vlan 30
     switchport port-security
     switchport port-security maximum 2
     switchport port-security mac-address sticky
     switchport port-security violation restrict
     spanning-tree portfast
     no shutdown
    exit
    
    ! Portas Access dos Servidores
    interface range FastEthernet0/20 - 21
     description SERVIDORES_VLAN50
     switchport mode access
     switchport access vlan 50
     spanning-tree portfast
     no shutdown
    exit
    
    ! Desabilitando portas nao utilizadas (Hardening basico)
    interface range FastEthernet0/2 - 4, FastEthernet0/6 - 9, FastEthernet0/11 - 19, FastEthernet0/22 - 24, GigabitEthernet0/2
     shutdown
    exit
    
    ! Interface de Gerencia (SVI) e Acesso SSH
    interface Vlan99
     ip address 172.16.2.82 255.255.255.240
     no shutdown
    exit
    ip default-gateway 172.16.2.81
    
    ip domain-name empresa.local
    username admin secret Cisco@SSH2026
    crypto key generate rsa modulus 1024
    ip ssh version 2
    
    line vty 0 15
     login local
     transport input ssh
    exit
    
    end
    write memory
    ```
    
- SW2-FILIAL
    
    ```
    enable
    configure terminal
    hostname SW2-FILIAL
    no ip domain-lookup
    service password-encryption
    enable secret Cisco@Admin2026
    
    vlan 40
     name OPERACOES_FILIAL
    exit
    
    interface GigabitEthernet0/1
     description UPLINK_R2-FILIAL
     switchport mode access
     switchport access vlan 40
     no shutdown
    exit
    
    interface FastEthernet0/1
     description PC-FILIAL
     switchport mode access
     switchport access vlan 40
     switchport port-security
     switchport port-security maximum 2
     switchport port-security mac-address sticky
     switchport port-security violation restrict
     spanning-tree portfast
     no shutdown
    exit
    
    interface range FastEthernet0/2 - 24, GigabitEthernet0/2
     shutdown
    exit
    
    end
    write memory
    ```
    
- R1-MATRIZ
    
    ```
    enable
    configure terminal
    hostname R1-MATRIZ
    no ip domain-lookup
    service password-encryption
    enable secret Cisco@Admin2026
    
    ! Ativando interface fisica do Trunk
    interface GigabitEthernet0/0
     description TRUNK_PARA_SW1-MATRIZ
     no shutdown
    exit
    
    ! Sub-interfaces (Gateways das VLANs + DHCP Relay)
    interface GigabitEthernet0/0.10
     description GATEWAY_VLAN10_TI
     encapsulation dot1Q 10
     ip address 172.16.1.1 255.255.255.128
     ip helper-address 172.16.2.66
     ip nat inside
    exit
    
    interface GigabitEthernet0/0.20
     description GATEWAY_VLAN20_FINANCEIRO
     encapsulation dot1Q 20
     ip address 172.16.1.129 255.255.255.192
     ip helper-address 172.16.2.66
     ip nat inside
    exit
    
    interface GigabitEthernet0/0.30
     description GATEWAY_VLAN30_RH
     encapsulation dot1Q 30
     ip address 172.16.1.193 255.255.255.192
     ip helper-address 172.16.2.66
     ip nat inside
     ip access-group BLOQUEIA_RH_FIN in
    exit
    
    interface GigabitEthernet0/0.50
     description GATEWAY_VLAN50_SERVIDORES
     encapsulation dot1Q 50
     ip address 172.16.2.65 255.255.255.240
     ip nat inside
    exit
    
    interface GigabitEthernet0/0.99
     description GATEWAY_VLAN99_GERENCIA
     encapsulation dot1Q 99 native
     ip address 172.16.2.81 255.255.255.240
    exit
    
    ! Link WAN para Filial
    interface GigabitEthernet0/1
     description WAN_PARA_R2-FILIAL
     ip address 172.16.255.1 255.255.255.252
     ip nat inside
     no shutdown
    exit
    
    ! Link WAN para Internet (ISP)
    interface GigabitEthernet0/2
     description WAN_PARA_R3-ISP
     ip address 200.100.50.1 255.255.255.252
     ip nat outside
     no shutdown
    exit
    
    ! ACL Estendida: Bloqueia RH (VLAN 30) -> Financeiro (VLAN 20), libera o resto
    ip access-list extended BLOQUEIA_RH_FIN
     deny ip 172.16.1.192 0.0.0.63 172.16.1.128 0.0.0.63
     permit ip any any
    exit
    
    ! Roteamento Dinamico OSPF (Area 0) + Propagacao de Rota Default
    router ospf 1
     router-id 1.1.1.1
     passive-interface default
     no passive-interface GigabitEthernet0/1
     network 172.16.1.0 0.0.0.127 area 0
     network 172.16.1.128 0.0.0.63 area 0
     network 172.16.1.192 0.0.0.63 area 0
     network 172.16.2.64 0.0.0.15 area 0
     network 172.16.2.80 0.0.0.15 area 0
     network 172.16.255.0 0.0.0.3 area 0
     default-information originate
    exit
    
    ! Rota Padrao para o Provedor (ISP)
    ip route 0.0.0.0 0.0.0.0 200.100.50.2
    
    ! Configuracao de NAT/PAT (Overload) para saida Internet
    access-list 10 permit 172.16.0.0 0.0.255.255
    ip nat inside source list 10 interface GigabitEthernet0/2 overload
    
    ! Acesso Remoto SSH
    ip domain-name empresa.local
    username admin secret Cisco@SSH2026
    crypto key generate rsa modulus 1024
    ip ssh version 2
    line vty 0 4
     login local
     transport input ssh
    exit
    
    end
    write memory
    ```
    
- R2-FILIAL
    
    ```
    enable
    configure terminal
    hostname R2-FILIAL
    no ip domain-lookup
    service password-encryption
    enable secret Cisco@Admin2026
    
    interface GigabitEthernet0/0
     description LAN_FILIAL_VLAN40
     ip address 172.16.2.1 255.255.255.192
     ip helper-address 172.16.2.66
     no shutdown
    exit
    
    interface GigabitEthernet0/1
     description WAN_PARA_R1-MATRIZ
     ip address 172.16.255.2 255.255.255.252
     no shutdown
    exit
    
    router ospf 1
     router-id 2.2.2.2
     passive-interface default
     no passive-interface GigabitEthernet0/1
     network 172.16.2.0 0.0.0.63 area 0
     network 172.16.255.0 0.0.0.3 area 0
    exit
    
    ip domain-name empresa.local
    username admin secret Cisco@SSH2026
    crypto key generate rsa modulus 1024
    ip ssh version 2
    line vty 0 4
     login local
     transport input ssh
    exit
    
    end
    write memory
    ```
    
- R3-ISP
    
    ```
    enable
    configure terminal
    hostname R3-ISP
    no ip domain-lookup
    service password-encryption
    enable secret Cisco@Admin2026
    
    interface GigabitEthernet0/0
     description LINK_CLIENTE_MATRIZ
     ip address 200.100.50.2 255.255.255.252
     no shutdown
    exit
    
    interface GigabitEthernet0/1
     description REDE_PUBLICA_WEB
     ip address 8.8.8.1 255.255.255.0
     no shutdown
    exit
    
    end
    write memory
    ```
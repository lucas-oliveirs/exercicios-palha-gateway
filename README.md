# Anotações Linux – Servidor Gateway com iptables

Guia passo a passo com base no vídeo para configurar um servidor Ubuntu como Gateway de Rede, permitindo que máquinas de uma rede interna acessem a internet através dele.

---

## 1. Configuração de Rede (Pré-requisitos)

O objetivo é ter duas placas de rede: uma conectada à internet (Externa) e outra conectada à rede dos clientes (Interna).

1) **Configurar a VM (Ex.: VirtualBox)** [00:01:08]:
   * **Adaptador 1:** Modo "Bridge" (para se conectar à rede externa/internet) [00:01:17].
   * **Adaptador 2:** "Rede Interna" (para a rede dos clientes que usarão o gateway) [00:01:45].

2) **Verificar e Configurar Interfaces no Linux:**
   * `networkctl`
       * Verifica se as duas placas de rede foram detectadas pelo sistema (ex: `enp0s3` e `enp0s8`) [00:03:09].
   * `nano /etc/netplan/50-cloud-init.yaml`
       * Edita o arquivo de configuração de rede (o nome pode variar) [00:03:35].

   **Conteúdo de exemplo para o Netplan [00:04:04]:**
   (Salvar com `Ctrl+O` e sair com `Ctrl+X`)
   ~~~ini
   network:
     ethernets:
       enp0s3: # Placa externa (Bridge)
         dhcp4: true
       enp0s8: # Placa interna (Rede Interna)
         dhcp4: false
         addresses:
           - 192.168.10.1/24 # IP estático para ser o gateway da rede interna
     version: 2
   ~~~

3) **Aplicar e Verificar IPs:**
   * `netplan apply`
       * Aplica as novas configurações de rede (o vídeo não mostra, mas é necessário).
   * `ipa` ou `ip a`
       * Verifica se os IPs foram aplicados corretamente nas interfaces [00:05:28].
   * `ping [IP_DA_REDE_EXTERNA]`
       * Testa a conectividade da placa "Bridge" (ex: `ping 192.168.0.166`) [00:06:27].
   * `ping 192.168.10.1`
       * Testa a conectividade da placa de "Rede Interna" [00:06:27].
   * `ping www.fatecosasco.com.br`
       * Testa a conectividade do servidor com a internet [00:06:37].

---

## 2. Habilitando Repasse de Pacotes (Kernel)

Para o servidor atuar como um gateway, o kernel do Linux precisa ser instruído a encaminhar pacotes de uma rede para outra.

1) `cd /etc`
    * Acessa o diretório de configurações [00:06:58].
2) `cp sysctl.conf sysctl.conf.backup`
    * Cria um backup do arquivo antes de editá-lo [00:07:50].
3) `nano /etc/sysctl.conf`
    * Edita o arquivo de controle do kernel [00:08:03].
4) **Dentro do editor `nano`:**
    * Use `Ctrl+W` para buscar (Search) por `forward` [00:08:45].
    * Localize a linha `#net.ipv4.ip_forward=1`.
    * **Descomente** a linha (remova o `#` do início) para que fique assim [00:09:25]:
    ~~~
    net.ipv4.ip_forward=1
    ~~~
    * Salve (`Ctrl+O`, `Enter`) e saia (`Ctrl+X`) [00:09:40].

5) `sysctl -p`
    * Aplica as alterações do kernel imediatamente, sem precisar reiniciar a máquina [00:10:08]. O sistema deve retornar `net.ipv4.ip_forward = 1`.

---

## 3. Configurando NAT (Network Address Translation) com iptables

Esta é a etapa que "mascara" o tráfego da rede interna, fazendo com que todo o tráfego pareça vir do próprio servidor gateway.

1) `iptables -t nat -L`
    * Lista as regras atuais da tabela NAT. Inicialmente, as "chains" (como `POSTROUTING`) devem estar vazias [00:11:26].

2) `iptables -t nat -o enp0s3 -A POSTROUTING -j MASQUERADE`
    * Este é o comando principal que ativa o NAT [00:13:50].

   **Explicação do comando:**
   * `-t nat`: Especifica que queremos usar a tabela de NAT (Network Address Translation) [00:11:35].
   * `-o enp0s3`: (Output Interface) Aplica a regra apenas a pacotes que estão **saindo** pela interface externa (a `enp0s3`, que tem acesso à internet) [00:13:50].
   * `-A POSTROUTING`: Adiciona (`-A`) a regra à "chain" `POSTROUTING`. Isso significa que a regra é aplicada *depois* que o Linux decidiu para onde o pacote vai [00:14:11].
   * `-j MASQUERADE`: O "alvo" (jump) da regra. `MASQUERADE` troca automaticamente o IP de origem dos pacotes (ex: 192.168.10.50) pelo IP da interface de saída (o IP público ou da rede externa do servidor) [00:14:29].

3) `iptables -t nat -L`
    * Lista as regras novamente. Agora você deve ver a regra `MASQUERADE` aplicada à chain `POSTROUTING` para a interface `enp0s3` [00:16:38].

---

## 4. Tornando as Regras Persistentes (Pós-Reboot)

Por padrão, as regras do `iptables` são voláteis e desaparecem quando a máquina é reiniciada [00:00:50], [00:17:34]. Estes passos garantem que elas sejam recarregadas automaticamente.

1) **Demonstração do Problema (Opcional):**
   * `init 6` # Reinicia a máquina [00:17:44].
   * `iptables -t nat -L` # Ao logar novamente, você verá que a regra `MASQUERADE` sumiu [00:18:16].

2) **Recriar a Regra (se você reiniciou):**
   * `iptables -t nat -o enp0s3 -A POSTROUTING -j MASQUERADE` [00:18:51]
       * Precisamos que a regra esteja ativa na memória para podermos salvá-la.

3) **Instalar o Pacote de Persistência:**
   * `apt update` [00:20:02]
   * `apt install iptables-persistent -y` [00:20:22]

4) **Configuração Durante a Instalação:**
   * Um menu de configuração aparecerá no terminal.
   * `Salvar regras atuais de IPv4?` -> Selecione `<Sim>` [00:21:07].
   * `Salvar regras atuais de IPv6?` -> Selecione `<Sim>` (mesmo que não tenhamos configurado) [00:21:14].

5) **Verificar e Salvar Regras:**
   * `systemctl status netfilter-persistent`
       * Verifica se o novo serviço está instalado e ativo [00:21:49].
   * `netfilter-persistent save`
       * Comando explícito para forçar o salvamento das regras que estão atualmente na memória para os arquivos de configuração [00:23:07].
   * `systemctl restart netfilter-persistent`
       * Reinicia o serviço para garantir que ele carregue as regras salvas [00:23:56].

6) **Teste Final:**
   * `init 6`
       * Reinicia a máquina pela última vez [00:24:37].
   * `iptables -t nat -L`
       * Após logar, execute este comando. A regra `MASQUERADE` deve continuar listada, provando que a configuração é persistente [00:25:15].

---

## Observações

* Execute todos os comandos como **root** ou utilizando `sudo`.
* Os nomes das interfaces de rede (ex: `enp0s3`, `enp0s8`) podem variar dependendo da sua máquina. Use os nomes que aparecem no comando `networkctl` ou `ipa`.
* Este guia cobre apenas a configuração do **Servidor Gateway**. As máquinas "cliente" da rede interna precisarão ser configuradas para usar o IP `192.168.10.1` como seu gateway padrão [00:25:35].

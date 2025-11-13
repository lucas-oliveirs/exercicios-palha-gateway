# Anotações Linux – Servidor Gateway com iptables

Guia passo a passo (versão comentada) para configurar um servidor Ubuntu como Gateway de Rede. O objetivo é fazer o servidor **repassar pacotes** e fazer **NAT (Network Address Translation)**, permitindo que máquinas de uma rede interna acessem a internet através dele [00:00:20].

> **Contexto Importante:** O repasse de pacotes e o NAT não são nativos ou automáticos. Precisamos habilitá-los [00:00:42]. Além disso, a regra de NAT do `iptables` não é persistente; ela é **perdida toda vez que a máquina reinicia** [00:00:50]. Este guia resolve ambos os problemas.

---

## 1. Configuração de Rede (Pré-requisitos)

O objetivo é ter duas placas de rede: uma conectada à internet (Externa) e outra conectada à rede dos clientes (Interna).

1) **Configurar a VM (Ex.: VirtualBox)** [00:01:08]:
   * **Adaptador 1:** Modo "Bridge" [00:01:17].
     * *Comentário:* Isso conecta a VM diretamente à rede física local, permitindo que ela pegue um IP do roteador principal e acesse a internet.
   * **Adaptador 2:** "Rede Interna" [00:01:45].
     * *Comentário:* Isso cria uma rede privada virtual que só existe para as VMs. Nosso servidor será o único "portão" de saída dessa rede.

2) **Verificar e Configurar Interfaces no Linux:**
   * `networkctl`
       * Verifica se as duas placas de rede foram detectadas (ex: `enp0s3` e `enp0s8`) [00:03:09].
   * `nano /etc/netplan/50-cloud-init.yaml`
       * Edita o arquivo de configuração de rede [00:03:35].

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

3) **Aplicar e Verificar IPs (Testes de Validação):**
   * `netplan apply` (Este comando não foi mostrado, mas é necessário)
   * `ipa` ou `ip a`
       * Verifica se os IPs foram aplicados corretamente [00:05:28].
   * `ping [IP_DA_REDE_EXTERNA]`
       * Testa a conectividade da placa "Bridge" (ex: `ping 192.168.0.166`) [00:06:27].
   * `ping 192.168.10.1`
       * Testa a conectividade da placa de "Rede Interna" [00:06:27].
   * `ping www.fatecosasco.com.br`
       * **Teste crucial:** Confirma que o *próprio servidor* tem acesso à internet [00:06:37].

---

## 2. Habilitando Repasse de Pacotes (Kernel)

Esta é a primeira das duas grandes etapas. Para o servidor atuar como um gateway, o kernel do Linux precisa ser instruído a encaminhar (repassar) pacotes de uma rede para outra.

1) `cd /etc`
    * Acessa o diretório de configurações [00:06:58].
2) `cp sysctl.conf sysctl.conf.backup`
    * **Boa prática:** Cria um backup do arquivo antes de editá-lo [00:07:50].
3) `nano /etc/sysctl.conf`
    * Edita o arquivo de controle do kernel [00:08:03].
4) **Dentro do editor `nano`:**
    * Use `Ctrl+W` para buscar (Search) por `forward` [00:08:45].
    * Localize a linha `#net.ipv4.ip_forward=1`.

    > **Explicação do Professor [00:09:07]:** O valor `0` (que é o padrão) significa que o **repasse de pacotes está bloqueado**. Para o servidor funcionar como gateway, precisamos mudar esse valor para `1`, que **permite o repasse de pacotes**.

    * **Descomente** a linha (remova o `#` do início) para que fique assim [00:09:25]:
    ~~~
    net.ipv4.ip_forward=1
    ~~~
    * Salve (`Ctrl+O`, `Enter`) e saia (`Ctrl+X`) [00:09:40].

5) `sysctl -p`
    * **Comando de Publicação:** Aplica ("publica") as alterações do kernel imediatamente, sem precisar reiniciar a máquina [00:10:08]. O sistema deve retornar `net.ipv4.ip_forward = 1`.

> Neste momento, metade do trabalho está feito: a máquina *permite* o repasse. Agora, precisamos *traduzir* os endereços [00:10:30].

---

## 3. Configurando NAT (Network Address Translation) com iptables

Esta é a segunda etapa: usar o `iptables` (o sistema de firewall nativo do Linux [00:11:07]) para fazer a tradução de endereços.

1) `iptables -t nat -L`
    * **Teste de Verificação 1:** Lista as regras atuais da tabela `nat` (tradução de endereços) [00:11:26]. Vemos que a "chain" `POSTROUTING` está vazia.

2) `iptables -t nat -o enp0s3 -A POSTROUTING -j MASQUERADE`
    * Este é o comando principal que ativa o NAT [00:13:50].

   **Explicação detalhada do comando:**
   * `-t nat`: Especifica que queremos usar a tabela de **N**etwork **A**ddress **T**ranslation [00:11:35].
   * `-o enp0s3`: (Output Interface) Aplica a regra apenas a pacotes que estão **saindo** (`-o`) pela interface externa (a `enp0s3`, que tem acesso à internet) [00:13:50].
   * `-A POSTROUTING`: Adiciona (`-A`) a regra à "chain" `POSTROUTING`.
     * *Comentário:* `POSTROUTING` (Pós-Roteamento) é a regra que se aplica *depois* que o servidor já decidiu por onde o pacote vai sair (no caso, pela `enp0s3`). É o local ideal para traduzir o IP de origem [00:13:03].
   * `-j MASQUERADE`: O "alvo" (jump) da regra.
     * > **Explicação do Professor [00:14:29]:** `MASQUERADE` (Mascarar) é o que faz o NAT. Ele "esconde" as máquinas da rede interna (ex: 192.168.10.50, 10.51...) e faz com que todo o tráfego de saída pareça vir *do próprio servidor*. Para o mundo externo, é como se apenas uma máquina estivesse acessando a internet.

3) `iptables -t nat -L`
    * **Teste de Verificação 2:** Lista as regras novamente. Agora vemos a regra `MASQUERADE` aplicada à chain `POSTROUTING` [00:16:38].

---

## 4. Tornando as Regras Persistentes (Pós-Reboot)

Neste ponto, o gateway *já está funcionando*. O problema é que essa regra do `iptables` será perdida no próximo reboot [00:17:34].

1) **Simulação de Falha (Reboot):**
   * `init 6` # Reinicia a máquina [00:17:44].
   * (Após logar novamente...)
   * `iptables -t nat -L`
     * **Resultado da Simulação:** A regra `MASQUERADE` desapareceu [00:18:16]. Precisamos corrigir isso.

2) **Recriar a Regra (para poder salvar):**
   * `iptables -t nat -o enp0s3 -A POSTROUTING -j MASQUERADE` [00:18:51]
       * *Comentário:* Precisamos que a regra esteja ativa na memória *antes* de pedir ao sistema para salvá-la.

3) **Instalar o Pacote de Persistência:**
   * `apt update` [00:20:02]
   * `apt install iptables-persistent -y` [00:20:22]
     * *Comentário:* Este pacote provê um serviço (`netfilter-persistent`) cujo único trabalho é salvar as regras atuais e recarregá-las durante a inicialização [00:19:35].

4) **Configuração Durante a Instalação:**
   * Um menu de configuração aparecerá no terminal.
   * `Salvar regras atuais de IPv4?` -> Selecione `<Sim>` [00:21:07].
   * `Salvar regras atuais de IPv6?` -> Selecione `<Sim>` [00:21:14].

5) **Verificar e Salvar Regras:**
   * `systemctl status netfilter-persistent`
       * Verifica se o novo serviço está instalado e ativo [00:21:49].
   * `netfilter-persistent save`
       * **Comando de Salvamento:** Força o serviço a salvar *agora* todas as regras (que recriamos no passo 2) para os arquivos de configuração [00:23:07].
   * `systemctl restart netfilter-persistent`
       * Reinicia o serviço para garantir que ele carregue as regras salvas [00:23:56].

6) **Teste Final de Persistência (O "Teste de Fogo"):**
   * `init 6`
       * Reinicia a máquina pela última vez [00:24:37].
   * (Após logar novamente...)
   * `iptables -t nat -L`
       * **Resultado Final:** A regra `MASQUERADE` continua listada [00:25:15]. O servidor gateway agora está completo e resistente a reboots.

---

## Observações

* Execute todos os comandos como **root** ou utilizando `sudo`.
* Os nomes das interfaces (`enp0s3`, `enp0s8`) podem variar. Use os nomes que aparecem no comando `networkctl` ou `ipa`.
* Este guia cobriu o **Servidor**. O próximo passo (mostrado em outro vídeo) é configurar as máquinas "Cliente" da rede interna (ex: Windows) para usarem o IP `192.168.10.1` como seu gateway padrão [00:25:35].

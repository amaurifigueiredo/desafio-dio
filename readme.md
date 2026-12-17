# Laboratório de auditoria de autenticação com Kali Linux e Medusa

**Autor:** Amauri Dias Figueiredo Campos

Este projeto apresenta um laboratório prático para estudar tentativas de autenticação em FTP e SMB, além das particularidades de um formulário web vulnerável. Os exercícios devem ser realizados exclusivamente em máquinas virtuais próprias, isoladas e configuradas para fins educacionais.

> **Aviso de segurança:** não execute os comandos deste projeto contra sistemas, contas ou redes de terceiros. Não conecte máquinas vulneráveis em modo *bridge*. Use apenas wordlists pequenas, fictícias e criadas para o laboratório; não utilize credenciais reais nem listas obtidas de vazamentos.

## Objetivos de aprendizagem

- Configurar um ambiente isolado com Kali Linux e Metasploitable 2 no VirtualBox.
- Realizar testes controlados de autenticação em FTP e SMB com o Medusa.
- Examinar um formulário do DVWA e compreender por que a automação de formulários web pode exigir recursos além de um módulo HTTP genérico.
- Registrar e interpretar evidências, reconhecer limitações e recomendar medidas de mitigação.
- Organizar o projeto como portfólio técnico, sem divulgar credenciais ou outros dados sensíveis.

## Estrutura sugerida do repositório

```text
medusa-lab/
├── README.md
├── wordlists/
│   ├── lab-users.txt
│   └── lab-passwords.txt
└── images/
    ├── 01-topologia.png
    ├── 02-configuracao-rede.png
    ├── 03-teste-ftp.png
    ├── 04-teste-smb.png
    └── 05-dvwa.png
```

Os arquivos de wordlist devem conter apenas dados fictícios destinados ao laboratório. A pasta `images/` é opcional; inclua nela somente capturas feitas no próprio ambiente de testes. Antes de compartilhar, remova senhas, cookies, tokens, dados pessoais e quaisquer informações que possam identificar sistemas ou contas.

## Requisitos

- Oracle VirtualBox.
- Kali Linux atualizado, com o Medusa instalado.
- Metasploitable 2, obtido de uma fonte confiável e executado exclusivamente em uma rede isolada.
- DVWA instalado em uma VM ou em outro ambiente acessível somente pela rede do laboratório.
- Memória suficiente para executar as VMs. Como referência, considere pelo menos 4 GB disponíveis no computador hospedeiro; a necessidade real depende da quantidade de máquinas e da configuração de cada uma.

## Topologia e isolamento

Exemplo de endereçamento:

| Máquina | Adaptador | Endereço ilustrativo |
|---|---|---:|
| Kali Linux | Host-only | `192.168.56.10` |
| Metasploitable 2 | Host-only | `192.168.56.20` |
| DVWA, se separado | Host-only | `192.168.56.30` |

Os endereços acima são exemplos, não valores a serem presumidos. Confirme os endereços atribuídos às VMs e substitua os exemplos nos comandos antes de iniciar os testes.

### Configuração recomendada

1. Desligue as VMs antes de alterar as configurações de rede.
2. No VirtualBox, configure as VMs para usar a mesma rede **Host-only**.
3. Não conecte a VM vulnerável a uma rede *bridge*. O modo *Host-only* restringe a comunicação à máquina hospedeira e às VMs conectadas a essa rede, mas não dispensa a revisão das configurações e das regras de acesso.
4. Se precisar baixar ferramentas, faça isso antes dos testes. Em seguida, desconecte da VM vulnerável qualquer adaptador NAT ou outro adaptador com acesso externo.
5. Crie snapshots antes dos exercícios para facilitar a restauração do estado inicial.
6. Confirme que o alvo vulnerável não consegue alcançar a internet nem sistemas externos ao laboratório.

## Preparação do Kali

No Kali, verifique a conectividade com o alvo e a disponibilidade do Medusa. Os comandos abaixo são exemplos para a rede ilustrativa:

- Ver interfaces e endereços: `ip addr`
- Testar conectividade com o alvo: `ping -c 2 192.168.56.20`
- Verificar a instalação do Medusa: `medusa -h`
- Se o Medusa não estiver instalado, instale-o pelo gerenciador oficial do sistema, antes de executar os testes: `sudo apt update && sudo apt install medusa`

Faça inventário apenas do alvo do laboratório. Por exemplo, uma verificação limitada de serviços pode ser feita com `nmap -sV -p 21,139,445 192.168.56.20`. Não amplie o intervalo para redes externas.

## Wordlists didáticas

Crie a pasta `wordlists/` e mantenha os arquivos pequenos. Os exemplos desta seção são fictícios e servem apenas para demonstrar o formato; não devem ser reutilizados como credenciais em outros sistemas.

### `wordlists/lab-users.txt`

Inclua um nome de usuário por linha e somente contas criadas ou confirmadas no laboratório. Por exemplo, o arquivo pode conter `labuser` e `audituser`.

### `wordlists/lab-passwords.txt`

Inclua poucas senhas fictícias, uma por linha. Por exemplo: `Lab-Only-2026!`, `Training-Only-42` e `NotThePassword-7`.

No exercício de *password spraying*, escolha **uma única senha fictícia por rodada** e teste-a somente contra dois ou três usuários confirmados no alvo do laboratório. Não use credenciais reais, padrões corporativos ou listas de senhas vazadas.

## Cenário 1 — Teste controlado de FTP

1. Confirme que o serviço FTP está ativo no alvo e que a porta identificada corresponde ao serviço esperado.
2. Use somente as listas pequenas e fictícias preparadas para o exercício.
3. Mantenha a concorrência baixa e execute um teste por vez para reduzir o impacto no serviço.
4. Registre a data, o IP privado do alvo, os nomes das listas, o comando executado e o resultado observado.
5. Se a autenticação for aceita, limite a validação ao necessário para comprovar o resultado. Não leia, copie nem altere arquivos alheios ao exercício.

Exemplo de comando com as listas do repositório, usando o endereço ilustrativo:

`medusa -h 192.168.56.20 -U wordlists/lab-users.txt -P wordlists/lab-passwords.txt -M ftp -t 1`

As opções podem variar conforme a versão do Medusa e do módulo. Consulte a ajuda local, por exemplo, com `medusa -M ftp -q`, e execute o comando somente contra o alvo autorizado do laboratório.

### O que registrar

- Serviço e porta testados.
- Quantidade de usuários e senhas incluídos nas listas.
- Limite de tarefas usado.
- Mensagens de sucesso ou falha, sem publicar senhas descobertas.
- Se o serviço permite autenticação anônima ou apresenta outras configurações inseguras.

## Cenário 2 — Tentativas de autenticação no DVWA

O DVWA é uma aplicação deliberadamente vulnerável. Mantenha-a na rede isolada e use uma conta criada para o exercício. Registre o nível de segurança configurado, pois ele pode alterar o comportamento observado.

**Nota técnica:** o suporte do Medusa a autenticação HTTP não garante que ele automatize qualquer formulário HTML. Um formulário como o do DVWA pode depender de parâmetros específicos, cookies de sessão, tokens anti-CSRF ou de uma forma particular de reconhecer uma resposta válida. Portanto, não presuma que um módulo HTTP genérico reproduzirá corretamente o fluxo do formulário.

Procedimento recomendado:

1. Acesse o DVWA pelo navegador do Kali, usando o endereço privado da VM.
2. Identifique o formulário e registre o nível de segurança configurado.
3. Se necessário, use um proxy de teste, como o Burp Suite Community, para observar uma única tentativa manual e entender os campos enviados e a resposta recebida.
4. Se realizar automação, limite o teste a uma conta do laboratório, a uma lista curta e a uma taxa baixa. Encerre-o assim que houver evidência suficiente.
5. Não publique requisições completas: elas podem conter cookies ou tokens de sessão. Remova esses valores das capturas e dos registros compartilhados.

No relatório, indique a ferramenta utilizada, a configuração do DVWA, a quantidade de tentativas e os critérios usados para distinguir uma autenticação válida de uma inválida. Se outra ferramenta tiver sido usada, não descreva o teste como realizado com o Medusa.

## Cenário 3 — Enumeração limitada e *password spraying* em SMB

O *password spraying* consiste em testar uma senha por vez contra um conjunto pequeno de contas. Neste laboratório, o exercício serve para observar riscos associados a senhas fracas e a importância dos controles de autenticação; não deve ser ampliado para outras máquinas ou contas fora do escopo definido.

1. Confirme que o SMB está ativo no alvo e que você tem autorização para examiná-lo.
2. Enumere usuários **somente no alvo do laboratório**. Em alguns ambientes de teste, pode-se usar `enum4linux -U 192.168.56.20`; a disponibilidade e a saída dependem das versões da ferramenta e do Samba.
3. Registre somente os nomes necessários para o exercício. Não use a enumeração para procurar contas em redes externas.
4. Prepare um arquivo temporário com dois ou três usuários confirmados no laboratório.
5. Escolha uma senha fictícia por rodada e teste-a apenas contra os usuários selecionados, com uma tarefa por vez.

Exemplo de comando para um usuário do laboratório:

`medusa -h 192.168.56.20 -u labuser -p 'Lab-Only-2026!' -M smbnt -t 1`

A disponibilidade do módulo `smbnt` e sua compatibilidade com o servidor podem variar. Consulte a ajuda local, por exemplo, com `medusa -M smbnt -q`. Se a autenticação não for compatível, registre a limitação; não aumente a taxa nem amplie o escopo para contorná-la.

**Não** teste combinações extensas de usuários e senhas. Não use uma wordlist de senhas contra uma lista grande de contas. Mantenha o exercício restrito a poucos usuários e a uma senha fictícia por rodada.

## Validação e coleta de evidências

Para cada cenário, mantenha um registro com:

| Campo | Exemplo do que anotar |
|---|---|
| Data e horário | Data e horário local do teste |
| Alvo | Nome da VM e IP privado |
| Serviço | FTP, SMB ou DVWA |
| Escopo | Conta ou pequeno conjunto de contas |
| Configuração | Versão, nível de segurança ou módulo, quando conhecido |
| Evidência | Caminho da captura ou saída sanitizada |
| Resultado | Sucesso, falha, bloqueio ou inconclusivo |
| Observações | Limitações e comportamento percebido |

As capturas de tela devem mostrar o contexto do laboratório sem expor senhas válidas, tokens, cookies, endereços públicos ou dados pessoais. Sempre que possível, prefira capturar a configuração e os resultados resumidos, e não o conteúdo de sessões autenticadas.

## Mitigações recomendadas

- **Senhas:** usar senhas únicas e longas; bloquear senhas comuns e conhecidas por vazamentos.
- **Limitação de tentativas:** aplicar atraso progressivo, bloqueio temporário ou limitação de taxa, com cuidado para evitar bloqueios abusivos de contas.
- **Autenticação multifator:** habilitar MFA onde houver suporte, especialmente para contas administrativas e acesso remoto.
- **Exposição de serviços:** desabilitar FTP e SMB quando não forem necessários; restringir o acesso por firewall e segmentação de rede.
- **Protocolos seguros:** evitar FTP sem criptografia para credenciais; preferir alternativas seguras e configuradas adequadamente.
- **Enumeração:** reduzir informações de usuários e serviços expostas a clientes não autenticados.
- **Monitoramento:** registrar falhas de autenticação, detectar padrões distribuídos e revisar alertas.
- **Contas privilegiadas:** separar contas administrativas das contas de uso diário e aplicar o menor privilégio.
- **Aplicações web:** incluir proteções contra automação indevida, validar sessões e tokens e evitar respostas que facilitem a descoberta de contas.
- **Laboratórios:** desligar as VMs vulneráveis quando não estiverem em uso e restaurar snapshots após os testes.

## Problemas comuns

- **O alvo não responde:** confirme que as duas VMs estão no mesmo adaptador Host-only e revise os endereços com `ip addr`.
- **O serviço parece fechado:** verifique a VM, a porta e o serviço antes de iniciar tentativas de autenticação.
- **O Medusa não reconhece o módulo ou a opção:** consulte `medusa -h` e a ajuda do módulo instalado. Opções podem variar entre versões.
- **O teste web não detecta o login:** verifique se o formulário usa sessão, token anti-CSRF ou campos específicos. Não assuma que autenticação HTTP básica equivale a um formulário web.
- **O SMB rejeita o teste:** confirme o módulo, a versão do servidor e o método de autenticação permitido. Registre o resultado como limitação, se necessário.

## Conclusão e reflexão

Ao finalizar, responda no relatório:

1. Qual serviço foi mais simples de testar e por quê?
2. Que diferença você observou entre autenticação de protocolo e formulário web?
3. Que controles reduziram tentativas ou dificultaram a validação?
4. Quais limitações de ferramenta ou configuração afetaram os resultados?
5. Que medidas de mitigação você priorizaria para um ambiente real?

Não publique credenciais válidas, arquivos de sessão ou instruções que indiquem acesso a sistemas de terceiros. Os resultados devem ser apresentados como evidências de um laboratório próprio e autorizado.

## Checklist antes de publicar no GitHub

- [ ] As VMs vulneráveis não estão em modo *bridge*.
- [ ] Endereços e nomes usados no README correspondem ao laboratório ou estão claramente identificados como exemplos.
- [ ] Wordlists são pequenas, fictícias e exclusivas do exercício.
- [ ] Senhas, cookies, tokens e dados pessoais foram removidos das capturas.
- [ ] Comandos e resultados estão limitados às VMs autorizadas.
- [ ] O README distingue os testes realizados dos testes apenas planejados.
- [ ] A pasta `images/` contém somente imagens necessárias e sanitizadas.
- [ ] As VMs foram desligadas ou restauradas após a atividade.

## Referências e documentação

Consulte a documentação oficial dos projetos para obter informações sobre instalação, configuração e uso. As opções e os procedimentos podem mudar entre versões; verifique a documentação correspondente às ferramentas instaladas.

- Kali Linux — documentação: <https://www.kali.org/docs/>
- Oracle VirtualBox — manual: <https://www.virtualbox.org/manual/>
- Medusa — repositório do projeto: <https://github.com/jmk-foofus/medusa>
- DVWA — repositório do projeto: <https://github.com/digininja/DVWA>

Este README organiza o procedimento do laboratório e inclui exemplos ilustrativos. Confirme as instruções na documentação oficial antes de executar os exercícios.
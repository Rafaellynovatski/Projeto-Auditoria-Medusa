# Auditoria de autenticação com Kali Linux e Medusa

> **Projeto educacional — laboratório local e autorizado.**  
> Este repositório documenta um roteiro reproduzível para estudar tentativas de autenticação, identificar riscos de senhas fracas e propor medidas de defesa.

## 1. Objetivo

Compreender como ataques de força bruta e *password spraying* exploram autenticação fraca em serviços de laboratório, utilizando Kali Linux, Medusa e aplicações intencionalmente vulneráveis. O foco é aprender a reconhecer o risco e recomendar controles preventivos.

## 2. Escopo e segurança

Os testes devem ocorrer exclusivamente entre máquinas virtuais próprias, em rede isolada do VirtualBox. Não execute os comandos contra sistemas, contas, endereços ou serviços de terceiros.

- Máquina de auditoria: Kali Linux.
- Máquina-alvo: Metasploitable 2 (FTP/SMB), quando disponível.
- Aplicação web: DVWA, em ambiente local.
- Rede: Host-only ou rede interna isolada, sem exposição à internet.
- Alvos: somente os endereços IP das VMs do laboratório.

## 3. Arquitetura do laboratório

| Componente | Função |
|---|---|
| Kali Linux | Sistema de auditoria e execução das ferramentas |
| Metasploitable 2 | Alvo intencionalmente vulnerável para serviços de rede |
| DVWA | Aplicação web vulnerável para estudo de autenticação |
| VirtualBox | Virtualização e isolamento da rede |

### Configuração de rede

1. Desligue as VMs antes de alterar a rede.
2. Nas configurações de cada VM, selecione o mesmo adaptador **Host-only** ou a mesma **Internal Network**.
3. Não use modo Bridge para este laboratório.
4. Inicie as VMs e identifique os endereços IP dentro de cada sistema.
5. Confirme que Kali alcança somente o alvo de laboratório.

Registre os endereços reais abaixo, sem publicar dados da sua rede doméstica:

- IP do Kali: `PREENCHER`
- IP do alvo: `PREENCHER`
- Tipo de rede isolada: `PREENCHER`

## 4. Ferramentas

- **Kali Linux:** distribuição voltada a testes de segurança.
- **Medusa:** ferramenta de auditoria de autenticação que testa credenciais em serviços suportados.
- **Nmap:** descoberta de hosts e identificação de serviços.
- **DVWA:** aplicação web deliberadamente vulnerável, usada para treinamento.

## 5. Preparação

No Kali, atualize a lista de pacotes e instale as ferramentas necessárias:

```bash
sudo apt update
sudo apt install -y medusa nmap
```

Verifique as versões:

```bash
medusa -h
nmap --version
```

Crie uma pasta para os registros:

```bash
mkdir -p ~/projeto-medusa/evidencias
```

## 6. Descoberta do alvo

Substitua `IP_DO_ALVO` pelo endereço da VM Metasploitable 2:

```bash
ping -c 4 IP_DO_ALVO
nmap -sV IP_DO_ALVO
```

Anote somente os serviços realmente encontrados. Não presuma que FTP ou SMB estejam ativos.

## 7. Teste controlado de FTP

Este cenário só deve ser executado se o Nmap confirmar que o FTP está ativo no alvo de laboratório. As listas deste repositório são pequenas e didáticas.

Exemplo de comando, substituindo o IP pelo endereço da VM:

```bash
medusa -h IP_DO_ALVO -U wordlists/usuarios.txt -P wordlists/senhas.txt -M ftp -t 2
```

- `-h`: host de laboratório.
- `-U`: arquivo com nomes de usuário.
- `-P`: arquivo com senhas de teste.
- `-M ftp`: módulo FTP.
- `-t 2`: limita a concorrência para reduzir carga.

Registre a saída real, ocultando senhas e qualquer dado que não deva ser publicado. Não declare que houve acesso se o resultado não confirmar autenticação.

## 8. Teste web com DVWA

Configure o DVWA localmente e mantenha o nível de segurança em **Low** somente durante o exercício didático. Use uma conta de teste criada no próprio DVWA.

Procedimento de documentação:

1. Registre a URL local do DVWA e confirme que abre no navegador do Kali.
2. Acesse a área de autenticação/brute force disponibilizada pelo DVWA.
3. Faça poucas tentativas manuais com uma conta de laboratório.
4. Observe se há mensagens diferentes para usuário inexistente e senha incorreta, atraso, bloqueio ou limitação.
5. Registre o comportamento observado e restaure uma configuração segura ao terminar.

A automação de formulários depende dos parâmetros HTTP, tokens, cookies e do módulo compatível com a versão instalada. Não copie um comando genérico sem validar esses campos na sua própria instância. Neste projeto, documente a configuração observada e não inclua cookies, tokens de sessão ou senhas reais.

## 9. Password spraying em SMB

Password spraying testa uma senha de laboratório contra diferentes usuários, em vez de testar muitas senhas em uma única conta. Isso pode reduzir a chance de disparar bloqueios por conta, mas continua sendo uma atividade de autenticação que exige autorização.

Antes de qualquer teste, confirme que SMB está ativo e que os usuários são contas fictícias criadas para o laboratório. Faça uma única rodada pequena, com uma senha de teste previamente definida, e respeite os limites de bloqueio do ambiente. Registre a ferramenta, os parâmetros efetivamente usados e a saída real. Não use listas de usuários obtidas de terceiros nem contas reais.

## 10. Resultados e evidências

Preencha esta tabela **somente depois de executar os testes**:

| Cenário | Serviço confirmado? | Teste executado? | Resultado observado |
|---|---|---|---|
| FTP | PREENCHER | PREENCHER | PREENCHER |
| DVWA | PREENCHER | PREENCHER | PREENCHER |
| SMB | PREENCHER | PREENCHER | PREENCHER |

Adicione capturas de tela próprias em `evidencias/`. Antes de publicar, oculte IPs externos, nomes pessoais, senhas, tokens, cookies e informações do computador que não sejam necessárias.

## 11. Medidas de mitigação

- Exigir senhas longas, únicas e difíceis de adivinhar.
- Bloquear ou atrasar novas tentativas após falhas repetidas, com cuidado para evitar negação de serviço.
- Aplicar MFA sempre que possível.
- Monitorar tentativas falhas, origens, horários e padrões de *password spraying*.
- Desativar serviços e contas desnecessários.
- Restringir FTP/SMB por firewall e permitir acesso somente a redes autorizadas.
- Preferir SFTP/SSH em vez de FTP sem criptografia.
- Desabilitar SMBv1 e manter sistemas atualizados.
- Usar senhas diferentes para cada serviço e armazená-las em gerenciador confiável.
- Alertar sobre tentativas distribuídas e falhas em várias contas.

## 12. Conclusão

**Modelo para completar com sua experiência real:**

Neste projeto, configurei um laboratório isolado com [VMs utilizadas]. Estudei o funcionamento de [serviços/ferramentas] e observei que [descreva o resultado que você realmente obteve]. A atividade demonstrou que senhas fracas e ausência de controles de autenticação podem facilitar acessos indevidos. Como medidas de proteção, destaco [medidas que você considera mais importantes].

O principal aprendizado foi [escreva com suas palavras o que aprendeu e o que faria diferente].

## 13. Referências

- Kali Linux: https://www.kali.org/
- Medusa: http://www.foofus.net/jmk/medusa/medusa.html
- DVWA: https://github.com/digininja/DVWA
- Nmap: https://nmap.org/book/
- GitHub Markdown: https://docs.github.com/pt/get-started/writing-on-github

## 14. Checklist de entrega

- [ ] VMs configuradas em rede isolada.
- [ ] Endereços IP do laboratório registrados.
- [ ] Serviços identificados com Nmap.
- [ ] Teste FTP executado ou limitação documentada.
- [ ] Teste DVWA realizado ou limitação documentada.
- [ ] Cenário SMB realizado ou limitação documentada.
- [ ] Resultados preenchidos com evidências reais.
- [ ] Recomendações de mitigação revisadas.
- [ ] README revisado e publicado no GitHub.

---
**Nota de integridade:** este repositório é um modelo de projeto e roteiro de laboratório. Campos `PREENCHER` devem ser substituídos pelos dados e resultados obtidos por você. Não apresente testes não executados como se fossem reais.

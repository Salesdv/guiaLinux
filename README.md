# guiaLinux - Guia de Comandos para Administração de Servidores Linux

Bem-vindo ao `guiaLinux`! Este repositório é um guia de referência rápida com comandos essenciais para quem trabalha com administração de servidores Linux. Sinta-se à vontade para contribuir!

## Sumário
## Lista de Comandos

### Gerenciamento de Arquivos e Diretórios
1.  `ls` - Lista o conteúdo de um diretório.
2.  `ls -l` - Lista o conteúdo em formato longo, mostrando permissões e detalhes.
3.  `ls -a` - Lista todos os arquivos, incluindo os ocultos (que começam com '.').
4.  `cd [diretório]` - Muda o diretório atual.
5.  `pwd` - Mostra o caminho completo do diretório atual.
6.  `mkdir [nome_diretorio]` - Cria um novo diretório.
7.  `rm [arquivo]` - Remove um arquivo. Use com cuidado.
8.  `rm -r [diretorio]` - Remove um diretório e todo o seu conteúdo.
9.  `cp [origem] [destino]` - Copia arquivos ou diretórios.
10. `mv [origem] [destino]` - Move ou renomeia arquivos e diretórios.
11. `touch [arquivo]` - Cria um arquivo vazio ou atualiza sua data de modificação.
12. `cat [arquivo]` - Exibe o conteúdo de um arquivo na tela.
13. `head [arquivo]` - Mostra as 10 primeiras linhas de um arquivo.
14. `tail [arquivo]` - Mostra as 10 últimas linhas de um arquivo.
15. `tail -f [arquivo]` - Mostra as últimas linhas de um arquivo e continua monitorando por novas adições.
16. `find [diretorio] -name [nome_arquivo]` - Procura por arquivos em um diretório.
17. `chmod [permissoes] [arquivo]` - Altera as permissões de um arquivo ou diretório.
18. `chown [usuario:grupo] [arquivo]` - Altera o dono e o grupo de um arquivo ou diretório.

### Gerenciamento de Processos
19. `ps aux` - Exibe todos os processos em execução no sistema.
20. `top` - Mostra uma visão em tempo real dos processos do sistema.
21. `kill [pid]` - Encerra um processo pelo seu ID (PID).
22. `killall [nome_processo]` - Encerra todos os processos com um nome específico.
23. `bg` - Envia um processo para ser executado em segundo plano (background).
24. `fg` - Traz um processo de segundo plano para primeiro plano (foreground).

### Gerenciamento de Sistema e Informações
25. `uname -a` - Exibe informações detalhadas sobre o kernel do Linux.
26. `df -h` - Mostra o uso do espaço em disco de forma legível.
27. `du -sh [diretorio]` - Mostra o tamanho total de um diretório.
28. `free -h` - Exibe a quantidade de memória RAM usada e livre.
29. `uptime` - Mostra há quanto tempo o sistema está ligado.
30. `history` - Lista os últimos comandos executados no terminal.
31. `sudo [comando]` - Executa um comando com privilégios de superusuário (root).
32. `su` - Troca para o usuário root.
33. `passwd` - Altera a senha do usuário atual.

### Redes
34. `ping [host]` - Testa a conectividade com um host (servidor ou site).
35. `ifconfig` ou `ip addr` - Exibe as configurações de rede das interfaces.
36. `netstat -tuln` - Mostra todas as portas de rede que estão em escuta.
37. `wget [url]` - Baixa arquivos da internet via linha de comando.
38. `curl [url]` - Ferramenta para transferir dados de ou para um servidor.
39. `ssh [usuario]@[host]` - Conecta-se a um servidor remoto via SSH.
40. `scp [origem] [destino]` - Copia arquivos de forma segura entre hosts em uma rede.

### Compactação e Descompactação
41. `tar -czvf [arquivo.tar.gz] [diretorio]` - Compacta um diretório no formato .tar.gz.
42. `tar -xzvf [arquivo.tar.gz]` - Descompacta um arquivo .tar.gz.
43. `zip [arquivo.zip] [arquivos]` - Cria um arquivo compactado no formato .zip.
44. `unzip [arquivo.zip]` - Extrai arquivos de um arquivo .zip.

### Busca e Edição de Texto
45. `grep [padrao] [arquivo]` - Procura por um padrão de texto dentro de um arquivo.
46. `sed 's/[antigo]/[novo]/g' [arquivo]` - Ferramenta de edição de fluxo para filtrar e transformar texto.
47. `awk '{print $1}' [arquivo]` - Ferramenta poderosa para processamento de texto baseado em colunas.
48. `nano [arquivo]` - Abre um editor de texto simples no terminal.
49. `vim [arquivo]` ou `vi [arquivo]` - Abre o editor de texto Vim/Vi.

### Gerenciamento de Pacotes (Exemplos Debian/Ubuntu)
50. `apt-get update` - Atualiza a lista de pacotes disponíveis.
51. `apt-get upgrade` - Atualiza todos os pacotes instalados.
52. `apt-get install [pacote]` - Instala um novo pacote.
53. `apt-get remove [pacote]` - Remove um pacote.- [guiaLinux - Guia de Comandos para Administração de Servidores Linux](#guialinux---guia-de-comandos-para-administração-de-servidores-linux)
  - [Sumário](#sumário)
  - [Lista de Comandos](#lista-de-comandos)
    - [Gerenciamento de Arquivos e Diretórios](#gerenciamento-de-arquivos-e-diretórios)
    - [Gerenciamento de Processos](#gerenciamento-de-processos)
    - [Gerenciamento de Sistema e Informações](#gerenciamento-de-sistema-e-informações)
    - [Redes](#redes)
    - [Compactação e Descompactação](#compactação-e-descompactação)
    - [Busca e Edição de Texto](#busca-e-edição-de-texto)
    - [Gerenciamento de Pacotes (Exemplos Debian/Ubuntu)](#gerenciamento-de-pacotes-exemplos-debianubuntu)

Projeto: Simulação de Ataques de Senhas com Medusa e Kali Linux

1. Sobre o desafio

O objetivo deste desafio é aprender como funcionam as tentativas de descoberta de senhas, conhecidas como ataques de força bruta.

A atividade utiliza o Kali Linux e a ferramenta Medusa para fazer testes em um ambiente de laboratório, criado especialmente para esse aprendizado.

2. O que será utilizado

Para realizar o projeto, serão utilizados:

- Kali Linux: sistema usado para realizar os testes.
- Medusa: ferramenta que ajuda a testar combinações de usuários e senhas.
- Metasploitable 2: máquina criada para estudos de segurança.
- DVWA: aplicação de testes que permite estudar falhas de segurança em páginas da internet.
- VirtualBox: programa que permite executar máquinas virtuais no computador.

3. Preparação do ambiente

Primeiro, é necessário instalar o VirtualBox e preparar duas máquinas virtuais: uma com Kali Linux e outra com Metasploitable 2.

Essas máquinas devem funcionar em uma rede de laboratório, sem colocar outros computadores ou sistemas em risco.

Depois, é necessário verificar se as duas máquinas conseguem se comunicar.

4. Conhecendo os serviços

Com o ambiente preparado, a próxima etapa é observar quais serviços estão disponíveis nas máquinas de teste.

Essa etapa ajuda a entender quais portas e serviços estão funcionando e quais deles poderão ser utilizados nas atividades.

5. Teste com FTP

O primeiro cenário envolve o serviço FTP, utilizado para transferência de arquivos.

A proposta é observar como uma senha fraca pode facilitar o acesso indevido e entender a importância de utilizar senhas mais seguras.

6. Teste em uma página Web

O segundo cenário utiliza o DVWA, uma página criada para estudos de segurança.

A atividade permite entender como funcionam as tentativas repetidas de acesso em um formulário de login e por que é importante proteger essas páginas.

7. Teste com SMB

O terceiro cenário envolve o compartilhamento de arquivos em uma rede.

A proposta é compreender como usuários e senhas podem ser testados e por que é importante controlar os acessos aos computadores e arquivos.

8. Ferramentas estudadas

Durante o projeto, também podem ser observadas outras ferramentas utilizadas em estudos de segurança:

- Nmap: ajuda a identificar serviços disponíveis na rede.
- Hydra: ferramenta utilizada em testes de senhas.
- John the Ripper: ajuda a estudar a segurança das senhas.
- SMBClient: permite interagir com compartilhamentos de arquivos.
- Medusa: ferramenta principal deste desafio.

9. Como evitar esse tipo de problema

Depois de compreender os testes, é importante conhecer algumas formas de proteção:

- Criar senhas fortes e difíceis de adivinhar.
- Evitar utilizar a mesma senha em vários serviços.
- Limitar as tentativas de acesso.
- Bloquear temporariamente acessos suspeitos.
- Acompanhar os registros de tentativas de login.
- Manter os sistemas atualizados.
- Liberar o acesso somente para pessoas autorizadas.

10. Registro do projeto

Durante a atividade, devem ser registrados os passos realizados, as ferramentas utilizadas e os resultados observados.

Também podem ser adicionadas imagens das telas para mostrar a preparação do ambiente e os testes realizados.

11. Organização dos arquivos

O projeto poderá ser organizado da seguinte maneira:

desafio-medusa/
│
├── README.md
├── imagens/
├── arquivos-de-teste/
└── documentacao/

O arquivo README.md apresentará o projeto e explicará o que foi realizado.

12. Entrega

Para concluir o desafio, será necessário criar um repositório público no GitHub, organizar os arquivos e registrar as atividades realizadas.

Depois, basta enviar o endereço do repositório na plataforma da DIO, conforme as orientações do desafio.

13. Considerações finais

Este desafio permite compreender, na prática, como funcionam as tentativas de descoberta de senhas e quais riscos elas podem representar.

Mais do que conhecer uma ferramenta, a atividade ajuda a perceber a importância de proteger contas, computadores, redes e informações pessoais.

Todos os testes devem ser realizados somente em máquinas próprias ou em ambientes preparados para esse tipo de estudo.

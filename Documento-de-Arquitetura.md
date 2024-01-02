# 1. Introdução

## 1.1 Finalidade
Este documento possui como finalidade a elucidação das questões relacionadas à implementação arquitetural do projeto controle de chaves, desenvolvido na disciplina Análise e Projeto de sistemas, que possui como cliente principal a diretoria da escola IFPI Campus Angical.
## 1.2 Escopo

Este artefato documenta assuntos relacionados a visões de casos de uso e de lógica do projeto.

# 2. Visão dos Casos de Uso

![image](https://github.com/yvnxavi/aps/assets/144709505/2cbb1246-636b-4094-921a-c02da551def1)

# 2.1 Atores dos Casos de Uso
| Ator | Descrição |
| ---------- | ----------
| Aluno | O aluno irá registrar com quem as chaves estão|
| Professor | O professor pode consultar dados dos alunos e gerar notificação|
| Vigilante | O vigilante pode registrar a posse das chaves|
| Coordenador | O coordenador cede a autorização das chaves juntamente com o cadastro de novas chaves |

# 2.2 Descrições de Casos de Uso
| Casos de Uso | Descrição |
| ---------- | ----------
| UC01 - Registrar notificação | Registrar notificação para aluno.|
| UC02 - Fazer login | Acessar funcionalidades do sistema. |
| UC03 - Visualizar autorização | Visualizar autorização do usuário. |
| UC04 - Visualizar devolução | Visualizar devolução do usuário. |
| UC05 - Visualizar planilha | visualizar a planilha onde está a mostra as últimas reservas das chaves. |

# 3. Visão Lógica
## 3.1 Classes
![image](https://github.com/yvnxavi/aps/assets/146754743/00afc5fb-b0fd-48d1-8bcd-19ae670eb042)

# 3.2 Colaboração entre classes
* O objetivo deste tópico é apresentar as principais colaborações entre as classes para executar suas funções dentro do sistema.
## 3.2.1 Cartão CRC
![image](https://github.com/yvnxavi/aps/assets/146754743/2c7012c8-55ef-487b-8b6f-8456c10ebc09)

## 3.2.2 Lógica das Responsabilidades
### **Classe:** Posse
### **Responsabilidade:** cadastrar() - Cadastrar a posse de uma chave para um usuário.

* Criar um objeto usuário com os dados repassados.
* Criar um objeto chave com os dados repassados.
* Verificar se o usuário existe
* Verificar se a chave existe
* Verificar se a chave está disponível
* Verificar autorização do usuário para posse da chave
### **Responsabilidade:** emAberto() - Listar as chaves não devolvidas.

* Verificar as posses sem data de devolução
* Criar uma lista de posses em abertos
* Exibir os dados dos usuários e das chaves da lista de posses em abertos


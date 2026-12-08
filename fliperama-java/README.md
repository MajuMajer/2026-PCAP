# Fliperama em Java (MeuApp v5.0)

## O que e
O programa é a ultima versão já feita em outros três (Puthon, C  e C++) agora por ultimo em Java, rodando do mesmo jeito que os outros só que com alguns complementos

## Como compilar e rodar 
javac Fliperama.java = Copilar 
java Fliperama = rodar

# Arquivos 
- Fliperama.java: é onde tudo está acontecendo, os jogadores, comandos e o que você pede
- jogadores.cvs: é onde fica os jogadores que foram listados e os apelidos

## C++ X Java: o que mudou
| O que | No fliperama.cpp(linha) | No fliperama.java (linha) |
| --- | ---- | --- |
| guardas um jogador(novo) (1.29)| apelido.push_back(novo) (1.121) |
| comparar apelidos | == (1.54) | .equals(...) (1.64) |
| a funcao que cadastra | void cadastrar(...&apelidos,...) (1.48) | static void cadastrar(ArrayList<Jogadores> jogadores) (1.107) |

## O que o Java decidiu por mim
O throws IOException pra mostrar o erro e ajudar na saida de dados e correção de arquivos

## Autoavaliacao
| Criterio | Conceito que espero | Onde se prova (arquivo e linha ) |
| --- | --- |--- |
| 1. Estrutura, compilada em Git | C | linha 68 mostra toda a estrutura
| 2. Cadastro : fichas e lista| B | linha 107 roda do jeito que tem que roda cadastrando os jogadores
| 3. Jogos e partidas | C | linha 229 ate linha 235 tambem roda direito  
| 4. Persistencia | C | linha 25 salva os dados
| 5. Documentos e comparacao | C | linha 140 pro adivinhe diferenciar jogadores de jogador 
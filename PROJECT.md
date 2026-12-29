# PRD: Jogo do Desenho

| | |
|---|---|
| **Status** | Versão 1 pronta; próximos passos em aberto |
| **Atualizado em** | 29/12/2026 |
| **Plataforma** | Navegador (celular, tablet e computador) |

## 1. Resumo

O Jogo do Desenho é uma página web que conduz partidas de desenhar e adivinhar entre dois times. Ela sorteia as palavras, marca o tempo e guarda o placar. O desenho é feito fora da tela, numa lousa ou papel de verdade.

## 2. Problema

Para jogar em grupo, alguém precisa inventar ou sortear palavras, controlar o relógio e anotar os pontos. Isso interrompe a brincadeira, repete palavras e gera discussão sobre o tempo. Jogos de tabuleiro resolvem parte disso, mas dependem de ter a caixa por perto e têm um número fixo de cartas.

## 3. Objetivos

1. Começar uma rodada com um toque, sem cadastro nem instalação.
2. Oferecer palavras que qualquer pessoa consiga desenhar, mesmo sem saber desenhar.
3. Mostrar as palavras de forma clara para quem desenha, no monitor ou no celular na mão.
4. Não repetir palavras até que todas tenham saído.

### Fora do escopo

- Desenhar na tela.
- Jogar a distância ou com mais de um aparelho conectado.
- Contas de usuário, ranking ou histórico de partidas.
- Anúncios, pagamentos ou coleta de dados.

## 4. Público

Grupos de amigos, famílias e turmas que jogam no mesmo ambiente. Só quem desenha vê a tela; os demais olham para a lousa e ouvem os avisos sonoros. *(Hipótese: o público ainda não foi validado com pesquisa.)*

## 5. Como se joga

**Posição da tela:** só quem desenha pode ver as palavras. O monitor fica virado para essa pessoa, ou ela segura o celular na mão.

1. Os times escrevem seus nomes no placar.
2. Quem vai desenhar toca em **Começar**. Aparecem três palavras com suas categorias, e o relógio parte de 1:30.
3. O jogador desenha as três palavras na lousa, e o time tenta adivinhar.
4. Nos 10 segundos finais, o relógio fica vermelho e soam bipes, mais agudos nos 3 últimos.
5. A rodada termina quando o tempo acaba ou quando alguém toca em **Parar o tempo**, por exemplo, depois de acertar as três.
6. Cada palavra acertada vale 1 ponto, então uma rodada rende de 0 a 3 pontos. Eles são marcados à mão com os botões + e −.
7. **Próxima rodada** volta à tela inicial.

**Fim da partida:** os jogadores decidem até quando jogar. O jogo não impõe pontuação final nem número de rodadas.

## 6. Requisitos funcionais

Todos os itens abaixo já estão implementados.

### Rodada

| ID | Requisito |
|---|---|
| RF01 | Sortear 3 palavras por rodada, de categorias diferentes enquanto houver categorias disponíveis. |
| RF02 | Não repetir palavras até o fim da lista, mesmo depois de fechar a página. Ao acabar, recomeçar. |
| RF03 | Mostrar em cada cartão a categoria, em letra menor, e a palavra em destaque. |
| RF04 | Contar 90 segundos de forma regressiva, sem acumular atraso. |
| RF05 | Dar alerta visual e sonoro nos 10 segundos finais e um som longo no zero. |
| RF06 | Permitir encerrar a rodada antes do tempo. |
| RF07 | Ignorar toque duplo ao parar, para não sair da rodada sem querer (600 ms). |
| RF08 | Manter a tela acesa durante a rodada, nos navegadores que permitem. |

### Placar e opções

| ID | Requisito |
|---|---|
| RF09 | Mostrar o placar dos dois times em todas as telas. |
| RF10 | Somar e tirar pontos de 1 em 1, sem ficar abaixo de zero. |
| RF11 | Permitir editar o nome dos times (até 16 caracteres). Nome vazio volta ao padrão. |
| RF12 | Zerar o placar só com um segundo toque em até 3 segundos. |
| RF13 | Ligar e desligar o som. |
| RF14 | Guardar nomes, pontos, som e palavras usadas no navegador. |

## 7. Conteúdo

São **574 palavras em 19 categorias**:

| Categoria | Qtd. | Categoria | Qtd. |
|---|---:|---|---:|
| Personagens | 70 | Profissões | 30 |
| Países | 55 | Transportes | 30 |
| Filmes | 38 | Ações | 30 |
| Objetos | 36 | Logos | 29 |
| Frutas | 30 | Corpo humano | 22 |
| Esportes | 30 | Folclore e terror | 20 |
| Comidas | 30 | Times internacionais | 17 |
| Animais | 30 | Espaço | 17 |
| Lugares | 30 | Festas e datas | 16 |
| | | Times brasileiros | 14 |

**Critérios para incluir uma palavra**

- Pode ser representada com traços simples, por quem não sabe desenhar.
- É conhecida pela maioria dos brasileiros.
- Não aparece em outra categoria.
- Tem até cerca de 25 caracteres, para caber no cartão.

## 8. Requisitos não funcionais

| ID | Requisito |
|---|---|
| RNF01 | **Simplicidade:** HTML, CSS e JavaScript puros, sem bibliotecas nem etapa de build. |
| RNF02 | **Organização:** estilos só no `style.css`; o JavaScript fica no `index.html` enquanto continuar simples. |
| RNF03 | **Telas:** funcionar de 320 px de largura até telas de computador, em pé ou deitado, sem cortar palavras. |
| RNF04 | **Acessibilidade:** botões com pelo menos 44 px de altura, rótulos para leitores de tela, foco visível e respeito à preferência por menos movimento. |
| RNF05 | **Privacidade:** nenhum dado do jogo sai do aparelho. A única chamada externa é às fontes do Google. |
| RNF06 | **Tolerância a falhas:** sem armazenamento, som ou bloqueio de tela, o jogo continua funcionando. |

### Arquivos

| Arquivo | Conteúdo |
|---|---|
| `index.html` | Estrutura, lista de palavras e lógica |
| `style.css` | Todo o visual |
| `favicon.svg` | Ícone da aba |

## 9. Como saber se deu certo

O jogo não coleta dados, então a avaliação é feita observando partidas reais. Metas propostas:

- Um grupo novo começa a primeira rodada em menos de 30 segundos, sem explicação.
- No máximo 1 em cada 10 palavras é descartada por ser difícil ou desconhecida.
- Quem desenha lê as três palavras sem esforço, da lousa para o monitor ou com o celular na mão.
- Nenhuma partida é interrompida por falha do jogo.

## 10. Riscos

| Risco | Como reduzir |
|---|---|
| Palavras difíceis de desenhar, como alguns países e planetas, travam a rodada. | Anotar as que travam nas partidas e retirá-las da lista. |
| Categorias pequenas acabam antes, porque o sorteio escolhe primeiro a categoria. | Ampliar as menores ou sortear pelo total de palavras. |
| Quem adivinha enxerga a tela sem querer. | Virar o monitor para quem desenha ou manter o celular na mão. |
| O texto da categoria fica pequeno em telas baixas. | Testar da posição de quem desenha e aumentar no `style.css`. |
| Nomes de marcas, filmes, times e personagens podem exigir cuidado em uso comercial. | Buscar orientação jurídica antes de vender ou monetizar. |
| Sem internet, a fonte muda para uma padrão do sistema. | Guardar as fontes junto com o projeto. |

## 11. Próximos passos sugeridos

Nada nesta lista foi aprovado ainda.

| Prioridade | Melhoria | Por quê |
|---|---|---|
| Alta | Testar som e tela acesa em celulares Android e iPhone | Só foi testado em navegador de computador |
| Alta | Trocar uma palavra durante a rodada | Evita perder a rodada por uma palavra desconhecida |
| Média | Escolher quais categorias entram no sorteio | Adapta o jogo a crianças ou a quem não gosta de futebol |
| Média | Escolher a duração da rodada | Hoje exige mudar o código |
| Média | Instalar no celular e jogar sem internet | Facilita o uso em qualquer lugar |
| Baixa | Níveis de dificuldade | Equilibra times com idades diferentes |
| Baixa | Adicionar palavras pela tela | Permite temas próprios, sem mexer no código |

## 12. Pergunta em aberto

- **Onde o jogo será publicado?** Uso pessoal, link aberto ou loja de aplicativos? A resposta muda a prioridade da instalação no celular e do cuidado com nomes de marcas.

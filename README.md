# Minha dieta

Interface pessoal para registrar alimentacao, suplementacoes e hidratacao.
Responsiva para computador e iPhone, sem dependencias externas.

## Interface e acessibilidade

Navegacao por Seu dia, Analise e Meu perfil, com indicacao da aba ativa
para leitores de tela. O primeiro link permite ir direto ao conteudo pelo teclado.
O resumo mostra o progresso das refeicoes em uma barra com contagem textual,
sem exibir progresso quando nao ha refeicoes cadastradas.
Tipografia, contraste e espacamento priorizam a leitura dos registros;
no celular, a navegacao permanece na parte inferior da tela.
No celular, escolha o dia em um campo de data grande ou use Dia anterior,
Proximo dia e Hoje. A grade semanal e o calendario mensal ficam apenas no computador.
Verde-petroleo destaca navegacao e resumo; azul identifica hidratacao,
e um fundo quente separa as observacoes do dia. Os estados tambem usam
rotulos de texto, sem depender apenas de cores.
Uma ilustracao vetorial original de alimentos e agua fica embutida no HTML,
sem imagens externas ou requisicoes de rede para carregar a arte.

## Acesso

https://alexandregsjunior.github.io/diet_control/

No iPhone, abra no Safari e use Compartilhar > Adicionar a Tela de Inicio.
Depois, entre no Perfil para cadastrar ou importar seu plano JSON.

## Dados e privacidade

- O repositorio contem somente a interface, sem dietas ou prescricoes pessoais.
- Os registros ficam no navegador, em `localStorage`; nao sao enviados ao GitHub.
- Nao ha login, sincronizacao entre aparelhos, notificacoes ou garantia de uso offline.
- Safari e o atalho da Tela de Inicio podem usar armazenamentos separados.
- Exporte backups regularmente, especialmente antes de limpar dados ou mudar de endereco.
- Nunca publique planos, backups ou PDFs pessoais neste repositorio.
- `.gitignore` permite apenas os quatro arquivos publicos deste projeto.

## Importacao

O Perfil aceita JSON de plano (`format: dieta-plan`, `version: 1`) ou backup
completo (`format: dieta-desktop-backup`, `version: 1`).
O limite de arquivo e 10 MB.

Importar um plano valida sua vigencia e preserva os registros existentes.
Restaurar um backup substitui os dados locais somente apos confirmacao.
Backups do aplicativo anterior `minha-dieta` nao sao compativeis.

## Publicacao

GitHub Pages deve servir a raiz da branch `main`.
Esta versao publica nao substitui acompanhamento profissional.

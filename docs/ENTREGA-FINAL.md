# FinStart · Preparação da entrega final

## Conferências de 1º de dezembro de 2026

| Verificação | Resultado |
| --- | --- |
| Site e API publicados | A página inicial, o proxy da Vercel e a API direta do Render responderam HTTP 200. O endpoint de saúde confirmou conexão com o MySQL. |
| Interface publicada | Oito telas examinadas no Edge em 360, 390, 768 e 1440 px, sem rolagem horizontal. O link de salto funcionou via teclado e o teste foi executado com preferência por movimento reduzido. |
| Fluxo público | Renda de R$ 3.000 gerou reserva de R$ 600. O aporte foi transferido para Juros e a projeção de R$ 7.401,34 foi encaminhada a Metas com prazo de 12 meses. A API retornou 15 conteúdos e exigiu autenticação para metas e dados da conta. |
| Alternativa local | Servidor iniciado com SQLite isolado. A página inicial, o endpoint de saúde e os 15 conteúdos responderam. |
| Persistência e transações | A suíte local cobriu cadastro, autenticação, isolamento, criação e edição, logout e novo login. O teste dedicado do MySQL 8.0.45 também passou, incluindo nove relacionamentos, persistência e rollback. A validação anterior do fluxo autenticado publicado está no [registro da 4ª entrega](evidencias/entrega-4/validacao-autenticada-producao.json). |
| Backup e restauração | Foi gerado um dump do esquema atual em MySQL isolado, com dados de teste. Após importar o dump em um banco vazio, foram conferidas as 12 tabelas. Os checksums de cada tabela coincidiram entre origem e destino. O dump foi mantido fora do pacote público. |

## Antes da apresentação

- Abrir o [endpoint de saúde](https://finstart-publicacao.vercel.app/api/saude) com 15 minutos de antecedência e aguardar a confirmação de banco conectado. Se o Render ou o banco estiverem indisponíveis, usar a execução local e uma conta fictícia preparados antes da aula.
- Repetir em um celular físico o fluxo do orçamento até o painel. Criar a meta, editar o valor, registrar progresso, sair e entrar novamente. Anotar aparelho, navegador e resultado.
- Fazer uma rodada manual com Narrador, NVDA, VoiceOver ou TalkBack. Conferir a ordem de leitura, os nomes dos controles, o anúncio dos resultados e a navegação até o painel. Registrar qualquer barreira.
- Confirmar com o responsável pela Aiven a frequência do backup e a restauração de um dump privado do banco hospedado em um destino isolado. A restauração feita nesta rodada cobriu o esquema atual em MySQL local.
- Conferir com a equipe as fichas e os documentos de extensão. Para a demonstração, usar o [roteiro do professor](ROTEIRO-PROFESSOR.md).

## Decisões para explicar durante a demonstração

- **Orçamento 50/30/20 → juros → meta.** A reserva calculada vira aporte mensal. O resultado da projeção pode preencher valor e prazo da meta, evitando que a pessoa redigite os mesmos dados.
- **HTML, CSS e JavaScript com API Express.** O navegador cuida da interação. O servidor valida os dados, controla quem pode acessar cada registro e recebe em centavos os valores monetários.
- **MySQL relacional.** Chaves estrangeiras vinculam histórico e progresso às contas e metas. Transações agrupam as operações que precisam ser gravadas juntas.
- **Código por e-mail, cookie HttpOnly e sessão revogável.** O código comprova acesso ao e-mail, o cookie mantém a sessão fora do alcance do JavaScript da página e o servidor consegue encerrar a sessão na saída ou na troca de senha.

Etapa 1 · O modelo no Word

Escolha um documento que você escreve várias vezes, mudando só alguns dados: ofício, memorando, despacho, certidão, convocação, aviso de férias, notificação a fornecedor. Depois, transforme esse texto num modelo com lacunas.

Copie para um arquivo novo do Word o texto padrão do documento.
Troque cada dado que muda de um documento para outro por uma lacuna: o nome entre chaves duplas, como {{ interessado }}.
Use pelo menos 4 lacunas.
Salve como meu_modelo.docx.

Regras para o nome de cada lacuna:

só letras minúsculas, sem acento e sem espaço: data_prazo, e não Data do Prazo;
use _ para separar palavras;
escreva a lacuna inteira de uma vez, sem mudar fonte, cor ou negrito no meio dela. O Word às vezes parte o texto por dentro, e a lacuna deixa de ser reconhecida.

Exemplo, uma notificação a fornecedor:

Palmas, {{ data }}.

À empresa {{ fornecedor }},

Comunicamos que o prazo de entrega referente ao Processo SEI nº {{ numero_processo }} venceu em {{ data_prazo }}. Solicitamos manifestação em até 5 dias úteis.

Guarde a lista dos nomes das lacunas. Ela vai virar o cabeçalho da planilha na próxima etapa.

Etapa 2 · A planilha

Cada linha da planilha vira um documento. Cada coluna preenche a lacuna que tem o mesmo nome.

Na primeira linha, escreva os nomes das lacunas exatamente como estão no modelo: mesmas letras, sem as chaves.
Preencha de 8 a 12 linhas com dados fictícios.
Tenha uma coluna que identifica cada linha sem repetir, como o número do processo. É ela que dá nome aos arquivos gerados.
Tenha uma coluna de categoria, com pelo menos dois valores diferentes, como setor ou situacao. Ela será usada na etapa 4. Pode ser uma coluna a mais, que não aparece no modelo.
Deixe uma linha "suja" de propósito: um nome com espaço sobrando no começo, ou todo em minúsculas. Anote qual é.
Salve como minha_planilha.xlsx.

Dica para datas e valores: formate essas colunas como Texto antes de digitar, e escreva do jeito que devem sair no documento, como 28/09/2026 e R$ 15.400,00. Se ficarem como data ou número do Excel, podem sair no documento como 2026-09-28 00:00:00 ou 15400.0.

Exemplo, para o modelo da etapa 1:

numero_processo

	

fornecedor

	

data_prazo

	

data

	

setor




26.0.000001234-5

	

Papelaria Boa Vista Ltda.

	

28/09/2026

	

15/10/2026

	

Compras




26.0.000001240-1

	

gráfica rio azul

	

02/10/2026

	

15/10/2026

	

Contratos




26.0.000001251-7

	

Limpa Bem Serviços S.A.

	

05/10/2026

	

15/10/2026

	

Contratos

Na segunda linha, o nome em minúsculas e com espaços sobrando é a linha suja.

Etapa 3 · Gerar no Colab

Você só altera três textos entre aspas. O resto do caderno fica como está.

Abra o caderno do trabalho final e use Arquivo → Salvar uma cópia no Drive. Trabalhe na sua cópia.
No menu da esquerda, clique no ícone de pasta e depois em Fazer upload. Envie meu_modelo.docx e minha_planilha.xlsx.
Na célula "Seus arquivos", ajuste os três textos entre aspas:
ARQUIVO_PLANILHA = "minha_planilha.xlsx";
ARQUIVO_MODELO = "meu_modelo.docx";
COLUNA_NOME = "numero_processo": o nome da sua coluna que identifica cada linha.
Execute as células de cima para baixo, com o botão ▶ de cada uma, ou use Ambiente de execução → Executar tudo.
Na última célula, baixe o arquivo saida.zip, com todos os documentos gerados.

O Colab amanhece limpo: se você fechar o caderno ou ficar muito tempo parado, os arquivos enviados e gerados somem. Baixe o saida.zip antes de sair. Se sumirem, envie os arquivos de novo e execute tudo outra vez.

Se aparecer um erro, leia a última linha da mensagem em vermelho:

Última linha diz

	

O que costuma ser

	

O que fazer




FileNotFoundError

	

O arquivo não foi enviado, ou o nome entre aspas está diferente

	

Confira o nome do arquivo na pasta, letra por letra




KeyError: 'nome'

	

COLUNA_NOME não bate com nenhuma coluna da planilha

	

Copie o nome do cabeçalho da planilha




Não deu erro, mas uma lacuna saiu em branco

	

O nome da coluna é diferente do nome da lacuna

	

Compare a lacuna do modelo com o cabeçalho

Se travar por mais de 15 minutos, peça ajuda no fórum do AVA, com uma captura da tela. Não gaste o tempo da conferência tentando sozinho.

Etapa 4 · Conferir

Rodar sem erro não é estar certo. Faça as três conferências abaixo e anote os resultados: eles vão para o relatório.

A. A contagem. O caderno mostra quantas linhas a planilha tem e quantos arquivos estão na pasta saida. Os dois números precisam ser iguais. Se não forem, descubra o motivo antes de seguir. Uma pista: dois processos com o mesmo número geram arquivos com o mesmo nome, e um apaga o outro.

B. Três documentos, campo por campo. Abra 3 documentos gerados, e um deles tem de ser o da linha suja. Compare cada lacuna preenchida com a planilha e anote numa tabela como esta:

Documento

	

Lacuna

	

Na planilha

	

No documento

	

Confere?




26.0.000001240-1

	

fornecedor

	

" gráfica rio azul"

	

" gráfica rio azul"

	

Sim, mas saiu sujo

O caderno não limpa os dados: o que entra sujo sai sujo. Se a linha suja saiu suja, isso é um achado da conferência, e não um erro seu. Registre e diga no relatório como evitaria.

C. O código da IA. Peça a uma IA um filtro sobre a sua coluna de categoria. Copie o pedido abaixo, trocando o que está entre colchetes:

Tenho uma tabela do pandas chamada df, com uma coluna chamada "[setor]". Escreva uma única linha de Python que guarde em uma variável chamada selecionados só as linhas em que essa coluna vale "[Contratos]". Responda só com a linha de código.

Cole a resposta da IA na célula "Pedido à IA" do caderno, no lugar indicado, e execute. O caderno gera só os documentos selecionados e mostra quantos saíram.
Conte sem o código quantas linhas deveriam sair. Use o filtro do Excel ou conte à mão.
Aprove se os números baterem. Reprove se não baterem, ou se der erro. Nos dois casos, anote a linha da IA, o número que ela deu e o número que você contou.

Reprovar a IA, com números, vale tanto quanto aprovar. O que não vale é aprovar sem contar.

Etapa 5 · O relatório

Escreva no máximo uma página e responda a quatro perguntas, uma por parágrafo:

O documento. Qual documento você escolheu, quantas vezes por mês você o escreve e quanto tempo cada um leva hoje?
A conferência. Os números da contagem bateram? O que os três documentos mostraram, e o que aconteceu com a linha suja? Cole a tabela da conferência B.
A IA. Qual linha a IA escreveu, quantos documentos ela gerou, quantos você contou e qual foi o seu veredito?
Os limites. Em que situação este gerador não deveria ser usado sem uma revisão humana documento por documento? Dê um exemplo da sua unidade.

Salve como relatorio.pdf ou relatorio.docx.

O que entregar

Envie no AVA, na atividade "Trabalho final", estes quatro arquivos:

meu_modelo.docx: o modelo com as lacunas;
minha_planilha.xlsx: a planilha com os dados fictícios;
saida.zip: os documentos gerados, baixados do caderno;
relatorio.pdf ou relatorio.docx: o relatório da etapa 5.

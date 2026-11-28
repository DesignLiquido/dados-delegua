# dados-delegua

Análise de dados em português (séries, tabelas e séries temporais, inspirada no Pandas), escrito em Delégua e distribuído como pacote da [Pacoteca](https://github.com/DesignLiquido/pacoteca-api) (`dados`).

Por ser escrito só em Delégua, o mesmo código serve ao `deldel` (o interpretador de Delégua escrito em Delégua, do [delegua-delegua](https://github.com/DesignLiquido/delegua-delegua)) e às demais realizações. A interface segue a do pacote npm [`@designliquido/delegua-dados`](https://github.com/DesignLiquido/delegua-dados): as classes e funções que o módulo de Delégua dele expõe.

Depende do pacote [`csv`](https://github.com/DesignLiquido/csv-delegua), como o delegua-dados depende do delegua-csv.

## Uso

```delegua
importar tudo como dados de "dados"

var tabela = dados.RecorteDados({
    "nome": ["Ana", "Beto", "Caio"],
    "idade": [25, 30, 35]
})
escreva(tabela.forma)                                    // [3, 2]
escreva(tabela.selecionarColuna("idade").paraVetor())    // [25, 30, 35]
escreva(tabela.descrever().paraTexto())

var vendas = dados.analisarCSV("dia,valor\n2024-01-01,10\n2024-01-15,20\n2024-02-01,5")
var datas = dados.IndiceTemporal(vendas.selecionarColuna("dia").paraVetor())
var mensal = dados.reamostrar(vendas, datas, "M", "degradar", "soma")
escreva(mensal["indice"].inspecionar())                          // ['2024-01-01', '2024-02-01']
escreva(mensal["dados"].selecionarColuna("valor").paraVetor())   // [30, 5]
```

## Classes

As propriedades calculadas do delegua-dados (getters do TypeScript) são campos aqui.

| Classe | Campos | Métodos |
|---|---|---|
| `Indice(dados, opcoes?)` (opções `nome`, `tipoDado`) | `tamanho`, `forma`, `dados`, `nome`, `tipoDado` | `obter(rotulo)` (posição ou -1), `contem`, `unico`, `duplicadas`, `get(posicao)`, `paraVetor`, `paraTexto`, `copia` |
| `Serie(dados, opcoes?)` (opções `indice`, `nome`, `tipoDado`) | `dados`, `indice`, `nome`, `tipoDado`, `tamanho`, `forma` | `cabeca(n = 5)`, `cauda(n = 5)`, `unico`, `contagemValores`, `temNulo`, `naoTemNulo`, `removerNulo`, `preencherNulo(valor)`, `ordenarValores(crescente = verdadeiro)`, `ordenarIndice(crescente)`, `get(posicao)`, `obterPorRotulo(rotulo)`, `aplicar(funcao(valor, rotulo))`, `filtrar(mascara)`, `copia`, `paraVetor`, `paraTexto` |
| `RecorteDados(dados, opcoes?)`: dicionário de colunas, vetor de dicionários ou outro `RecorteDados` (opção `indice`) | `indice`, `colunas` (Indice), `forma`, `nomeColunas` | `cabeca`, `cauda`, `info`, `descrever`, `selecionarColuna`, `selecionarColunas`, `adicionarColuna(nome, valores)` (altera e devolve a própria tabela), `remover(colunas)`, `renomear(mapeamento)`, `removerNulo`, `preencherNulo`, `removerDuplicatas(subconjunto?)`, `filtrar(mascara)`, `copia`, `obterPosicao(linha, coluna)`, `obterRotulo(rotuloLinha, coluna)`, `aplicar(funcao(serie))`, `paraVetorObjetos`, `paraTexto` |
| `IndiceTemporal(datas, opcoes?)`: `Data`, textos ISO 8601 ou milissegundos (opções `timezone`, `formato`) | `ano`, `mes`, `dia`, `diasemana`, `hora`, `minuto`, `segundo`, `timestamp`, `formato_str`, `comprimento`, `dados` | `obter`, `filtrar(predicado(data, posicao))`, `mapear`, `entre(inicio, fim)`, `minima`, `maxima`, `estaOrdenado`, `ordenar`, `diferencas` (ms), `diferencaDias`, `paraTexto` (e `toString`), `inspecionar` |
| `Reamostrador(dados, indiceTemporal, frequencia)` | | `degradar(agregacao, colunas?)` (`media`, `soma`, `minimo`, `maximo`, `contar`, `primeiro`, `ultimo`), `enriquecer(metodo = "ffill")` (`ffill`, `bfill`, `interpolacao`); ambos devolvem `{ "indice": IndiceTemporal, "dados": RecorteDados }` |
| `Data(milissegundos)` | `milissegundos`, `ano`, `mes` (1-12), `dia`, `hora`, `minuto`, `segundo`, `milissegundo`, `diaSemana` (0 = domingo) | os do `Date` do JavaScript: `getTime`, `toISOString`, `getFullYear`, `getMonth` (0-11), `getDate`, `getDay`, `getHours`, `getMinutes`, `getSeconds`, `getMilliseconds`; e `paraTexto` |

## Funções

| Função | Descrição |
|---|---|
| `lerCSV(caminho, opcoes?)` | Lê um arquivo CSV como `RecorteDados`. Opções: `delimitador` (`,`), `temCabecalho` (`verdadeiro`; sem cabeçalho, as colunas são `coluna_0`, `coluna_1`...), `temInicio` (linhas a pular), `colunas` (só essas). Valores que são números viram números, como `Number()` do JavaScript (`0x1F`, `1e3`, `.5`; campo vazio vira 0). |
| `escreverCSV(df, caminho, opcoes?)` | Grava um `RecorteDados` em CSV. Opções: `delimitador`, `indice` (inclui a coluna `indice`). |
| `analisarCSV(texto, opcoes?)`, `paraCSV(df, opcoes?)` | O mesmo, com textos em vez de arquivos. |
| `criarIntervaloDatas(inicio, fim, frequencia = "D")` | Datas de `inicio` a `fim` (inclusive): `D` (dia), `H` (hora), `S` (semana), `M` (mês), `Y` (ano). Meses e anos mantêm o dia, como no JavaScript (31 de janeiro + 1 mês = 2 de março). |
| `compreenderData(texto)` | `Data` de um texto ISO 8601 (`2024-01-15`, `2024-01-15T10:30:00`, `2024-01-15 10:30:00`, com `Z` ou `±HH:mm`). Lança erro se o formato for inválido. |
| `formatarData(data, formato = "YYYY-MM-DD")` | Formata com `YYYY`, `MM`, `DD`, `HH`, `mm`, `ss`. |
| `diferencaDias(d1, d2)`, `diferencaHoras(d1, d2)` | `d2 - d1` em dias ou horas (datas ou textos). |
| `reamostrar(dados, indice, frequencia, operacao = "degradar", agregacao = "media")` | Atalho para o `Reamostrador` (`enriquecer` usa `ffill`). |

## Diferenças em relação ao delegua-dados

- **Datas em UTC.** O delegua-dados usa o `Date` do JavaScript, que lê datas com hora e sem fuso (`2024-01-15T10:30`) no fuso local e devolve dia, hora etc. no fuso local; aqui tudo é UTC, para dar o mesmo resultado em qualquer máquina. Só formatos ISO 8601 (também com `/` e com mês e dia de um algarismo) são aceitos.
- **Reamostragem.** No delegua-dados, `degradar` data cada grupo com `new Date(chave)` (a chave do grupo, não milissegundos), o que dá datas em 1970; aqui cada grupo recebe o início do período (dia, hora, 1º do mês, 1º de janeiro; para semanas, o dia da primeira data). `enriquecer` avança uma linha por data (no delegua-dados, avança uma por coluna, o que desalinha tabelas com mais de uma coluna).
- **`analisarCSV` com `colunas`** mantém a ordem pedida em nomes e valores (no delegua-dados, os nomes seguem a ordem do arquivo e os valores a ordem pedida).
- **`criarIntervaloDatas`** lança erro com frequência desconhecida (no delegua-dados, o laço não termina).
- **Textos.** Valores em `paraTexto`, `paraCSV` e nas chaves de `contagemValores` são escritos como o `String()` do JavaScript (`null`, `true`); números fracionários, com a precisão do `texto(número)` da realização (no `deldel`, 6 algarismos significativos).
- No delegua-node, `toString` de um objeto é o do JavaScript: use `paraTexto`. As transformações do delegua-dados que o módulo de Delégua dele não expõe (agrupamentos, junções, janelas) não estão aqui.

## Testes

```sh
deldel testar testes        # ou: delegua testar
```

Para o `deldel`, instale (ou ligue) os pacotes [`testes`](https://github.com/DesignLiquido/testes-delegua) e `csv` em `pacotes/llvm/`. Os valores esperados nos testes foram conferidos com o delegua-dados (TypeScript) compilado.

# Workshop Oracle AI Data Platform — V2 manual

Construa um pipeline de dados bronze, prata e ouro pelo navegador, usando o Console OCI e o AIDP Workbench. Você vai importar notebooks prontos, executar e entender suas células, consultar os resultados e configurar um job com dependências.

**Esta trilha dispensa Codex, ChatGPT, Claude, plugins e instalação de programas no computador.** O código roda no Spark do AIDP. Você precisa conseguir acessar a OCI, baixar os materiais e enviar arquivos pelo navegador. Nenhuma etapa pede que você use o assistente de IA do Workbench.

Ao concluir, terá **três notebooks de transformação, sete tabelas Delta e um job executado duas vezes**, com os mesmos resultados da [trilha original com Codex](https://github.com/Gusttavosant/oracle-ai-exp-codex_aidp). Um quarto notebook, `00_verificacao`, testa o ambiente e o arquivo.

“Manual” descreve como você conduz o laboratório. O Resource Manager continua executando o Terraform da infraestrutura e o job continua orquestrando as três tarefas. O exercício trabalha preparação e qualidade de dados para aplicações de IA; ele não treina nem chama um modelo generativo.

## Comece aqui

1. [Prepare o acesso e identifique seu ambiente](#1-prepare-o-acesso).
2. [Crie o Spark](#2-crie-o-spark).
3. [Crie schema e volume e envie o CSV](#3-prepare-a-fonte).
4. [Importe e execute os notebooks](#4-importe-os-notebooks).
5. [Confira bronze, prata e ouro](#5-execute-as-tres-camadas).
6. [Configure e execute o job duas vezes](#6-configure-o-job).
7. [Registre o resultado e encerre](#7-registre-e-encerre).

Material de apoio: [infraestrutura](infraestrutura.md) · [resultados esperados](resultados-esperados.md) · [solução de problemas](solucao-de-problemas.md) · [guia do facilitador](guia-do-facilitador.md).

## 1. Prepare o acesso

### Materiais

Baixe e extraia a pasta completa do laboratório. Se estiver no GitHub, use **Code > Download ZIP** e extraia o arquivo antes de começar.

| Arquivo | Para que serve |
| --- | --- |
| [clientes.csv](clientes.csv) | Fonte fictícia original, 100 registros e 11 campos |
| [notebooks/00_verificacao.ipynb](notebooks/00_verificacao.ipynb) | Testar Spark e leitura do CSV |
| [notebooks/01_bronze.ipynb](notebooks/01_bronze.ipynb) | Preservar dados de origem e metadados |
| [notebooks/02_prata.ipynb](notebooks/02_prata.ipynb) | Tratar qualidade, duplicatas e colisões |
| [notebooks/03_ouro.ipynb](notebooks/03_ouro.ipynb) | Calcular indicadores e consultar as sete tabelas |
| [Terraform.zip](Terraform.zip) | Criar infraestrutura pelo Resource Manager, se necessário |
| [registro-de-evidencias.md](registro-de-evidencias.md) | Modelo para anotar suas duas execuções |

Não abra e salve o CSV no Excel: ele pode transformar códigos como `001` em números. Envie o arquivo original.

### Escolha o ponto de entrada

- **Ambiente entregue pelo facilitador:** anote instância, workspace, compute e schema atribuídos a você; siga para a etapa 2. Reutilize os recursos que ele já criou.
- **Sua própria conta OCI:** conclua [Infraestrutura pelo navegador](infraestrutura.md), aguarde a instância ativa e abra o Workbench.

No Console OCI, selecione **Chicago (`us-chicago-1`)**, localize a instância em **AI Data Platform** e abra o **Workbench**. Entre em **Workspaces > lab-validacao**, ou no workspace atribuído pelo facilitador. Confirme que você pode criar notebooks, usar compute e criar objetos no catálogo.

### Nomes do exercício

Os nomes abaixo pressupõem uma conta ou ambiente exclusivo. Se várias pessoas estiverem na mesma instância, cada uma precisa de **schema, pasta e job próprios**. Por exemplo, o participante `p01` usa `lab_clientes_p01`, pasta `lab_clientes_p01` e `job_clientes_p01`. O volume pode continuar se chamando `entrada`, pois fica dentro do schema exclusivo.

| Recurso | Valor em ambiente exclusivo |
| --- | --- |
| Instância / workspace | `lab-codex-aidp-rm` / `lab-validacao` |
| Compute | `labspark` |
| Catálogo standard | `default` |
| Schema | `lab_clientes` |
| Volume managed | `entrada` |
| Pasta | `Shared/lab_clientes` no workspace |
| CSV para o Spark | `/Volumes/default/lab_clientes/entrada/clientes.csv` |
| Job | `job_clientes` |

**Atenção ao destino:** os notebooks substituem as sete tabelas deste exercício no schema configurado. Não use o schema de outro participante. Os nomes herdados `lab-codex-aidp-rm` e `lab-validacao` não exigem usar Codex.

```mermaid
flowchart LR
    P[Participante no navegador] --> W[AIDP Workbench]
    V[Volume com clientes.csv] --> B[Bronze: 100 linhas]
    W --> S[Spark]
    S --> B
    B --> PR[Prata: 95 registros e auditoria]
    PR --> O[Ouro: indicadores]
    J[Job criado pela interface] --> B
```

## 2. Crie o Spark

Se o facilitador já forneceu um compute, confira o nome e use-o. Em ambiente compartilhado, somente o responsável deve criá-lo, pará-lo ou excluí-lo.

1. Dentro do workspace, abra **Compute > Create Cluster**.
2. Informe `labspark` e selecione o runtime Spark **3.5.0** compatível com o ambiente do evento.
3. Use a configuração **Custom** para ajustar explicitamente os recursos abaixo.
4. Em quantidade de workers, escolha **Static amount = 1** e desative autoscaling.
5. Em **Run duration**, defina **Idle timeout = 15 minutos**.
6. Revise, crie e aguarde o cluster estar pronto/ativo. Se já existir, abra e confira antes de reutilizar.

| Configuração | Referência do laboratório |
| --- | --- |
| Compute interativo / all-purpose | Tipo USER, conforme configuração do serviço |
| Driver | Shape AMD compatível, 2 OCPUs e 32 GB de RAM |
| Workers | Um worker, 2 OCPUs e 32 GB de RAM |
| Autoscaling | Desabilitado |
| Idle timeout | 15 minutos |

Os nomes e shapes disponíveis dependem da conta e região. Se a configuração não estiver disponível, o facilitador deve validar a alternativa antes da turma começar. Não aceite sem conferir os valores de Quickstart, pois seus padrões podem habilitar vários workers. O compute do catálogo não substitui o Spark dos notebooks. [Referência Oracle sobre compute](https://docs.oracle.com/en/cloud/paas/ai-data-platform/aidug/manage-compute.html).

**Checkpoint:** workspace correto, compute pronto e configuração revisada.

## 3. Prepare a fonte

### Crie o schema

1. Abra **Master catalog** e selecione o catálogo standard **default**.
2. Clique em **Create Schema**, informe `lab_clientes` ou seu nome exclusivo e crie.
3. Se o schema já existir, confira que pertence a este exercício antes de reutilizar.

Também é possível usar **Create > Schema** e selecionar o catálogo. [Referência Oracle sobre schemas](https://docs.oracle.com/en/cloud/paas/ai-data-platform/aidug/schemas.html).

### Crie o volume e envie o arquivo

1. Dentro do schema, selecione **Add to schema > Volume**.
2. Informe `entrada`, escolha **Managed** e clique em **Create**. Em interfaces com menu global, use **Create > Volume** e selecione catálogo e schema.
3. Abra o volume `entrada`. Use a ação de upload de arquivos e selecione o `clientes.csv` da pasta extraída.
4. Envie para a **raiz do volume**. Confira o nome exato `clientes.csv` na listagem; evite subpastas ou nomes como `clientes (1).csv`.
5. Se já houver um arquivo com esse nome, confirme com o facilitador que é a fonte deste exercício antes de substituí-lo.

O botão de upload pode variar entre versões do Workbench; o facilitador deve confirmar essa etapa no ensaio. A documentação descreve volumes managed dentro de schemas. [Referência Oracle sobre volumes](https://docs.oracle.com/en/cloud/paas/ai-data-platform/aidug/volumes.html).

O caminho padrão para leitura é:

```text
/Volumes/default/lab_clientes/entrada/clientes.csv
```

Uma pasta do workspace serve para notebooks. O volume serve para os arquivos de dados lidos pelo Spark. Enviar o CSV para `Shared` não conclui esta etapa.

**Checkpoint:** o arquivo está listado na raiz do volume correto. A leitura efetiva será testada no próximo passo.

## 4. Importe os notebooks

1. Volte ao workspace e abra **Shared**.
2. Use **Create > Folder** e crie `lab_clientes`, ou a pasta exclusiva recebida do facilitador.
3. Entre na pasta e use **Upload File**. Selecione `00_verificacao.ipynb`, confirme **Upload** e repita para `01_bronze.ipynb`, `02_prata.ipynb` e `03_ouro.ipynb`.
4. Abra `00_verificacao.ipynb`.
5. Em **Actions > Attach an existing cluster**, selecione `labspark` ou o compute atribuído e aguarde a conexão.

O Workbench aceita notebooks Jupyter `.ipynb`. O [guia Oracle de importação](https://blogs.oracle.com/ai-data-platform/continuing-your-oracle-ai-data-platform-journey-quick-start-guide) mostra o upload na pasta; a [documentação de notebooks](https://docs.oracle.com/en/cloud/paas/ai-data-platform/aidug/notebooks.html) descreve a conexão e execução.

### Ajuste a configuração em cada notebook

Na primeira célula de código, confira:

```python
CATALOGO = "default"
SCHEMA = "lab_clientes"
VOLUME = "entrada"
```

Se recebeu `lab_clientes_p01`, altere `SCHEMA` para esse valor **nos quatro notebooks**. Use letras minúsculas, números e `_`, começando com uma letra. A URI do CSV e os nomes completos das tabelas são montados a partir dessa configuração. Confirme que as alterações ficaram salvas antes de configurar o job.

### Execute a verificação

1. Leia cada explicação e execute a próxima célula pelo botão de execução. No Windows, o atalho documentado é `Ctrl+Enter`; no Mac, `Cmd+Return`.
2. Aguarde a célula terminar antes de seguir. A ordem é de cima para baixo.
3. Confira `teste = 1`, os nomes das 11 colunas e as contagens de 100 registros e 95 conteúdos distintos.
4. A última verificação deve emitir **`LAB_FONTE_VALIDADA`**. Se houver erro, pare e use [Solução de problemas](solucao-de-problemas.md).

Para uma repetição completa, use **Run > Run all**. O notebook `00` apenas verifica a fonte; não cria tabelas do pipeline e não entra no job.

## 5. Execute as tres camadas

Para cada notebook, confira a configuração, conecte o mesmo compute e execute as células em ordem. Só avance quando o marcador de validação aparecer **na execução atual**.

### Bronze — preservar antes de tratar

Abra e execute `01_bronze.ipynb`.

- Os 11 campos entram como texto, incluindo códigos com zeros, espaços e valores vazios.
- As 100 linhas são preservadas, inclusive cópias idênticas.
- Os nomes originais são mapeados para colunas compatíveis com Delta, sem mudar os valores.
- São acrescentados URI da fonte, instante de carga e hash SHA-256 do conteúdo original.
- A tabela é gravada e lida novamente para conferir o resultado.

**Checkpoint:** tabela `bronze_clientes`, 100 linhas, 95 conteúdos distintos e **`LAB_BRONZE_VALIDADO`**.

Pergunta para discutir: por que a bronze mantém linhas repetidas? Porque é a camada de preservação e rastreabilidade da fonte; a decisão de removê-las pertence à transformação seguinte.

### Prata — qualidade com rastreabilidade

Abra e execute `02_prata.ipynb` somente após a bronze validada.

- Remova cópias idênticas considerando os **11 campos originais antes da normalização**.
- Padronize status, espaços e e-mails; converta indicadores e sinalize formatos ausentes ou inválidos.
- Preserve os originais e registros com problemas para auditoria.
- Registre duplicatas e colisões de código em tabelas separadas.

| Tabela | Resultado esperado |
| --- | --- |
| `prata_clientes` | 95 registros |
| `prata_auditoria_duplicatas` | Cinco grupos; soma de `quantidade_excedente` = 5 |
| `prata_colisoes_codigo` | Seis registros pertencentes aos códigos `018`, `037` e `094` |

**Checkpoint:** **`LAB_PRATA_VALIDADO`** e bronze ainda com 100 linhas.

Os seis registros com código vazio continuam na prata e não são classificados como colisão. Códigos como `16` também permanecem como recebidos; o lab não acrescenta zeros por suposição.

Pergunta para discutir: por que não remover duplicatas só por código? Porque dois registros diferentes podem compartilhar um código; o exercício mantém e sinaliza esses casos.

### Ouro — responder com dados

Abra e execute `03_ouro.ipynb` somente após a prata validada.

Ele cria `ouro_resumo`, `ouro_por_status` e `ouro_por_empresa`. As consultas incluídas respondem às perguntas do workshop sem chat de IA.

| Indicador | Resultado |
| --- | ---: |
| Registros | 95 |
| Resultado Sim / Não / Não se aplica | 27 / 30 / 38 |
| Conversão em 30 dias | **27 ÷ 57 = 47,37%** |
| Total fictício de propostas | **R$ 3.132.500,00** |
| Empresa com maior total fictício | **Sol Nascente — R$ 362.000,00** |

Os 38 casos “Não se aplica” ficam fora somente do denominador da conversão. Status atual e desfecho em 30 dias são informações diferentes. Empresa ausente permanece em um grupo próprio.

**Checkpoint:** **`LAB_OURO_VALIDADO`**, seguido de **`LAB_PIPELINE_VALIDADO`**, que consulta as sete tabelas persistidas. Confira também os [resultados detalhados](resultados-esperados.md).

Pergunta para discutir: o resultado seria o mesmo dividindo 27 por 95? Não: isso incluiria casos sem desfecho aplicável no denominador.

## 6. Configure o job

### Crie o job e as tarefas

1. No workspace, abra **Workflow/Workflows > Jobs > Create Job**.
2. Nome: `job_clientes`, ou o nome exclusivo atribuído. Em **Browse**, escolha a pasta deste exercício.
3. Configure **Max Concurrent Runs = 1** e crie. Deixe sem agendamento recorrente.
4. Abra o job e use **Add task** para criar as três tarefas abaixo.
5. Em cada uma, selecione tipo **Notebook**, origem **Workspace**, encontre o notebook com **Browse** e escolha o compute do laboratório.
6. Configure as dependências e **Run if** para exigir sucesso da tarefa anterior. A opção pode aparecer como **All succeeded** ou equivalente na versão do evento; não use execução incondicional.
7. Para facilitar o diagnóstico, deixe tentativas automáticas em zero durante o exercício. Salve e confira o desenho das dependências.

| Tarefa | Notebook | Depends on | Condição |
| --- | --- | --- | --- |
| `bronze` | `01_bronze.ipynb` | Nenhuma | Início do job |
| `prata` | `02_prata.ipynb` | `bronze` | Bronze concluída com sucesso |
| `ouro` | `03_ouro.ipynb` | `prata` | Prata concluída com sucesso |

```mermaid
flowchart LR
    B[bronze] -->|sucesso| P[prata]
    P -->|sucesso| O[ouro]
```

Cada notebook tem sua própria configuração. O job não depende das variáveis deixadas por uma execução interativa. [Criar jobs](https://docs.oracle.com/en/cloud/paas/ai-data-platform/aidug/configure-jobs.html) · [Configurar tarefas](https://docs.oracle.com/en/cloud/paas/ai-data-platform/aidug/configure-tasks.html).

### Execute duas vezes

1. Clique em **Run Now** e acompanhe o job em **Runs**, ou em **Workflows > Job Runs**.
2. Abra os detalhes e aguarde **Success** nas três tarefas. Confira suas saídas e os marcadores, especialmente `LAB_PIPELINE_VALIDADO` na tarefa ouro.
3. Anote job ID, run ID, estado, duração e indicadores no [registro de evidências](registro-de-evidencias.md).
4. Após a primeira execução terminar, clique em **Run Now no mesmo job**.
5. Aguarde a segunda terminar e registre o novo run ID. Compare as contagens e indicadores das duas saídas.

**Checkpoint:** um job, dois run IDs diferentes, seis tarefas concluídas com sucesso no total; bronze = 100, prata = 95, cópias excedentes = 5, colisões = 6 e conversão = 47,37% nas duas execuções. Instantes de carga e durações podem mudar. O arquivo e os resultados de negócio permanecem iguais.

Se uma tarefa falhar, abra seus logs e corrija a causa antes de executar novamente; um marcador de execução antiga não comprova o sucesso da atual. [Monitorar jobs](https://docs.oracle.com/en/cloud/paas/ai-data-platform/aidug/monitor-jobs.html).

## 7. Registre e encerre

1. Em **Master catalog > default > seu schema**, confira as sete tabelas. No notebook ouro, confira as consultas reais.
2. Guarde capturas ou resultados das duas execuções, com seus estados e indicadores. O modelo de evidências deve ser preenchido com a sua execução.
3. Mantenha os notebooks originais baixados. Se o Workbench oferecer download/exportação, salve também sua versão ajustada; essa opção varia entre versões e não é requisito para concluir.
4. Confirme que não há execuções em andamento. Em conta exclusiva, abra **Compute**, selecione `labspark` e use a ação de parada disponível. Confira o estado final. O idle timeout de 15 minutos funciona como proteção complementar.
5. Se não encontrar a ação de parada, peça ao facilitador para verificar o cluster. Em compute compartilhado, o responsável encerra depois que toda a turma terminar.
6. Para remover os recursos da conta exclusiva, siga [Limpeza da infraestrutura](infraestrutura.md#limpeza). Parar Spark não remove a instância nem os dados.

### Conclusão do participante

- [ ] Fonte validada com 100 registros e 11 campos.
- [ ] Três camadas executadas e sete tabelas conferidas.
- [ ] Duplicatas e colisões tratadas com auditoria.
- [ ] Conversão calculada como 27/57 e propostas identificadas como fictícias.
- [ ] Mesmo job executado duas vezes sem dobrar as contagens.
- [ ] Evidências registradas e encerramento combinado com o facilitador.

## Versão do material

V2 preparada em **2 de dezembro de 2026**, a partir do commit `4c81d4000e1f22acece9d473753c3d54f489cd48` do laboratório original. CSV e pacote Terraform preservados. Consulte [Validação e fontes](VALIDACAO.md) para saber o que foi testado e o que ainda precisa de ensaio na conta do evento.

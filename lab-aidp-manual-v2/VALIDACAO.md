# Validação e fontes

Revisão do material: **2 de dezembro de 2026**.

## Origem e integridade

V2 derivada do [laboratório original](https://github.com/Gusttavosant/oracle-ai-exp-codex_aidp/tree/4c81d4000e1f22acece9d473753c3d54f489cd48), commit `4c81d4000e1f22acece9d473753c3d54f489cd48`.

O CSV e o pacote Terraform são cópias byte a byte dos arquivos desse commit. Os notebooks e o roteiro manual foram criados para esta versão. O verificador local de referência foi preservado.

| Arquivo | SHA-256 |
| --- | --- |
| `clientes.csv` | `01bf4c7323b7010dd655ac571f63450d25c8c8fda2af4aa8706a91cb09eec4d5` |
| `Terraform.zip` | `6984ba2ddb6a4e57928b35f6dc0dfbf66e5e5db813b1243da2d4d4508856f782` |

## Testes e alcance

**Resultado: os quatro notebooks passaram na execução local; bronze, prata e ouro passaram também na segunda execução.** As sete tabelas mantiveram contagens `100 / 95 / 5 / 6 / 1 / 4 / 11`, conversão de 47,37% e propostas fictícias de R$ 3.132.500,00. Cada notebook foi executado com um contexto Python independente, reutilizando somente as tabelas persistidas. Foram usados Spark 3.5.0, Delta Lake 3.2.0, Python 3.9.6 e Java 17 localmente; isso não substitui o teste no runtime do AIDP.

O registro [VALIDACAO.json](VALIDACAO.json) contém o resultado dos testes locais dos notebooks, versões e contagens. Os testes usam o CSV original e gravam e leem tabelas Delta em Spark local. Para esse ambiente, o catálogo `default` é substituído por `spark_catalog` e a URI do volume é substituída pelo caminho local do CSV. As regras de transformação e validação permanecem as mesmas.

A execução local verifica a lógica e a repetição da carga. Ela não verifica autenticação, permissões, upload no volume, integração com o catálogo AIDP, executor de workflows ou capacidade da conta OCI. Os notebooks distribuídos não contêm saídas pré-preenchidas.

Não foram executados Plan, Apply ou Destroy na OCI, nem notebooks ou jobs no AIDP durante a elaboração desta V2. A validação histórica do Terraform original também era estática, sem Apply real. Antes de distribuir para a turma, execute o [ensaio do facilitador](guia-do-facilitador.md#ensaio-obrigatório-antes-do-evento).

## Pontos específicos da interface

- **Volumes:** a página atual usa `Add to schema > Volume`; o botão de upload de arquivos deve ser conferido na versão do evento.
- **Parada de Spark:** confirmar a ação e a permissão no compute do evento. Não usar `spark.stop()` dentro dos notebooks.
- **Exportação:** há diferenças entre o guia de início rápido e a referência de notebooks sobre disponibilidade. A conclusão do exercício não depende de exportar um `.ipynb` pela interface.
- **Dependências:** o campo `Run if` deve exigir sucesso. O texto exato da opção deve ser conferido no ensaio.

## Referências oficiais

| Assunto | Fonte |
| --- | --- |
| Workspace e pastas | [Workspaces](https://docs.oracle.com/en/cloud/paas/ai-data-platform/aidug/workspaces.html) |
| Compute Spark e runtime | [Manage Compute](https://docs.oracle.com/en/cloud/paas/ai-data-platform/aidug/manage-compute.html) |
| Catálogo standard | [Standard Catalogs](https://docs.oracle.com/en/cloud/paas/ai-data-platform/aidug/standard-catalogs.html) |
| Schemas | [Schemas](https://docs.oracle.com/en/cloud/paas/ai-data-platform/aidug/schemas.html) |
| Volumes managed | [Volumes](https://docs.oracle.com/en/cloud/paas/ai-data-platform/aidug/volumes.html) |
| Upload de notebooks | [Quick Start Guide](https://blogs.oracle.com/ai-data-platform/continuing-your-oracle-ai-data-platform-journey-quick-start-guide) |
| Execução de notebooks | [Notebooks](https://docs.oracle.com/en/cloud/paas/ai-data-platform/aidug/notebooks.html) |
| Criação de jobs | [Configure Jobs](https://docs.oracle.com/en/cloud/paas/ai-data-platform/aidug/configure-jobs.html) |
| Tarefas e dependências | [Configure Tasks](https://docs.oracle.com/en/cloud/paas/ai-data-platform/aidug/configure-tasks.html) |
| Execuções e logs | [Monitor Jobs](https://docs.oracle.com/en/cloud/paas/ai-data-platform/aidug/monitor-jobs.html) |
| Resource Manager | [Configurações Terraform](https://docs.oracle.com/en-us/iaas/Content/ResourceManager/Concepts/terraformconfigresourcemanager.htm) |
| Versão Terraform | [Versões suportadas](https://docs.oracle.com/en-us/iaas/Content/ResourceManager/Reference/terraformversions.htm) |
| Compatibilidade Spark e Delta | [Delta Lake releases](https://docs.delta.io/releases/) |

As referências descrevem o serviço; os números de negócio em [Resultados esperados](resultados-esperados.md) são calculados sobre a fonte fictícia do próprio laboratório.

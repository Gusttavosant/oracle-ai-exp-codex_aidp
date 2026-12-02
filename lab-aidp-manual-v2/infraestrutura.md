# Infraestrutura pelo navegador

[Voltar ao laboratório](README.md)

Use esta etapa quando você for responsável por uma conta OCI exclusiva. Se o facilitador já forneceu instância e workspace, use-os e comece pela preparação do Spark no tutorial.

O Resource Manager executa o Terraform na OCI com a autenticação do próprio serviço. Você não precisa instalar Terraform, Python, CLI OCI, Node.js ou Git, nem gerar API Key ou baixar uma chave privada para seguir esta trilha.

## Antes de criar

- Entre em uma conta OCI autorizada e confirme acesso ao Resource Manager e ao AI Data Platform.
- Confira assinatura da região Chicago (`us-chicago-1`), permissões, quotas e capacidade para o evento.
- Verifique créditos e validade da conta. A disponibilidade do serviço e o consumo precisam ser conferidos na própria conta.
- Use um compartment existente para hospedar a stack. Ele deve ficar fora do compartment descartável criado por este pacote.

As policies incluídas no pacote autorizam o serviço AIDP. Elas não concedem automaticamente permissões ao participante para criar a infraestrutura. Em conta corporativa, o administrador deve preparar esse acesso antes do workshop.

## Criar a stack

1. No Console OCI, abra **Developer Services > Resource Manager > Stacks > Create stack**.
2. Selecione o compartment existente que hospedará a stack.
3. Escolha **My configuration** e envie [Terraform.zip](Terraform.zip). Use esse ZIP interno, sem descompactá-lo; não envie o ZIP de todo o laboratório.
4. Se solicitado, use a raiz (`.`) como **Working directory**.
5. Selecione **Terraform 1.5.x** e confira os parâmetros da tabela abaixo.

| Parâmetro | Valor |
| --- | --- |
| `tenancy_ocid` | Tenancy atual, preenchida pelo Console |
| `region` | `us-chicago-1` |
| `lab_name` | `lab-codex-aidp-rm` |
| `workspace_name` | `lab-validacao` |
| `enable_ai_features` | `false`; Lakehouse opcional desmarcado |
| `iam_wait_seconds` | `90`; mantenha o padrão |

O ZIP é o mesmo do laboratório original; seu título e alguns textos mencionam Codex. Isso não cria dependência do Codex. `enable_ai_features=false` dispensa o **Lakehouse opcional deste pacote**; não é um controle geral para desativar todos os recursos de IA do serviço.

O pacote usa Terraform `~> 1.5.0` e provider OCI `9.11.0`. O Resource Manager documenta suporte a Terraform 1.5.x e exige os arquivos de configuração no diretório de trabalho, sem state dentro do ZIP. [Versões suportadas](https://docs.oracle.com/en-us/iaas/Content/ResourceManager/Reference/terraformversions.htm) · [Estrutura do pacote](https://docs.oracle.com/en-us/iaas/Content/ResourceManager/Concepts/terraformconfigresourcemanager.htm).

## Revisar e aplicar

1. Crie a stack e execute **Plan**.
2. Confira região, nomes e recursos previstos. Em uma conta nova, espere criação de compartment, policies, instância AIDP e workspace inicial.
3. Após revisar, execute **Apply** e aguarde sucesso.
4. Se falhar, abra os logs e corrija a **mesma stack**. Consulte os recursos já criados antes de repetir; criar outra stack pode duplicar o ambiente.

Com Lakehouse desabilitado, o pacote não provisiona o banco opcional de 2 ECPUs e 1 TB. O Spark, os objetos de dados, os notebooks e o job serão criados depois, pelo Workbench.

## Abrir o ambiente

Nos **Outputs** da stack, anote:

| Output | Uso |
| --- | --- |
| `aidp_instance_id` | Identificar a instância do exercício |
| `region` | Conferir Chicago |
| `workspace_name` | Localizar `lab-validacao` |
| `compartment_id` | Conferir os recursos e a limpeza |
| `console_url` | Localizar o serviço no Console |

Guarde também nome e link da stack. Abra a instância, aguarde estado **ACTIVE**, abra o **Workbench** e localize `lab-validacao`. Verifique o catálogo standard `default`.

Não é necessário criar `ambiente-lab.json`, resolver `workspaceKey` ou `clusterKey`, configurar perfil OCI local ou instalar o plugin Ask AIDP. Esses passos pertencem à trilha assistida. Continue na [etapa 2 do tutorial](README.md#2-crie-o-spark).

## Limpeza

Faça a remoção somente quando quiser descartar o ambiente e já tiver guardado suas evidências. Em ambiente compartilhado, esta é uma tarefa do responsável.

1. Confira que os jobs terminaram e guarde os resultados e notebooks que deseja preservar.
2. Remova o job do exercício, se necessário, em **Workflows > Options > Delete**. Revise o nome antes de confirmar.
3. Pare e, se estiver descartando o ambiente, exclua apenas o compute do exercício. Não encerre compute utilizado por outras pessoas.
4. Revise os dados managed antes de excluí-los. Remover o schema com exclusão dos dados associados também remove tabelas e dados dos volumes managed; use isso somente no schema exclusivo deste exercício.
5. No Resource Manager, abra a **mesma stack** do provisionamento e use **Terraform actions > Destroy**. Confira o impacto antes de executar.
6. Aguarde a conclusão e confira os recursos restantes no compartment. Se houver resíduos de buckets ou logs, identifique os pertencentes ao laboratório com o facilitador e repita Destroy na mesma stack após resolver a dependência.
7. Exclua a stack somente depois de concluir Destroy e conferir o ambiente. Verifique consumo remanescente na conta.

Parar Spark não elimina armazenamento e demais recursos. Excluir a stack sem Destroy não remove a infraestrutura. O state cobre os recursos declarados no Terraform, não cada objeto interno criado no AIDP. [Exclusão de schema e dados associados](https://docs.oracle.com/en/cloud/paas/ai-data-platform/aidug/schemas.html).

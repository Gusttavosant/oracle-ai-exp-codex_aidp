# Solução de problemas

[Voltar ao laboratório](README.md)

Quando ocorrer erro, anote etapa, mensagem e ID da execução ou solicitação. Retome a partir da etapa afetada depois de corrigir; evite criar outro ambiente para contornar uma tentativa ainda em andamento.

| Sintoma | O que conferir | Como retomar |
| --- | --- | --- |
| Serviço, workspace ou catálogo não aparece | Conta, região, instância e permissões | Solicite ao facilitador a conferência do acesso e volte ao mesmo ambiente |
| Plan ou Apply falha | Logs da stack, quota, região e permissão IAM | Corrija a mesma stack e acompanhe a solicitação existente |
| Spark não fica pronto | Quota, capacidade e configuração aprovada | Aguarde/verifique a solicitação; não crie outro cluster sem conferir o primeiro |
| Compute desconectado ou parado | Seleção no notebook e idle timeout | Inicie o compute atribuído, anexe e execute desde a configuração |
| Não aparece upload no volume | Você abriu o volume dentro do schema correto? | Use a ação de arquivos da versão do evento; peça ao facilitador para demonstrar |
| Arquivo não encontrado | CSV na raiz do volume, nome exato e `SCHEMA`/`VOLUME` na célula | Corrija o destino ou upload e reexecute `00_verificacao` |
| Notebook mostra HTML ou não abre | Foi enviado um arquivo `.ipynb` real? | Extraia o pacote completo; envie o arquivo da pasta `notebooks`, não a página do GitHub |
| Erro de catálogo ou namespace | Catálogo standard `default`, schema criado e acesso do Spark | Confirme com o facilitador; não substitua por um catálogo local temporário |
| Bronze não tem 100 linhas ou campos vazios foram alterados | CSV original e ausência de edição por planilha | Reenvie a fonte original e rode `00`, depois bronze novamente |
| Prata tem menos de 95 registros | Versão importada e critérios de deduplicação | Use o notebook fornecido; a chave é o conjunto dos 11 originais |
| Sete tabelas não aparecem | Schema dos notebooks e saída da tarefa que falhou | Corrija a tarefa; execute bronze, prata e ouro em ordem |
| Marcador não aparece | Alguma célula anterior falhou ou não foi executada? | Leia a primeira falha e execute o notebook inteiro após corrigir |
| `LAB_FONTE_VALIDADA` não aparece | URI, cabeçalho, contagens e formato do CSV | Reenvie o original; não altere os valores esperados para esconder o erro |
| Job falha, mas notebook interativo funcionou | Código salvo, configuração em cada notebook, compute e acesso do executor | Revise as três tarefas; cada uma precisa funcionar com seu próprio contexto |
| Tarefas iniciam fora de ordem | `Depends on` e `Run if` | Prata depende do sucesso da bronze; ouro depende do sucesso da prata |
| Duas execuções disputam as tabelas | Concorrência do job e execução interativa simultânea | Use Max Concurrent Runs = 1 e aguarde; não rode os mesmos notebooks em paralelo |
| Totais dobraram | Modo de escrita ou destinos alterados | Reimporte os notebooks corretos e reexecute no schema exclusivo; não apague schemas compartilhados |
| Não há exportação de notebook | A função varia entre versões | Guarde os arquivos do pacote, alterações e capturas de resultados |
| Não há ação de parada visível | Compute correto e permissão do usuário | Facilitador confere a parada; acompanhe o idle timeout e o estado final |

## O que enviar ao facilitador

Informe nome do workspace e schema, notebook/tarefa, primeira mensagem de erro e run ID. Inclua uma captura com o contexto suficiente para identificar a falha. Não inclua credenciais. IDs de execução podem ser úteis no suporte privado, mas remova identificadores pessoais de materiais publicados.

## Se precisar corrigir código

Os notebooks foram preparados para a fonte fornecida. Preserve essa versão durante o exercício. Faça experimentos opcionais em outra pasta e schema, pois alterar regras de negócio ou CSV pode mudar legitimamente os resultados e interromper as validações.

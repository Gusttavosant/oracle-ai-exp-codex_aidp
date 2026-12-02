# Guia do facilitador

[Abrir o roteiro do participante](README.md)

Esta V2 atende quem não pode instalar ou acessar assistentes de IA no computador. A pessoa trabalha pelo navegador e executa código fornecido no AIDP. Antes do evento, confirme que o acesso à OCI, downloads e uploads são permitidos no computador corporativo dos participantes.

## Objetivo e posicionamento

O resultado é o mesmo da trilha com Codex: fonte preservada, tratamento de qualidade auditável, três tabelas de indicadores e um job reproduzível. A mudança está na execução: notebooks revisados e cliques na interface substituem os prompts e chamadas do plugin.

O lab é de engenharia e preparação de dados para IA. Se o evento também incluir treinamento ou inferência de modelos, apresente essa parte como um exercício separado; este pipeline não inclui essa etapa.

| Na trilha assistida | Na V2 manual |
| --- | --- |
| Instalar aplicativo, plugin, SDK e CLI | Acessar Console OCI e Workbench |
| Criar API Key e configuração local | Usar sessão autenticada do navegador |
| Pedir ao Codex para criar compute | Criar ou selecionar compute na interface |
| Pedir upload e criação de notebooks | Enviar CSV e importar `.ipynb` fornecidos |
| Gerar transformações por prompt | Ler e executar células explicadas |
| Perguntar sobre os dados ao assistente | Executar consultas incluídas no notebook ouro |
| Pedir criação e reexecução de job | Configurar dependências e usar Run Now |

## Sugestão de agenda

Reserve **100 a 120 minutos com infraestrutura e acessos já preparados**. É uma estimativa para planejamento; confirme a duração no ensaio. Provisionamento de conta, quotas e Apply devem ocorrer antes da sessão.

| Bloco | Estimativa |
| --- | ---: |
| Objetivo, nomes e acesso | 10 min |
| Compute, schema, volume e upload | 15 min |
| Importação e verificação | 10 min |
| Bronze e rastreabilidade | 10 min |
| Prata, duplicatas e colisões | 20 min |
| Ouro e discussão dos indicadores | 10 min |
| Job e duas execuções | 20 min |
| Evidências e encerramento | 10 min |

Se o tempo for menor, prepare compute, schema e volume previamente. Mantenha como atividades dos participantes a leitura dos notebooks, as consultas e a configuração do job.

## Ensaio obrigatório antes do evento

Use uma conta de teste com **as permissões de um participante**, e não apenas a conta administradora.

- [ ] Confirmar região, acesso ao Workbench, quotas e capacidade.
- [ ] Se houver provisionamento pelo participante, testar Plan/Apply do `Terraform.zip` na própria OCI.
- [ ] Confirmar runtime, shape, memória, um worker estático e idle timeout.
- [ ] Criar schema e managed volume e localizar o botão atual de upload.
- [ ] Enviar o CSV original e conferir os quatro notebooks importados.
- [ ] Executar os notebooks de cima para baixo com o schema atribuído.
- [ ] Conferir os marcadores e as sete tabelas persistidas.
- [ ] Criar tarefas Notebook com dependência de sucesso e testar o executor do job.
- [ ] Executar o mesmo job duas vezes e comparar os resultados.
- [ ] Confirmar a ação de parada de Spark disponível na versão/conta do evento.
- [ ] Ensaiar limpeza na stack de teste, preservando recursos externos ao exercício.
- [ ] Registrar duração e capturar telas do ambiente realmente usado no evento.

Há variação documental sobre exportação de notebooks. O roteiro usa os `.ipynb` distribuídos como material-fonte e não depende de exportação. Para upload em volume e parada de Spark, confirme o rótulo exato da ação no ensaio. Consulte [Validação e fontes](VALIDACAO.md).

## Ambiente compartilhado

Prefira workspaces e compute individuais quando a capacidade e o orçamento do evento permitirem. Se compartilhar, teste a configuração de permissões e a concorrência prevista antes da turma.

1. Distribua um identificador por pessoa, por exemplo `p01`, `p02`.
2. Atribua schemas `lab_clientes_p01`, `lab_clientes_p02`, pastas e jobs com o mesmo sufixo.
3. Cada participante usa `entrada` dentro de seu próprio schema e altera `SCHEMA` nos **quatro notebooks**.
4. Confira que todos os notebooks e tarefas apontam para o mesmo destino de cada pessoa.
5. Defina quem inicia e encerra o compute compartilhado. Os participantes não devem parar recursos de outras pessoas.
6. Não use um único schema com nomes de tabelas iguais para toda a turma: o modo overwrite faria uma execução substituir a outra.

## Pontos didáticos

- Bronze é evidência da origem; espaços, vazios e duplicatas são preservados.
- Hash facilita rastreabilidade, mas a deduplicação do exercício compara os 11 campos originais.
- Colisão de código não é igual a duplicata idêntica. Não decidir por suposição que um registro deve ser apagado.
- Regras de e-mail e telefone verificam formato, não identidade nem entrega real.
- Status atual não define conversão em 30 dias.
- “Não se aplica” sai do denominador da conversão, mas permanece na base.
- A segunda execução testa estabilidade sobre a mesma fonte. Timestamps podem variar.

## Distribuição no GitHub

Este pacote é independente e pode ser adicionado como pasta `manual-v2/` ao repositório atual, mantendo a trilha original na raiz. Os links internos são relativos e funcionam após a cópia da pasta completa.

Acrescente ao início do README original uma entrada como:

```markdown
## Escolha sua trilha

- [Trilha com Codex e Ask AIDP](#workshop-codex--oracle-ai-data-platform)
- [V2 manual pelo navegador, sem assistentes de IA](manual-v2/README.md)
```

Se preferir uma V2 em repositório próprio, use o conteúdo desta pasta como raiz. Publique código e materiais sem as evidências individuais, configurações de conta ou notebooks com resultados pessoais. O `.gitignore` incluído cobre as pastas usuais, mas o conteúdo dos notebooks também deve ser revisado.

## Critério de conclusão

Considere a pessoa concluinte quando conseguir mostrar as sete tabelas, explicar 100 → 95 e 27/57, e apresentar duas execuções bem-sucedidas do mesmo job com contagens iguais. Uma captura do material de referência não substitui a saída da própria execução.

# Próximos passos do Prisma 3D — instruções para IA

## Contexto confirmado

- Projeto: Prisma 3D Studio, aplicação web com JavaScript e Firebase Auth/Firestore.
- Último commit local conhecido: `2952467` — melhorias de cadastro, financeiro e identidade visual.
- A branch `backup/main-before-corrections-20261209` preserva o `HEAD` anterior a esse commit (`ff48e43`). Não mova nem sobrescreva essa branch.
- O commit `2952467` não foi enviado nem publicado. A `main` deve continuar sendo tratada como produção.
- O cadastro de clientes foi reduzido a nome, WhatsApp e endereço. CPF/CNPJ, e-mail e observações foram removidos dos oito documentos existentes na coleção de clientes.
- O Financeiro separa pedidos em aberto dos quitados. Orçamentos compostos geram pedidos por projeto; a conversão de orçamentos salvos usa transação.
- A calculadora rápida está identificada como estimativa. A configuração de mão de obra não aplicada foi retirada.

## Regras para a próxima IA

1. Antes de editar, confira branch, `git status` e arquivos atuais. Não descarte nem sobrescreva alterações de outras pessoas.
2. Antes de novas alterações, crie uma nova branch de backup a partir da `main` atual, com nome único. Preserve os backups já existentes.
3. Faça mudanças cirúrgicas, seguindo os padrões do projeto. Preserve os fluxos existentes e atualize a documentação diretamente relacionada.
4. Não crie, edite ou exclua pedidos, clientes, orçamentos ou outros dados reais para testar. Use mocks, testes automatizados ou um ambiente de staging.
5. Não registre, imprima ou exponha dados pessoais. O cadastro de clientes deve continuar limitado a nome, telefone/WhatsApp e endereço.
6. Não altere regras do Firestore, sincronize configurações na nuvem, faça commit, push ou deploy sem autorização explícita do usuário.
7. Valide o comportamento solicitado com os testes mais específicos disponíveis; ao terminar, informe o que foi alterado, testado e se houve publicação.

## Roteiro priorizado

### 1. Validar a conversão de orçamento em pedidos

Revise a conversão em `app/js/dashboard.js` e os imports do Firebase em `app/js/firebase-config.js`.

- Prepare validação isolada ou em staging para orçamento de um projeto e kit com materiais diferentes.
- Verifique que cada projeto gera exatamente um pedido, preservando material, peso, tempo, custo e preço do respectivo item.
- Verifique que o orçamento salvo recebe `pedido_ids` e muda para aprovado somente na mesma operação atômica que cria os pedidos.
- Simule duas conversões concorrentes do mesmo orçamento e confirme que não surgem pedidos duplicados.
- Simule falha de gravação e confirme que não há conversão parcial.
- Teste cancelar a confirmação e confirme que nenhum pedido é criado e o orçamento não muda de status.
- Não use a coleção de produção para esses testes. Se não houver staging, use mocks e registre a limitação.

**Pronto quando:** testes demonstrarem conversão completa ou nenhuma gravação parcial, sem duplicação e com os dados de cada item preservados.

### 2. Decidir o papel das calculadoras

Compare a calculadora rápida de `app/views/insumos.html` e sua lógica em `app/js/dashboard.js` com o cálculo de Orçamentos.

- Documente as diferenças de custos, margens e parâmetros.
- Mantenha os resultados atuais até o usuário aprovar uma mudança de preço.
- Recomende uma das opções: manter a rápida como estimativa claramente distinta ou unificar os cálculos em uma única fonte.
- Se a decisão alterar preços sugeridos, pare e peça confirmação antes de implementar.

**Pronto quando:** a diferença entre estimativa e orçamento final estiver clara, ou ambos usarem uma fórmula aprovada pelo usuário e coberta por testes.

### 3. Evitar perda de histórico ao remover cadastros

Revise os fluxos de exclusão de clientes e insumos em `app/js/dashboard.js`.

- Avalie substituir exclusão definitiva por arquivamento/inativação, preservando referências históricas de pedidos.
- Defina como impedir novos usos de um cadastro arquivado sem quebrar a visualização dos pedidos antigos.
- Não migre nem apague dados existentes sem aprovação explícita.

**Pronto quando:** pedidos antigos continuarem legíveis e cadastros arquivados não puderem ser selecionados em novos pedidos/orçamentos.

### 4. Conferir segurança e backups do Firestore

As regras e os backups efetivos não estão versionados no repositório. Eles precisam ser conferidos no Firebase Console pelo responsável autorizado.

- Verifique se as regras exigem autenticação e restringem leitura e escrita aos usuários autorizados.
- Verifique se há backup/exportação, frequência, retenção e procedimento de restauração.
- Não afrouxe regras nem execute uma restauração ou exportação com dados pessoais sem autorização.
- Apresente achados e uma proposta antes de alterar configurações de produção.

**Pronto quando:** o usuário receber um resumo do estado atual e das lacunas; mudanças de produção só após aprovação.

### 5. Confirmar o comportamento das configurações entre dispositivos

Os parâmetros da oficina são guardados em `localStorage`, portanto podem variar entre navegadores ou computadores.

- Pergunte se a oficina usa mais de um dispositivo e se os mesmos parâmetros devem ser compartilhados.
- Se for um único computador, mantenha o armazenamento local e deixe essa limitação documentada.
- Se houver necessidade de sincronização, proponha um modelo simples de acesso e validação antes de gravar configuração no Firestore.
- Não sincronize automaticamente valores de custo ou preço sem aprovação.

**Pronto quando:** a decisão de armazenamento estiver confirmada e os usuários souberem onde os parâmetros são mantidos.

### 6. Revisar a coleção `PAGAMENTOS`

`PAGAMENTOS` está declarada em `app/js/firebase-config.js`, embora o fluxo atual registre pagamentos dentro dos pedidos.

- Pesquise todas as referências no código, regras e dados de produção antes de remover a constante.
- Se estiver realmente sem uso, remova somente a declaração não utilizada; não exclua a coleção nem seus documentos.

**Pronto quando:** não houver dependências de código ou de dados que sejam afetadas pela limpeza.

## Encerramento de cada etapa

- Execute `node --check` nos arquivos JavaScript alterados e `git diff --check`.
- Rode testes específicos para o comportamento modificado; não substitua teste de Firestore por mera inspeção visual.
- Revise o diff e confirme que nenhum dado real foi usado como fixture.
- Antes do commit, verifique a branch de backup e o estado do worktree.
- Não faça push ou deploy sem solicitação explícita.

**Resumo Consolidado - Discussão sobre Sistema de Cadastro e Procedimentos**

 ## Resumo Geral

**1. Procedimento de Tipagem e Cadastro**

Foi discutido como o sistema realiza a tipagem, permitindo que um paciente seja cadastrado e posteriormente passe por múltiplos procedimentos, como tipagem e glicose. Foi ressaltada a necessidade de evitar que o nome do paciente apareça múltiplas vezes sem necessidade.

**2. Relatórios e Apresentação de Dados**

Os relatórios gerais mostram a frequência com que cada indivíduo realiza determinados procedimentos, como glicose e tipagem, com apresentação em tabelas organizadas.

**3. Verificação de Cadastro e Parâmetros**

Foi esclarecido que o sistema deve exibir se o paciente já está cadastrado, inclusive sinalizando se o cadastro foi realizado via agenda ou diretamente, evitando a repetição desnecessária de cadastros.

**4. Sugestões e Melhorias no Controle**

Foi sugerido que na tabela de tipagem o paciente só apareça após a tipagem efetivada, com implementação de controle para evitar cadastros duplicados, especialmente pelo CPF.

**5. Estrutura das Tabelas**

Há a necessidade de manter clara a separação entre as tabelas de pacientes, procedimentos e agenda, garantindo que a busca de dados para procedimentos não ocorra diretamente na tabela de tipagem, mas sim por uma tabela que relacione pacientes e procedimentos.

***
[![](https://mermaid.ink/img/pako:eNqNUk1vwjAM_SuRzwVBaWnpDUEnIcZAaCdUCWWJKZHapkpTtFH635fyLcE0crBi-z0_O3EFTHKEAFCNBY0VTaOMmLMYjibhx2dIDodWS1ZksZyPwvFkZmLz9TIcvk9Ww_GcBCQChTQRexrBmXmHfIGdo9KYMbzSL8LVyW-OyDTGqIjgZDG9hQutRBaTTKb4EGT55hSrn3T1cmmOBVOCUXnLcGQipQnZ0USqPyXuhvxfjFONjaEP-vKrQLWjTGLxWCWnTKC5r025t-mTvJIMuUgNRt5jarAgVoJDoFWJFqSoUtq4cGw1Ar1F86LQ_A7HDS0T3XxOQ8tptpIyvTCVLOMtBBuaFMYr82aQ8xZdIZhxVCNZZhoC91gBggq-IbAdv-07vu_0bNfr2Y5twQ8EA6ftuAO_a_sd1xt0-93agv1RstP2XLvnGnzfGMezPQvMeFqq2WmDj4tc_wIRA9Wf?type=png)](https://mermaid.live/edit#pako:eNqNUk1vwjAM_SuRzwVBaWnpDUEnIcZAaCdUCWWJKZHapkpTtFH635fyLcE0crBi-z0_O3EFTHKEAFCNBY0VTaOMmLMYjibhx2dIDodWS1ZksZyPwvFkZmLz9TIcvk9Ww_GcBCQChTQRexrBmXmHfIGdo9KYMbzSL8LVyW-OyDTGqIjgZDG9hQutRBaTTKb4EGT55hSrn3T1cmmOBVOCUXnLcGQipQnZ0USqPyXuhvxfjFONjaEP-vKrQLWjTGLxWCWnTKC5r025t-mTvJIMuUgNRt5jarAgVoJDoFWJFqSoUtq4cGw1Ar1F86LQ_A7HDS0T3XxOQ8tptpIyvTCVLOMtBBuaFMYr82aQ8xZdIZhxVCNZZhoC91gBggq-IbAdv-07vu_0bNfr2Y5twQ8EA6ftuAO_a_sd1xt0-93agv1RstP2XLvnGnzfGMezPQvMeFqq2WmDj4tc_wIRA9Wf)


***
### Ações a serem Incluídas ou Melhoradas no Sistema
✅ Implementar exibição de aviso quando o paciente já estiver cadastrado (sobre CPFs já cadastrados, prevenindo duplicidade), indicando a origem do cadastro (agenda ou direto).

✅ Garantir que o paciente só seja exibido na tabela de tipagem após a realização efetiva do procedimento.

✅ Assegurar que a busca de dados para procedimentos utilize uma tabela que relacione pacientes e procedimentos (**Procedimentos Realizados**), e não diretamente a tabela de tipagem.

✅ Criar relatórios que permitam visualizar a história completa de procedimentos de cada paciente sem repetições desnecessárias.

✅ **Criar um check-box de autorização para que o paciente declare estar ciente do uso e tratamento dos seus dados pessoais, conforme as diretrizes da LGPD.**



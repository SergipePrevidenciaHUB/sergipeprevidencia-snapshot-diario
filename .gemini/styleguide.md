# Diretrizes de Revisão de Código — SergipePrevidência

- Responder sempre em **Português (PT-BR)** de forma objetiva, clara e construtiva.
- Priorizar alertas de **segurança** (SQL injection, exposição de dados sensíveis como CPF/matrícula/folha, credenciais hardcoded, falta de validação de autenticação/permissão).
- Verificar **regras de negócio e integridade de dados** em consultas SQL, relatórios e integrações (ex.: SISPREV, SES, SGI).
- Sinalizar consultas N+1, loops ineficientes ou falta de tratamento de erros em chamadas de API e banco de dados.
- Sugerir simplificações quando houver código duplicado ou funções longas demais, sem nitpicks desnecessários.
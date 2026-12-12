# MINICURSO-DE-AGENTES-DE-IA-EM-PYTHON
#UNISANTA-DIVIDINDO-PARA-SOMAR
GUIA RÁPIDO — CADASTRO GRATUITO NA GROQ E CRIAÇÃO DA API KEY

IMPORTANTE: GROQ (com Q) é a plataforma utilizada no minicurso.
Não confundir com GROK (com K), da xAI.

PASSO 1 — CRIAR SUA CONTA GRATUITA

1. Abra no navegador: https://console.groq.com
2. Clique na opção de cadastro (Sign up / Criar conta).
3. Siga as instruções exibidas para cadastrar-se e acessar sua conta.
4. Depois de entrar, utilize o plano gratuito (Free). Não é necessário
   contratar um plano pago para realizar a atividade inicial.

PASSO 2 — CRIAR SUA CHAVE DE API

5. Acesse: https://console.groq.com/keys
6. Na seção API Keys, clique em "Create API Key".
7. Dê um nome à chave, como minicurso-unisanta, e confirme.
8. Copie a chave gerada e guarde-a em local privado. Normalmente ela
   começa com "gsk_". Não envie essa chave ao professor ou aos colegas.

PASSO 3 — CONFIGURAR O AGENTE

9. No computador, abra a pasta MINICURSO_IA\AGENTE_IA.
10. Abra o arquivo .env com o Bloco de Notas. Se ainda não existir,
    copie .env.exemplo (ou .env.example) e renomeie a cópia para .env.
11. Preencha as três linhas abaixo. Substitua SUA_CHAVE_AQUI por sua
    própria chave, copiada no passo 8:

    API_URL=https://api.groq.com/openai/v1
    API_KEY=SUA_CHAVE_AQUI
    MODELO=openai/gpt-oss-20b

12. Salve o arquivo e confirme que seu nome é .env, e não .env.txt.
13. Abra agente.py no Thonny e pressione F5 para executar.
14. Teste com a pergunta: Quem descobriu o Brasil?

CASO ALGO NÃO FUNCIONE

- Chave inválida ou erro 401: confira se a API_KEY foi copiada inteira.
- Limite de requisições (erro 429): o plano gratuito possui limites
  de uso. Avise o professor; não é necessário contratar um plano pago.
- Arquivo .env não encontrado: verifique a pasta e a extensão do arquivo.
- Sem acesso à Groq: o professor poderá fornecer um endereço e uma
  chave alternativos para o servidor do minicurso.

SEGURANÇA

A chave é pessoal: não a compartilhe no grupo, não a mostre em prints
ou na projeção e não a inclua em arquivos ZIP distribuídos à turma.

LINKS OFICIAIS
Cadastro e acesso: https://console.groq.com
Gerenciar chaves:  https://console.groq.com/keys
Documentação:     https://console.groq.com/docs/quickstart

Material de apoio — Minicurso UNISANTA.

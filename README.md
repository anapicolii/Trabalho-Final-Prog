# Karaokê — Integrador de Programação III

**IFSul — Campus Passo Fundo · Ensino Médio Integrado — Técnico em Informática**
**Professor:** Élder F. F. Bernardi
**Tutor da atividade:** Prof. Leonardo Constantin  

**Demonstração local de karaokê.** O catálogo permite consultar, cadastrar, editar e excluir músicas. O player exibe a letra por trechos, e a página permite acrescentar trechos ao final da música selecionada.

## Preparar e executar

1. Use **Node.js 22 ou superior** (confira com `node --version`). As versões das dependências existentes estão fixadas no lockfile.
2. No terminal, entre nesta pasta e execute `npm ci`.
3. Use um projeto Supabase de demonstração da própria dupla. Em um banco novo, execute `sql/schema.sql` uma vez no SQL Editor. Se as tabelas já existem, execute `sql/diagnostico.sql` primeiro. Com as tabelas e colunas esperadas presentes, use `sql/ajustes.sql` para habilitar as permissões do servidor e as regras de integridade. Rode o diagnóstico novamente. Se houver posições repetidas ou registros sem a referência esperada, o ajuste para sem apagar registros. Revise esses dados antes de repetir.
4. Opcionalmente, execute `sql/seed.sql` depois do esquema ou do ajuste. A amostra tem dois trechos e dura cerca de 2,4 segundos. Repetir o script preserva as posições já preenchidas.
5. Copie `.env.example` para `.env` e preencha `SUPABASE_URL` e `SUPABASE_SECRET_KEY` do projeto. No Windows ou no VS Code, a cópia também pode ser feita pelo explorador de arquivos. A chave secreta fica apenas no servidor; não enviar `.env` ao Git nem ao navegador.
6. Execute `npm start` e abra `http://127.0.0.1:3000`. Para outra porta, configure `PORT` no `.env`. O servidor aceita conexões apenas pelo endereço local `127.0.0.1`.

O servidor usa o caminho da própria pasta para localizar `public/` e `.env`. Não é preciso instalar ferramentas adicionais de frontend.

## Onde acompanhar o caminho dos dados

```text
public/index.html → public/catalogo.js ou public/admin.js
                  → app.js → karaoke/DAO/ → supabaseClient.js → banco
```

- `catalogo.js`: consulta, seleção, feedback e player.
- `admin.js`: eventos dos formulários e requisições de escrita.
- `app.js`: rotas, validação e respostas HTTP; não contém consultas ao banco.
- `MusicaDAO`, `ArtistaDAO` e `ParteDAO`: consultas e mapeamento entre linhas e objetos.
- Classes em `karaoke/`: objetos usados na aplicação.

POST e PUT enviam `{ "nome": "Título", "artista": "Nome do artista" }`. A resposta traz artista como objeto `{id, nome}`. Músicas sem partes são válidas para o catálogo. Tocar fica indisponível até que existam partes. O formulário de trechos envia `letra`, `tag` e `tempoEspera` em milissegundos. Ao confirmar a exclusão de uma música, o banco exclui também os trechos dela.

## Testes locais

- `npm test` roda os testes HTTP em loopback e os testes dos DAOs com dados simulados. O teste não acessa o Supabase.
- `npm run verificar-url -- http://127.0.0.1:3000` testa a API configurada. Use a aplicação de demonstração da própria dupla. O comando cria um registro identificado, reutiliza um artista existente e remove o registro que criou. É preciso ter uma música de amostra ou outro registro com artista no catálogo.
- Para verificar persistência: crie uma música pela interface, anote o ID, reinicie o servidor e consulte novamente pela API e pela tela. Recarregar apenas a página não substitui esse teste.
- Esta versão é para demonstração local com dados de teste. As rotas de escrita precisam de controle de acesso antes de qualquer publicação.

## Agente de IA como tutor

O arquivo `AGENTS.md`, na raiz desta pasta, orienta o agente de IA (Codex, Copilot, Gemini, Claude e outros) a agir como tutor: ele explica, faz perguntas e indica onde olhar, sem entregar a solução das partes avaliadas. Os agentes que leem esse arquivo costumam usá-lo sozinhos; se o seu não usar, peça que o leia. A etapa 0 do "Guia passo a passo do Supabase", disponível no Classroom da disciplina, explica como isso funciona.

## Antes de entregar

Conferir cadastro, consulta, edição e exclusão pela tela, incluindo entradas vazias e falhas. Testar uma música sem partes, o acréscimo de um trecho, o player e a persistência após reinício. Registrar o resultado e uma dificuldade resolvida. Ambos devem conseguir explicar o caminho da interface até o banco.

## Tarefas de integração

Em `public/admin.js`, os TODOs concluídos registram como cadastro, edição e exclusão foram ligados à API. Para revisar cada tarefa, faça uma operação, confira a resposta na aba Rede do navegador e consulte a música novamente. A página atualiza o catálogo com `fetch()` após a gravação.

A referência completa é material do professor. O roteiro e o enunciado serão fornecidos separadamente; esta pasta contém apenas a base de código.

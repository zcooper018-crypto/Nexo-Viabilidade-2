# Sistema de Viabilidade de Leads

Aplicação React + Supabase para validar leads captados via Meta Ads com base em arquivos `KML` ou `KMZ`.

## O que o sistema faz

- Formulário público para captura de leads.
- Geolocalização do endereço informado.
- Verificação do ponto dentro dos polígonos do arquivo de cobertura.
- Filtro opcional por cor do polígono.
- Direcionamento para WhatsApp quando houver viabilidade.
- Painel administrativo para:
  - login do admin;
  - recuperação de senha;
  - visualização dos leads;
  - exportação em CSV;
  - upload e ativação de novos arquivos `KML/KMZ`;
  - configuração do número do WhatsApp;
  - configuração das cores consideradas viáveis.

## Estrutura Supabase

- `leads`: base de leads captados e resultado da verificação.
- `kml_files`: metadados do arquivo ativo, GeoJSON convertido e resumo da cobertura.
- `settings`: configurações operacionais públicas.
- `user_roles`: perfis de acesso administrativo.
- `storage.coverage-files`: armazenamento do arquivo original `KML/KMZ`.

## Preparação do Supabase

1. Configure `VITE_SUPABASE_URL` e `VITE_SUPABASE_PUBLISHABLE_KEY`.
2. Rode as migrations dentro da pasta [supabase/migrations](C:/Users/celul/Downloads/viabilidade/lead-genius-main/supabase/migrations).
3. Crie um usuário em `Authentication > Users` no Supabase.
4. Vincule o usuário como admin inserindo uma linha em `public.user_roles` com `role = 'admin'`.
5. Acesse `/admin`, envie o arquivo de cobertura e configure o WhatsApp.

## Arquivos de deploy já preparados

- [public/_redirects](C:/Users/celul/Downloads/viabilidade/lead-genius-main/public/_redirects): fallback de SPA para rotas como `/admin`
- [public/_headers](C:/Users/celul/Downloads/viabilidade/lead-genius-main/public/_headers): headers básicos de segurança
- [\.env.example](C:/Users/celul/Downloads/viabilidade/lead-genius-main/.env.example): modelo das variáveis
- [\.node-version](C:/Users/celul/Downloads/viabilidade/lead-genius-main/.node-version): versão recomendada do Node

## Subir no GitHub

1. Confira se o arquivo `.env` ficou apenas local.
2. Crie um repositório novo no GitHub.
3. No terminal local, dentro da pasta do projeto, rode:

```powershell
git init
git add .
git commit -m "Sistema de viabilidade de leads"
git branch -M main
git remote add origin URL_DO_SEU_REPOSITORIO
git push -u origin main
```

## Subir no Cloudflare Pages

1. Entre no Cloudflare.
2. Abra `Workers & Pages`.
3. Clique em `Create application`.
4. Escolha `Pages`.
5. Clique em `Connect to Git`.
6. Conecte sua conta GitHub.
7. Selecione o repositório do projeto.
8. Configure o build:
   - Framework preset: `Vite`
   - Build command: `npm run build`
   - Build output directory: `dist`
   - Root directory: deixe vazio, se o projeto estiver na raiz do repositório
9. Em `Environment variables`, cadastre:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_PUBLISHABLE_KEY`
   - `VITE_SUPABASE_PROJECT_ID`
10. Clique em `Save and Deploy`.

## Checklist final

- `.env` não foi enviado ao GitHub
- as migrations do Supabase foram aplicadas
- o usuário admin existe no Supabase Auth
- o usuário admin foi vinculado na tabela `public.user_roles`
- as variáveis do Cloudflare Pages foram cadastradas
- o formulário público abre
- a rota `/admin` abre corretamente
- o upload do `KML/KMZ` funciona

## Observação

Este ambiente atual não possui `node`, `npm` e `git` disponíveis no PATH, então eu não consegui executar o build localmente daqui. O projeto foi ajustado para Cloudflare Pages, mas a publicação final precisa ser feita na sua máquina ou direto pelo GitHub conectado ao Cloudflare.

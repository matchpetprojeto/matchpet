# 🐾 Abayomi — Plataforma de Adoção Responsável

> **"Um encontro precioso"**

Abayomi é uma plataforma digital que conecta animais resgatados a adotantes responsáveis,
usando uma tecnologia de **compatibilidade ("match")** que cruza o perfil do adotante com o
perfil de cada animal e gera uma pontuação de afinidade em porcentagem.

---

## 📂 Estrutura do projeto

| Arquivo | Descrição |
|---------|-----------|
| `index.html` | Landing page institucional com a identidade visual Abayomi |
| `app.html` | **Aplicação funcional (Fase 1)** — cadastro, triagem, match, painel de ONGs |
| `logo_abayomi.png` | Logotipo oficial da marca |
| `projeto_abayomi.pdf` | Documento de apresentação do projeto |

Para usar: abra `index.html` e clique em **"Acessar a plataforma"**, ou abra `app.html` diretamente.

---

## ✅ Fase 1 — MVP funcional (implementada)

A aplicação é um app **React** (via CDN, sem necessidade de build) que usa o
`localStorage` do navegador como banco de dados. Funcionalidades:

1. **Cadastro e login** com escolha de perfil: **Adotante** ou **ONG/Protetor**.
2. **Triagem inteligente do adotante** — questionário em 5 etapas (moradia, rotina,
   composição da casa, preferências e cuidados) que traça o perfil.
3. **Motor de match** — algoritmo com 7 critérios ponderados (tipo, porte × moradia,
   tempo sozinho × energia, crianças, outros animais, energia preferida e necessidades
   especiais × orçamento) que gera um score de **0 a 100%**.
4. **Página de resultados** — animais ordenados do maior para o menor match, com o
   percentual destacado em cada card.
5. **Painel da ONG** — cadastro detalhado de animais, gestão de status
   (disponível / em entrevista / adotado) e visualização dos adotantes interessados
   com seus percentuais de compatibilidade.
6. **Página de detalhes do animal** + fluxo **"Quero Adotar"** (encaminhamento de contato).

> ℹ️ Os dados são salvos localmente no navegador (`localStorage`, chaves com prefixo
> `abayomi_`). O app já vem com animais de exemplo para o match funcionar de imediato.

### 🎨 Identidade visual
Paleta âmbar/terracota: primária `#C0531E`, secundária `#F5A623`, fundo creme `#FBF4EC`,
texto marrom `#3A2415`. Fonte **Poppins**.

---

## 🗺️ Próximas fases (planejadas)

- **Fase 2:** Sistema de doações + campanhas de arrecadação.
- **Fase 3:** Acompanhamento pós-adoção (check-ins nos primeiros 90 dias).
- **Fase 4:** Marketplace de serviços + cupons + planos de assinatura para ONGs.

### Migração para produção
O protótipo usa `localStorage`. Para produção, recomenda-se um backend real
(Firebase, Supabase ou Node.js/PostgreSQL) para persistir usuários, perfis, animais e
interesses, além de autenticação segura e upload de imagens.

---

Abayomi © 2026 — Adoção responsável com tecnologia e amor.

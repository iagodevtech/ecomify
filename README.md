<img src="https://raw.githubusercontent.com/iagodevtech/Iagodevtech/readme/assets/projetos/ecomify.svg" width="100%" alt="Ecomify: loja virtual em Next.js com Supabase, Stripe e app mobile" />

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-14-22d3ee?style=for-the-badge&logo=nextdotjs&logoColor=0d1117" alt="Next.js 14" />
  <img src="https://img.shields.io/badge/app%20mobile-Expo-a855f7?style=for-the-badge&logo=expo&logoColor=white" alt="App mobile com Expo" />
  <img src="https://img.shields.io/github/last-commit/iagodevtech/ecomify/master?style=for-the-badge&color=30363d&label=%C3%BAltima%20altera%C3%A7%C3%A3o" alt="Última alteração" />
</p>

Loja virtual de tecnologia com visual futurista: catálogo, carrinho, checkout com Stripe, área do cliente e um app mobile em React Native que usa a mesma base no Supabase.

## ✨ O que tem

- **Loja:** catálogo com filtros e busca, carrinho persistente, lista de desejos, avaliações e comparador de produtos.
- **Checkout** com Stripe, cupons e cálculo de frete.
- **Área do cliente:** pedidos, perfil, programa de pontos e notificações.
- **Segurança da conta:** autenticação em dois fatores (TOTP com QR Code).
- **App mobile** (`mobile/`) com Expo: login com biometria, notificações push e sincronização com a loja.

## 🧰 Stack

| Camada | Tecnologias |
|---|---|
| Web | Next.js 14, React 18, TypeScript, Tailwind CSS, Framer Motion, React Query, Zod |
| Dados e login | Supabase: PostgreSQL, Auth e RLS |
| Pagamentos | Stripe |
| Mobile | React Native com Expo e React Navigation |
| Testes | Jest e Testing Library |

## 🚀 Como rodar

```bash
git clone https://github.com/iagodevtech/ecomify.git
cd ecomify
npm install
cp env.example .env.local
```

Preencha `.env.local` com as chaves de teste do Supabase e do Stripe. Depois, `npm run dev` abre em http://localhost:3000. O app mobile roda com `npm run mobile:dev`.

---

Feito por [Iago Alves Medeiros](https://github.com/iagodevtech) · [Cerne Labs](https://cernelabs.com.br)

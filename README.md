# GestãoRotas — Full Stack

Sistema de gestão de rotas técnicas CTDI do Brasil.

## Stack
- **Backend:** Node.js + Express + TypeScript + Firebase Admin + Socket.io + PDFKit
- **Frontend:** React 18 + Vite + TypeScript + Tailwind + Zustand + dnd-kit
- **Banco:** Firestore (estrutura atual mantida)
- **Deploy:** Backend → Render | Frontend → Vercel

## Setup rápido

### Backend
```bash
cd backend
cp .env.example .env   # preencher com Firebase Service Account
npm install
npm run dev            # http://localhost:3001
```

### Frontend
```bash
cd frontend
cp .env.example .env   # VITE_API_URL=http://localhost:3001
npm install
npm run dev            # http://localhost:5173
```

## Firebase Service Account
Console → Configurações → Contas de serviço → Gerar nova chave privada

## Deploy

### Backend → Render
- Build: `cd backend && npm install && npm run build`
- Start: `cd backend && npm start`
- Variáveis de ambiente: todas do `.env`

### Frontend → Vercel
- Root directory: `frontend`
- Build: `npm run build`
- `VITE_API_URL=https://sua-api.onrender.com`

## Funcionalidades implementadas
- ✅ Login com Firebase Auth + JWT próprio
- ✅ Quadro kanban com drag-and-drop em tempo real
- ✅ Cards com peças, valor, endereço
- ✅ Drawer completo (Dados, Pós-rota, Peças, Histórico)
- ✅ Campos: Faturado (Sim/Não), KM, TAT, Tipo de pagamento
- ✅ Modal Nova OS com auto-fill do histórico
- ✅ Romaneio CTDI em PDF real (PDFKit) com KM calculado
- ✅ Dashboard, Relatórios, Auditoria, Pendentes
- ✅ Técnicos, Auxiliares, Usuários, Tipos, Veículos, Calendário
- ✅ Busca de histórico de OS (±45 dias)
- ✅ Cálculo de KM via OpenRouteService
- ✅ Socket.io para tempo real

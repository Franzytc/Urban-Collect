# Urban Collect — Otimização Inteligente de Rotas de Coleta de Lixo

**Status do Projeto:** 🟢 MVP Funcional Concluído (3º Checkpoint — Entrega Final A3)

## Sobre o Projeto
O **Urban Collect** é uma plataforma de *Smart Waste Management* desenvolvida para resolver a ineficiência logística da coleta de resíduos urbanos. Por meio de sensores IoT (células de carga blindadas) instalados na base dos contêineres, banco de dados em tempo real (Firebase) e algoritmos de Inteligência Artificial em Java, o sistema substitui rotas fixas por roteirização dinâmica sob demanda.

### Objetivos Principais
- Reduzir os custos operacionais e os deslocamentos improdutivos na coleta de resíduos urbanos.
- Diminuir a emissão de CO₂ através da otimização dinâmica das rotas dos caminhões.
- Evitar o transbordo de lixo nas vias públicas priorizando automaticamente contêineres acima de 85% de capacidade.

---

## Integrantes da Equipe
- **Franz Yerson Torrez Cori** — RA: 125261532881
- **Pedro Henrique Lopes Carvalho** — RA: 1252619577

**Instituição:** Universidade Anhembi Morumbi — Projeto e Engenharia de Software (2026)  
**Professora:** Cassia Assis

---

## Links dos Artefatos e MVP
- **Protótipo Navegável (Figma):** https://www.figma.com/design/MZNWXoLOQ3pqfYdSw1w1Rd/Urban-collect?node-id=0-1&t=1VnP0JkKQJmKH81O-1
- **MVP — Aplicativo do Motorista (Lovable):** https://urban-bin-beacon.lovable.app/
- **MVP — Dashboard Web do Gestor (Lovable):** https://city-bin-beacon.lovable.app

---

## Como Acessar e Testar os Artefatos
1. **Protótipo no Figma:** Acesse o link do Figma acima para navegar pelas telas de login, mapa de rotas e alertas críticos de 95% desenvolvidos para o fluxo do motorista.
2. **Aplicativo do Motorista:** Abra a URL do aplicativo em um navegador web ou smartphone para visualizar o mapa com rota otimizada, níveis dos contêineres (30%, 70% e 95%) e o acionamento de recálculo de rota.
3. **Dashboard Web Operacional:** Acesse a URL do Dashboard em um computador para visualizar os indicadores (KPIs), o mapa geral da operação, a fila de prioridade da IA (>85%), os gráficos por setor e os logs em tempo real do Firebase. Utilize o botão **"Simular Evento IoT"** no topo da tela para testar a atualização dinâmica dos sensores.

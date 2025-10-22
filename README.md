# 🧾 MÓDULO 2: CONTADOR

📂 Estrutura de pastas:

frontend/
└── src/
    └── pages/
        └── Contador/
            ├── index.js
            ├── RelatoriosFiscais.jsx
            ├── ExportacaoSped.jsx
            └── LotesNFe.jsx

🔹 index.js
import React from "react";
import RelatoriosFiscais from "./RelatoriosFiscais";
import ExportacaoSped from "./ExportacaoSped";
import LotesNFe from "./LotesNFe";

export default function Contador() {
  return (
    <div className="page-container">
      <h1>🧾 Painel do Contador</h1>
      <p>
        Gere relatórios fiscais, exporte arquivos SPED e envie notas fiscais
        eletrônicas em lote para a contabilidade.
      </p>

      <RelatoriosFiscais />
      <hr style={{ margin: "20px 0" }} />
      <LotesNFe />
      <hr style={{ margin: "20px 0" }} />
      <ExportacaoSped />
    </div>
  );
}

🔹 RelatoriosFiscais.jsx
import React from "react";

export default function RelatoriosFiscais() {
  const relatorios = [
    { id: 1, nome: "Livro de Saídas", periodo: "Set/2025", status: "Gerado" },
    { id: 2, nome: "Livro de Entradas", periodo: "Set/2025", status: "Pendente" },
    { id: 3, nome: "DRE Mensal", periodo: "Ago/2025", status: "Gerado" },
  ];

  return (
    <section>
      <h2>📚 Relatórios Fiscais</h2>
      <table style={{ width: "100%", marginTop: 10, borderCollapse: "collapse" }}>
        <thead>
          <tr style={{ background: "#eee" }}>
            <th>Relatório</th>
            <th>Período</th>
            <th>Status</th>
          </tr>
        </thead>
        <tbody>
          {relatorios.map((r) => (
            <tr key={r.id} style={{ textAlign: "center", borderBottom: "1px solid #ddd" }}>
              <td>{r.nome}</td>
              <td>{r.periodo}</td>
              <td>{r.status}</td>
            </tr>
          ))}
        </tbody>
      </table>
    </section>
  );
}

🔹 LotesNFe.jsx
import React from "react";

export default function LotesNFe() {
  const lotes = [
    { id: 1, numero: "000145", data: "2025-10-15", qtdNotas: 8, status: "Transmitido" },
    { id: 2, numero: "000146", data: "2025-10-20", qtdNotas: 5, status: "Em processamento" },
  ];

  return (
    <section>
      <h2>🧮 Lotes de NF-e Enviados</h2>
      <table style={{ width: "100%", marginTop: 10, borderCollapse: "collapse" }}>
        <thead>
          <tr style={{ background: "#eee" }}>
            <th>Lote</th>
            <th>Data</th>
            <th>Notas</th>
            <th>Status</th>
          </tr>
        </thead>
        <tbody>
          {lotes.map((l) => (
            <tr key={l.id} style={{ textAlign: "center", borderBottom: "1px solid #ddd" }}>
              <td>{l.numero}</td>
              <td>{l.data}</td>
              <td>{l.qtdNotas}</td>
              <td>{l.status}</td>
            </tr>
          ))}
        </tbody>
      </table>
    </section>
  );
}

🔹 ExportacaoSped.jsx
import React from "react";

export default function ExportacaoSped() {
  const exportacoes = [
    { id: 1, tipo: "SPED Fiscal", mes: "Setembro/2025", arquivo: "sped_fiscal_set2025.txt" },
    { id: 2, tipo: "SPED Contábil", mes: "Agosto/2025", arquivo: "sped_contabil_ago2025.txt" },
  ];

  return (
    <section>
      <h2>📤 Exportação SPED</h2>
      <table style={{ width: "100%", marginTop: 10, borderCollapse: "collapse" }}>
        <thead>
          <tr style={{ background: "#eee" }}>
            <th>Tipo</th>
            <th>Mês</th>
            <th>Arquivo</th>
          </tr>
        </thead>
        <tbody>
          {exportacoes.map((e) => (
            <tr key={e.id} style={{ textAlign: "center", borderBottom: "1px solid #ddd" }}>
              <td>{e.tipo}</td>
              <td>{e.mes}</td>
              <td>
                <a href="#" style={{ color: "#007bff" }}>
                  {e.arquivo}
                </a>
              </td>
            </tr>
          ))}
        </tbody>
      </table>
    </section>
  );
}

🔹 Atualizar Sidebar

Verifique no seu Sidebar.js se já tem a linha:

<li><Link to="/contador">📄 Contador</Link></li>


Se não, adicione.

🔹 Atualizar rotas (App.js)

Adicione o import:

import Contador from "./pages/Contador";


E no Routes:

<Route path="/contador" element={<Contador />} />


✅ Agora seu módulo Contador estará aparecendo e funcionando, com tabelas simulando NF-e, SPED e relatórios fiscais.

import React, { useState, useEffect, useMemo, useCallback } from "react";
import {
  Package, Boxes, ArrowDownCircle, ArrowUpCircle, ClipboardList, BarChart3,
  Plus, Trash2, Pencil, Search, AlertTriangle, X, Download, Factory,
  TrendingUp, TrendingDown, Wallet, LayoutGrid
} from "lucide-react";

/* ---------- helpers ---------- */

const UNITS = ["dona", "kg", "g", "litr", "ml", "m", "m2", "m3", "quti", "rulon"];

const uid = () => Math.random().toString(36).slice(2, 10) + Date.now().toString(36);

const som = (n) =>
  (Math.round(Number(n) || 0)).toLocaleString("uz-UZ").replace(/,/g, " ") + " so'm";

const num = (n, unit) => {
  const v = Number(n) || 0;
  const s = Number.isInteger(v) ? v.toString() : v.toFixed(2);
  return unit ? `${s} ${unit}` : s;
};

const todayStr = () => new Date().toISOString().slice(0, 10);

const fmtDate = (d) => {
  const dt = new Date(d);
  return dt.toLocaleDateString("uz-UZ", { day: "2-digit", month: "2-digit", year: "numeric" });
};

async function loadKey(key, fallback) {
  try {
    const r = await window.storage.get(key, false);
    if (r && r.value) return JSON.parse(r.value);
    return fallback;
  } catch (e) {
    return fallback;
  }
}
async function saveKey(key, value) {
  try {
    await window.storage.set(key, JSON.stringify(value), false);
  } catch (e) {
    console.error("Saqlashda xatolik:", e);
  }
}

/* ---------- root ---------- */

export default function App() {
  const [ready, setReady] = useState(false);
  const [tab, setTab] = useState("dashboard");
  const [materials, setMaterials] = useState([]);
  const [products, setProducts] = useState([]);
  const [transactions, setTransactions] = useState([]);
  const [toast, setToast] = useState(null);

  useEffect(() => {
    (async () => {
      const [m, p, t] = await Promise.all([
        loadKey("srm:materials", []),
        loadKey("srm:products", []),
        loadKey("srm:transactions", []),
      ]);
      setMaterials(m);
      setProducts(p);
      setTransactions(t);
      setReady(true);
    })();
  }, []);

  useEffect(() => { if (ready) saveKey("srm:materials", materials); }, [materials, ready]);
  useEffect(() => { if (ready) saveKey("srm:products", products); }, [products, ready]);
  useEffect(() => { if (ready) saveKey("srm:transactions", transactions); }, [transactions, ready]);

  const showToast = useCallback((msg, kind = "ok") => {
    setToast({ msg, kind, id: uid() });
    setTimeout(() => setToast((t) => (t && t.msg === msg ? null : t)), 2600);
  }, []);

  const applyTransaction = useCallback((tx) => {
    const setList = tx.kind === "material" ? setMaterials : setProducts;
    setList((list) =>
      list.map((it) => {
        if (it.id !== tx.itemId) return it;
        const delta = tx.direction === "kirim" ? tx.quantity : -tx.quantity;
        return { ...it, stock: Math.max(0, Math.round((it.stock + delta) * 1000) / 1000) };
      })
    );
    setTransactions((list) => [tx, ...list]);
  }, []);

  const deleteItem = useCallback((kind, id) => {
    const setList = kind === "material" ? setMaterials : setProducts;
    setList((list) => list.filter((i) => i.id !== id));
  }, []);

  if (!ready) {
    return (
      <div style={{ ...S.app, alignItems: "center", justifyContent: "center", display: "flex", height: 420 }}>
        <div style={{ color: C.textMuted, fontFamily: F.mono, fontSize: 13 }}>Yuklanmoqda…</div>
      </div>
    );
  }

  return (
    <div style={S.app}>
      <GlobalStyle />
      <Header tab={tab} setTab={setTab} />
      <div style={S.body}>
        {tab === "dashboard" && (
          <Dashboard materials={materials} products={products} transactions={transactions} setTab={setTab} />
        )}
        {tab === "materials" && (
          <ItemsTab
            kind="material"
            title="Xom ashyo"
            icon={Package}
            items={materials}
            setItems={setMaterials}
            applyTransaction={applyTransaction}
            deleteItem={deleteItem}
            showToast={showToast}
          />
        )}
        {tab === "products" && (
          <ItemsTab
            kind="product"
            title="Tayyor mahsulot"
            icon={Boxes}
            items={products}
            setItems={setProducts}
            applyTransaction={applyTransaction}
            deleteItem={deleteItem}
            showToast={showToast}
          />
        )}
        {tab === "transactions" && (
          <TransactionsTab
            transactions={transactions}
            materials={materials}
            products={products}
          />
        )}
        {tab === "reports" && (
          <ReportsTab
            transactions={transactions}
            materials={materials}
            products={products}
          />
        )}
      </div>
      {toast && <Toast toast={toast} />}
    </div>
  );
}

/* ---------- design tokens ---------- */

const C = {
  bg: "#12161C",
  surface: "#181E26",
  surface2: "#1F2731",
  border: "#2A323D",
  borderStrong: "#39424F",
  textPrimary: "#E9ECF1",
  textSecondary: "#98A2B0",
  textMuted: "#616B79",
  amber: "#E0A339",
  amberDeep: "#B87F22",
  blue: "#5B9FE0",
  blueDeep: "#3B7BC2",
  rust: "#DD6C55",
  rustDeep: "#B84F3B",
  green: "#67B37C",
  greenDeep: "#4A9161",
  red: "#E2584A",
};

const F = {
  display: "'Space Grotesk', 'Archivo', system-ui, sans-serif",
  body: "'Inter', system-ui, sans-serif",
  mono: "'IBM Plex Mono', 'SF Mono', Consolas, monospace",
};

function GlobalStyle() {
  return (
    <style>{`
      @import url('https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@500;600;700&family=Inter:wght@400;500;600&family=IBM+Plex+Mono:wght@400;500;600&display=swap');
      * { box-sizing: border-box; }
      ::-webkit-scrollbar { width: 8px; height: 8px; }
      ::-webkit-scrollbar-thumb { background: ${C.borderStrong}; border-radius: 4px; }
      input, select { outline: none; }
      input:focus, select:focus { border-color: ${C.amber} !important; }
      button { cursor: pointer; }
    `}</style>
  );
}

const S = {
  app: {
    fontFamily: F.body,
    background: C.bg,
    color: C.textPrimary,
    borderRadius: 14,
    border: `1px solid ${C.border}`,
    overflow: "hidden",
    minHeight: 560,
    display: "flex",
    flexDirection: "column",
    width: "100%",
  },
  body: { padding: "20px 24px 28px", flex: 1 },
};

/* ---------- header / nav ---------- */

const NAV = [
  { id: "dashboard", label: "Bosh sahifa", icon: LayoutGrid },
  { id: "materials", label: "Xom ashyo", icon: Package },
  { id: "products", label: "Mahsulotlar", icon: Boxes },
  { id: "transactions", label: "Tranzaksiyalar", icon: ClipboardList },
  { id: "reports", label: "Hisobotlar", icon: BarChart3 },
];

function Header({ tab, setTab }) {
  return (
    <div
      style={{
        background: C.surface,
        borderBottom: `1px solid ${C.border}`,
        padding: "16px 24px 0",
      }}
    >
      <div style={{ display: "flex", alignItems: "center", gap: 10, marginBottom: 16 }}>
        <div
          style={{
            width: 34, height: 34, borderRadius: 8,
            background: C.amber, display: "flex", alignItems: "center", justifyContent: "center",
            flexShrink: 0,
          }}
        >
          <Factory size={19} color="#1A1300" strokeWidth={2.2} />
        </div>
        <div>
          <div style={{ fontFamily: F.display, fontWeight: 700, fontSize: 17, letterSpacing: -0.2 }}>
            OMBOR<span style={{ color: C.amber }}>·SRM</span>
          </div>
          <div style={{ fontSize: 11.5, color: C.textMuted, fontFamily: F.mono, marginTop: -1 }}>
            xom ashyo va mahsulot hisobi
          </div>
        </div>
      </div>
      <div style={{ display: "flex", gap: 4, overflowX: "auto" }}>
        {NAV.map((n) => {
          const Icon = n.icon;
          const active = tab === n.id;
          return (
            <button
              key={n.id}
              onClick={() => setTab(n.id)}
              style={{
                display: "flex", alignItems: "center", gap: 7,
                padding: "9px 14px",
                background: "transparent",
                border: "none",
                borderBottom: active ? `2px solid ${C.amber}` : "2px solid transparent",
                color: active ? C.textPrimary : C.textSecondary,
                fontFamily: F.body,
                fontWeight: 500,
                fontSize: 13.5,
                whiteSpace: "nowrap",
                transition: "color .15s",
              }}
            >
              <Icon size={15} strokeWidth={2} />
              {n.label}
            </button>
          );
        })}
      </div>
    </div>
  );
}

/* ---------- shared bits ---------- */

function Card({ children, style }) {
  return (
    <div
      style={{
        background: C.surface,
        border: `1px solid ${C.border}`,
        borderRadius: 12,
        padding: 16,
        ...style,
      }}
    >
      {children}
    </div>
  );
}

function MetricCard({ label, value, sub, icon: Icon, tone = "amber" }) {
  const toneColor = { amber: C.amber, blue: C.blue, rust: C.rust, green: C.green }[tone];
  return (
    <Card style={{ display: "flex", flexDirection: "column", gap: 8 }}>
      <div style={{ display: "flex", alignItems: "center", justifyContent: "space-between" }}>
        <span style={{ fontSize: 12, color: C.textMuted, fontFamily: F.mono, letterSpacing: 0.3 }}>
          {label.toUpperCase()}
        </span>
        <Icon size={16} color={toneColor} strokeWidth={2} />
      </div>
      <div style={{ fontFamily: F.display, fontWeight: 700, fontSize: 22 }}>{value}</div>
      {sub && <div style={{ fontSize: 12, color: C.textSecondary }}>{sub}</div>}
    </Card>
  );
}

function Stamp({ direction }) {
  const isIn = direction === "kirim";
  const color = isIn ? C.blue : C.rust;
  const Icon = isIn ? ArrowDownCircle : ArrowUpCircle;
  return (
    <span
      style={{
        display: "inline-flex", alignItems: "center", gap: 5,
        padding: "3px 9px", borderRadius: 20,
        border: `1px solid ${color}`,
        color, fontSize: 11.5, fontWeight: 600, fontFamily: F.mono,
        letterSpacing: 0.4, textTransform: "uppercase",
      }}
    >
      <Icon size={12} strokeWidth={2.4} />
      {isIn ? "kirim" : "chiqim"}
    </span>
  );
}

function EmptyState({ text, icon: Icon }) {
  return (
    <div
      style={{
        display: "flex", flexDirection: "column", alignItems: "center", justifyContent: "center",
        padding: "48px 20px", color: C.textMuted, gap: 10,
      }}
    >
      <Icon size={26} strokeWidth={1.6} />
      <div style={{ fontSize: 13.5 }}>{text}</div>
    </div>
  );
}

function Toast({ toast }) {
  const bad = toast.kind === "error";
  return (
    <div
      style={{
        position: "absolute", bottom: 18, left: "50%", transform: "translateX(-50%)",
        background: bad ? C.red : C.surface2,
        border: `1px solid ${bad ? C.red : C.borderStrong}`,
        color: C.textPrimary,
        padding: "9px 16px", borderRadius: 9, fontSize: 13, fontWeight: 500,
        boxShadow: "0 6px 18px rgba(0,0,0,0.35)", zIndex: 50,
      }}
    >
      {toast.msg}
    </div>
  );
}

function Field({ label, children }) {
  return (
    <label style={{ display: "flex", flexDirection: "column", gap: 5, fontSize: 12.5, color: C.textSecondary }}>
      {label}
      {children}
    </label>
  );
}

const inputStyle = {
  background: C.surface2,
  border: `1px solid ${C.border}`,
  borderRadius: 8,
  padding: "9px 10px",
  color: C.textPrimary,
  fontSize: 13.5,
  fontFamily: F.body,
  width: "100%",
};

function Modal({ title, onClose, children, width = 420 }) {
  return (
    <div
      style={{
        position: "absolute", inset: 0, background: "rgba(6,8,11,0.6)",
        display: "flex", alignItems: "center", justifyContent: "center",
        zIndex: 40, padding: 16, borderRadius: 14,
      }}
      onClick={onClose}
    >
      <div
        onClick={(e) => e.stopPropagation()}
        style={{
          background: C.surface2, border: `1px solid ${C.borderStrong}`, borderRadius: 12,
          width: "100%", maxWidth: width, padding: 20, maxHeight: "88%", overflowY: "auto",
        }}
      >
        <div style={{ display: "flex", alignItems: "center", justifyContent: "space-between", marginBottom: 16 }}>
          <div style={{ fontFamily: F.display, fontWeight: 700, fontSize: 15.5 }}>{title}</div>
          <button
            onClick={onClose}
            style={{ background: "transparent", border: "none", color: C.textMuted, padding: 4 }}
          >
            <X size={17} />
          </button>
        </div>
        {children}
      </div>
    </div>
  );
}

function Button({ children, onClick, tone = "default", type = "button", full, small }) {
  const styles = {
    default: { background: "transparent", border: `1px solid ${C.borderStrong}`, color: C.textPrimary },
    amber: { background: C.amber, border: `1px solid ${C.amber}`, color: "#1A1300" },
    danger: { background: "transparent", border: `1px solid ${C.rust}`, color: C.rust },
  }[tone];
  return (
    <button
      type={type}
      onClick={onClick}
      style={{
        ...styles,
        borderRadius: 8,
        padding: small ? "7px 11px" : "9px 15px",
        fontSize: small ? 12.5 : 13.5,
        fontWeight: 600,
        fontFamily: F.body,
        display: "inline-flex", alignItems: "center", justifyContent: "center", gap: 6,
        width: full ? "100%" : "auto",
      }}
    >
      {children}
    </button>
  );
}

/* ---------- dashboard ---------- */

function Dashboard({ materials, products, transactions, setTab }) {
  const materialsValue = materials.reduce((s, m) => s + m.stock * m.price, 0);
  const productsValue = products.reduce((s, p) => s + p.stock * p.price, 0);
  const lowStock = [...materials, ...products].filter((i) => i.stock <= i.minStock);
  const today = todayStr();
  const todaysTx = transactions.filter((t) => t.date === today);

  const recent = transactions.slice(0, 6);

  return (
    <div>
      <div
        style={{
          display: "grid",
          gridTemplateColumns: "repeat(auto-fit, minmax(150px, 1fr))",
          gap: 12,
          marginBottom: 20,
        }}
      >
        <MetricCard label="Xom ashyo qiymati" value={som(materialsValue)} icon={Package} tone="amber" />
        <MetricCard label="Mahsulot qiymati" value={som(productsValue)} icon={Boxes} tone="blue" />
        <MetricCard
          label="Kam qolgan pozitsiya"
          value={lowStock.length}
          sub={lowStock.length ? "e'tibor talab qiladi" : "hammasi yetarli"}
          icon={AlertTriangle}
          tone={lowStock.length ? "rust" : "green"}
        />
        <MetricCard label="Bugungi tranzaksiya" value={todaysTx.length} icon={ClipboardList} tone="green" />
      </div>

      <div style={{ display: "grid", gridTemplateColumns: "1.3fr 1fr", gap: 14 }}>
        <Card>
          <SectionTitle title="So'nggi tranzaksiyalar" onMore={() => setTab("transactions")} />
          {recent.length === 0 ? (
            <EmptyState text="Hali tranzaksiya yo'q" icon={ClipboardList} />
          ) : (
            <div style={{ display: "flex", flexDirection: "column", gap: 0 }}>
              {recent.map((t, i) => (
                <div
                  key={t.id}
                  style={{
                    display: "flex", alignItems: "center", justifyContent: "space-between",
                    padding: "10px 0",
                    borderTop: i === 0 ? "none" : `1px solid ${C.border}`,
                  }}
                >
                  <div style={{ display: "flex", alignItems: "center", gap: 10 }}>
                    <Stamp direction={t.direction} />
                    <div>
                      <div style={{ fontSize: 13, fontWeight: 500 }}>{t.itemName}</div>
                      <div style={{ fontSize: 11.5, color: C.textMuted, fontFamily: F.mono }}>
                        {fmtDate(t.date)}
                      </div>
                    </div>
                  </div>
                  <div style={{ textAlign: "right" }}>
                    <div style={{ fontFamily: F.mono, fontSize: 13, fontWeight: 500 }}>
                      {num(t.quantity, t.unit)}
                    </div>
                    <div style={{ fontSize: 11.5, color: C.textMuted }}>{som(t.total)}</div>
                  </div>
                </div>
              ))}
            </div>
          )}
        </Card>

        <Card>
          <SectionTitle title="Kam qolganlar" />
          {lowStock.length === 0 ? (
            <EmptyState text="Qoldiqlar me'yorida" icon={AlertTriangle} />
          ) : (
            <div style={{ display: "flex", flexDirection: "column", gap: 0 }}>
              {lowStock.slice(0, 8).map((it, i) => (
                <div
                  key={it.id}
                  style={{
                    display: "flex", alignItems: "center", justifyContent: "space-between",
                    padding: "9px 0",
                    borderTop: i === 0 ? "none" : `1px solid ${C.border}`,
                  }}
                >
                  <div style={{ fontSize: 13 }}>{it.name}</div>
                  <div style={{ fontFamily: F.mono, fontSize: 12.5, color: C.red, fontWeight: 500 }}>
                    {num(it.stock, it.unit)}
                  </div>
                </div>
              ))}
            </div>
          )}
        </Card>
      </div>
    </div>
  );
}

function SectionTitle({ title, onMore }) {
  return (
    <div style={{ display: "flex", alignItems: "center", justifyContent: "space-between", marginBottom: 10 }}>
      <div style={{ fontFamily: F.display, fontWeight: 600, fontSize: 14 }}>{title}</div>
      {onMore && (
        <button
          onClick={onMore}
          style={{ background: "transparent", border: "none", color: C.amber, fontSize: 12, fontWeight: 600 }}
        >
          barchasi →
        </button>
      )}
    </div>
  );
}

/* ---------- items tab (materials / products) ---------- */

function ItemsTab({ kind, title, icon: Icon, items, setItems, applyTransaction, deleteItem, showToast }) {
  const [query, setQuery] = useState("");
  const [editing, setEditing] = useState(null); // item being edited, or {} for new
  const [txItem, setTxItem] = useState(null); // item for kirim/chiqim modal
  const [confirmDelete, setConfirmDelete] = useState(null);

  const filtered = items.filter((i) => i.name.toLowerCase().includes(query.toLowerCase()));

  const saveItem = (data) => {
    if (data.id) {
      setItems((list) => list.map((i) => (i.id === data.id ? { ...i, ...data } : i)));
      showToast("O'zgarishlar saqlandi");
    } else {
      setItems((list) => [...list, { ...data, id: uid(), stock: data.stock || 0 }]);
      showToast(`${title} ro'yxatga qo'shildi`);
    }
    setEditing(null);
  };

  return (
    <div>
      <div style={{ display: "flex", alignItems: "center", gap: 10, marginBottom: 16, flexWrap: "wrap" }}>
        <div style={{ position: "relative", flex: 1, minWidth: 180 }}>
          <Search size={14} color={C.textMuted} style={{ position: "absolute", left: 10, top: 11 }} />
          <input
            style={{ ...inputStyle, paddingLeft: 30 }}
            placeholder={`${title} qidirish...`}
            value={query}
            onChange={(e) => setQuery(e.target.value)}
          />
        </div>
        <Button tone="amber" onClick={() => setEditing({})}>
          <Plus size={15} /> Yangi qo'shish
        </Button>
      </div>

      {filtered.length === 0 ? (
        <Card>
          <EmptyState text={items.length === 0 ? `${title} ro'yxati hali bo'sh` : "Hech narsa topilmadi"} icon={Icon} />
        </Card>
      ) : (
        <Card style={{ padding: 0, overflow: "hidden" }}>
          <div style={{ overflowX: "auto" }}>
            <table style={{ width: "100%", borderCollapse: "collapse", fontSize: 13 }}>
              <thead>
                <tr style={{ background: C.surface2 }}>
                  {["Nomi", "Qoldiq", "Min. me'yor", "Narxi", "Qiymati", ""].map((h, idx) => (
                    <th
                      key={h + idx}
                      style={{
                        textAlign: idx === 0 ? "left" : "right",
                        padding: "10px 14px",
                        color: C.textMuted,
                        fontFamily: F.mono,
                        fontSize: 11,
                        letterSpacing: 0.4,
                        fontWeight: 500,
                        borderBottom: `1px solid ${C.border}`,
                      }}
                    >
                      {h.toUpperCase()}
                    </th>
                  ))}
                </tr>
              </thead>
              <tbody>
                {filtered.map((it) => {
                  const low = it.stock <= it.minStock;
                  return (
                    <tr key={it.id} style={{ borderBottom: `1px solid ${C.border}` }}>
                      <td style={{ padding: "11px 14px" }}>
                        <div style={{ fontWeight: 500 }}>{it.name}</div>
                        {it.category && (
                          <div style={{ fontSize: 11.5, color: C.textMuted }}>{it.category}</div>
                        )}
                      </td>
                      <td style={{ padding: "11px 14px", textAlign: "right", fontFamily: F.mono, color: low ? C.red : C.textPrimary }}>
                        {num(it.stock, it.unit)}
                      </td>
                      <td style={{ padding: "11px 14px", textAlign: "right", fontFamily: F.mono, color: C.textMuted }}>
                        {num(it.minStock, it.unit)}
                      </td>
                      <td style={{ padding: "11px 14px", textAlign: "right", fontFamily: F.mono }}>
                        {som(it.price)}
                      </td>
                      <td style={{ padding: "11px 14px", textAlign: "right", fontFamily: F.mono, fontWeight: 500 }}>
                        {som(it.stock * it.price)}
                      </td>
                      <td style={{ padding: "11px 14px" }}>
                        <div style={{ display: "flex", gap: 5, justifyContent: "flex-end" }}>
                          <IconBtn tone="blue" title="Kirim" onClick={() => setTxItem({ item: it, direction: "kirim" })}>
                            <ArrowDownCircle size={15} />
                          </IconBtn>
                          <IconBtn tone="rust" title="Chiqim" onClick={() => setTxItem({ item: it, direction: "chiqim" })}>
                            <ArrowUpCircle size={15} />
                          </IconBtn>
                          <IconBtn title="Tahrirlash" onClick={() => setEditing(it)}>
                            <Pencil size={14} />
                          </IconBtn>
                          <IconBtn title="O'chirish" tone="rust" onClick={() => setConfirmDelete(it)}>
                            <Trash2 size={14} />
                          </IconBtn>
                        </div>
                      </td>
                    </tr>
                  );
                })}
              </tbody>
            </table>
          </div>
        </Card>
      )}

      {editing && (
        <ItemFormModal
          item={editing}
          onClose={() => setEditing(null)}
          onSave={saveItem}
          title={editing.id ? `${title}ni tahrirlash` : `Yangi ${title.toLowerCase()}`}
        />
      )}

      {txItem && (
        <TxModal
          item={txItem.item}
          direction={txItem.direction}
          itemKind={kind}
          onClose={() => setTxItem(null)}
          onSubmit={(tx) => {
            if (tx.direction === "chiqim" && tx.quantity > txItem.item.stock) {
              showToast("Qoldiqdan ko'p miqdor kiritildi", "error");
              return;
            }
            applyTransaction(tx);
            showToast(tx.direction === "kirim" ? "Kirim qo'shildi" : "Chiqim qo'shildi");
            setTxItem(null);
          }}
        />
      )}

      {confirmDelete && (
        <Modal title="O'chirishni tasdiqlang" onClose={() => setConfirmDelete(null)} width={360}>
          <div style={{ fontSize: 13.5, color: C.textSecondary, marginBottom: 16 }}>
            "{confirmDelete.name}" ro'yxatdan butunlay o'chiriladi. Bu amalni bekor qilib bo'lmaydi.
          </div>
          <div style={{ display: "flex", gap: 8 }}>
            <Button full onClick={() => setConfirmDelete(null)}>Bekor qilish</Button>
            <Button
              full
              tone="danger"
              onClick={() => {
                deleteItem(kind, confirmDelete.id);
                showToast("O'chirildi");
                setConfirmDelete(null);
              }}
            >
              O'chirish
            </Button>
          </div>
        </Modal>
      )}
    </div>
  );
}

function IconBtn({ children, onClick, tone, title }) {
  const color = tone === "blue" ? C.blue : tone === "rust" ? C.rust : C.textSecondary;
  return (
    <button
      onClick={onClick}
      title={title}
      style={{
        background: "transparent", border: `1px solid ${C.border}`, borderRadius: 7,
        width: 28, height: 28, display: "flex", alignItems: "center", justifyContent: "center",
        color,
      }}
    >
      {children}
    </button>
  );
}

function ItemFormModal({ item, onClose, onSave, title }) {
  const [form, setForm] = useState({
    id: item.id || null,
    name: item.name || "",
    unit: item.unit || "dona",
    stock: item.stock ?? 0,
    minStock: item.minStock ?? 0,
    price: item.price ?? 0,
    category: item.category || "",
  });
  const [error, setError] = useState("");

  const set = (k) => (e) => setForm((f) => ({ ...f, [k]: e.target.value }));

  const submit = () => {
    if (!form.name.trim()) { setError("Nomini kiriting"); return; }
    onSave({
      ...form,
      stock: Number(form.stock) || 0,
      minStock: Number(form.minStock) || 0,
      price: Number(form.price) || 0,
    });
  };

  return (
    <Modal title={title} onClose={onClose}>
      <div style={{ display: "flex", flexDirection: "column", gap: 12 }}>
        <Field label="Nomi">
          <input style={inputStyle} value={form.name} onChange={set("name")} placeholder="masalan, G'isht" />
        </Field>
        <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 10 }}>
          <Field label="O'lchov birligi">
            <select style={inputStyle} value={form.unit} onChange={set("unit")}>
              {UNITS.map((u) => <option key={u} value={u}>{u}</option>)}
            </select>
          </Field>
          <Field label="Kategoriya (ixtiyoriy)">
            <input style={inputStyle} value={form.category} onChange={set("category")} placeholder="masalan, Beton" />
          </Field>
        </div>
        <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 10 }}>
          {!item.id && (
            <Field label="Boshlang'ich qoldiq">
              <input style={inputStyle} type="number" min="0" value={form.stock} onChange={set("stock")} />
            </Field>
          )}
          <Field label="Minimal me'yor">
            <input style={inputStyle} type="number" min="0" value={form.minStock} onChange={set("minStock")} />
          </Field>
        </div>
        <Field label="Narxi (birlik uchun, so'm)">
          <input style={inputStyle} type="number" min="0" value={form.price} onChange={set("price")} />
        </Field>
        {error && <div style={{ color: C.red, fontSize: 12.5 }}>{error}</div>}
        <Button tone="amber" full onClick={submit}>Saqlash</Button>
      </div>
    </Modal>
  );
}

function TxModal({ item, direction, itemKind, onClose, onSubmit }) {
  const [quantity, setQuantity] = useState("");
  const [price, setPrice] = useState(item.price);
  const [date, setDate] = useState(todayStr());
  const [note, setNote] = useState("");
  const [error, setError] = useState("");
  const isIn = direction === "kirim";

  const submit = () => {
    const q = Number(quantity);
    if (!q || q <= 0) { setError("To'g'ri miqdor kiriting"); return; }
    onSubmit({
      id: uid(),
      kind: itemKind,
      itemId: item.id,
      itemName: item.name,
      unit: item.unit,
      direction,
      quantity: q,
      price: Number(price) || 0,
      total: q * (Number(price) || 0),
      date,
      note,
    });
  };

  return (
    <Modal title={`${item.name} — ${isIn ? "kirim" : "chiqim"}`} onClose={onClose} width={380}>
      <div style={{ display: "flex", flexDirection: "column", gap: 12 }}>
        <div style={{ display: "flex", justifyContent: "space-between", fontSize: 12.5, color: C.textSecondary }}>
          <span>Joriy qoldiq</span>
          <span style={{ fontFamily: F.mono, color: C.textPrimary }}>{num(item.stock, item.unit)}</span>
        </div>
        <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 10 }}>
          <Field label={`Miqdor (${item.unit})`}>
            <input style={inputStyle} type="number" min="0" value={quantity} onChange={(e) => setQuantity(e.target.value)} placeholder="0" />
          </Field>
          <Field label="Narxi (so'm)">
            <input style={inputStyle} type="number" min="0" value={price} onChange={(e) => setPrice(e.target.value)} />
          </Field>
        </div>
        <Field label="Sana">
          <input style={inputStyle} type="date" value={date} onChange={(e) => setDate(e.target.value)} />
        </Field>
        <Field label="Izoh (ixtiyoriy)">
          <input style={inputStyle} value={note} onChange={(e) => setNote(e.target.value)} placeholder="masalan, yetkazib beruvchi nomi" />
        </Field>
        {error && <div style={{ color: C.red, fontSize: 12.5 }}>{error}</div>}
        <Button tone="amber" full onClick={submit}>
          {isIn ? "Kirimni qo'shish" : "Chiqimni qo'shish"}
        </Button>
      </div>
    </Modal>
  );
}

/* ---------- transactions tab ---------- */

function TransactionsTab({ transactions, materials, products }) {
  const [filter, setFilter] = useState("all");
  const [query, setQuery] = useState("");

  const filtered = transactions.filter((t) => {
    if (filter !== "all" && t.direction !== filter) return false;
    if (query && !t.itemName.toLowerCase().includes(query.toLowerCase())) return false;
    return true;
  });

  return (
    <div>
      <div style={{ display: "flex", gap: 10, marginBottom: 16, flexWrap: "wrap" }}>
        <div style={{ position: "relative", flex: 1, minWidth: 180 }}>
          <Search size={14} color={C.textMuted} style={{ position: "absolute", left: 10, top: 11 }} />
          <input
            style={{ ...inputStyle, paddingLeft: 30 }}
            placeholder="Nomi bo'yicha qidirish..."
            value={query}
            onChange={(e) => setQuery(e.target.value)}
          />
        </div>
        <div style={{ display: "flex", gap: 6 }}>
          {[["all", "Barchasi"], ["kirim", "Kirim"], ["chiqim", "Chiqim"]].map(([v, l]) => (
            <button
              key={v}
              onClick={() => setFilter(v)}
              style={{
                padding: "8px 13px", borderRadius: 8, fontSize: 12.5, fontWeight: 600,
                border: `1px solid ${filter === v ? C.amber : C.border}`,
                background: filter === v ? "rgba(224,163,57,0.12)" : "transparent",
                color: filter === v ? C.amber : C.textSecondary,
              }}
            >
              {l}
            </button>
          ))}
        </div>
      </div>

      {filtered.length === 0 ? (
        <Card><EmptyState text="Tranzaksiyalar topilmadi" icon={ClipboardList} /></Card>
      ) : (
        <Card style={{ padding: 0 }}>
          <div style={{ overflowX: "auto" }}>
            <table style={{ width: "100%", borderCollapse: "collapse", fontSize: 13 }}>
              <thead>
                <tr style={{ background: C.surface2 }}>
                  {["Sana", "Mahsulot", "Turi", "Miqdor", "Narx", "Summa", "Izoh"].map((h, i) => (
                    <th key={h} style={{
                      textAlign: i >= 3 ? "right" : "left", padding: "10px 14px", color: C.textMuted,
                      fontFamily: F.mono, fontSize: 11, fontWeight: 500, borderBottom: `1px solid ${C.border}`,
                    }}>{h.toUpperCase()}</th>
                  ))}
                </tr>
              </thead>
              <tbody>
                {filtered.map((t) => (
                  <tr key={t.id} style={{ borderBottom: `1px solid ${C.border}` }}>
                    <td style={{ padding: "10px 14px", fontFamily: F.mono, color: C.textMuted, fontSize: 12.5 }}>{fmtDate(t.date)}</td>
                    <td style={{ padding: "10px 14px", fontWeight: 500 }}>{t.itemName}</td>
                    <td style={{ padding: "10px 14px" }}><Stamp direction={t.direction} /></td>
                    <td style={{ padding: "10px 14px", textAlign: "right", fontFamily: F.mono }}>{num(t.quantity, t.unit)}</td>
                    <td style={{ padding: "10px 14px", textAlign: "right", fontFamily: F.mono, color: C.textMuted }}>{som(t.price)}</td>
                    <td style={{ padding: "10px 14px", textAlign: "right", fontFamily: F.mono, fontWeight: 500 }}>{som(t.total)}</td>
                    <td style={{ padding: "10px 14px", color: C.textMuted, fontSize: 12.5 }}>{t.note || "—"}</td>
                  </tr>
                ))}
              </tbody>
            </table>
          </div>
        </Card>
      )}
    </div>
  );
}

/* ---------- reports tab ---------- */

function ReportsTab({ transactions, materials, products }) {
  const [from, setFrom] = useState(() => {
    const d = new Date();
    d.setDate(d.getDate() - 30);
    return d.toISOString().slice(0, 10);
  });
  const [to, setTo] = useState(todayStr());

  const inRange = transactions.filter((t) => t.date >= from && t.date <= to);
  const kirimTotal = inRange.filter((t) => t.direction === "kirim").reduce((s, t) => s + t.total, 0);
  const chiqimTotal = inRange.filter((t) => t.direction === "chiqim").reduce((s, t) => s + t.total, 0);

  const byItem = useMemo(() => {
    const map = {};
    inRange.forEach((t) => {
      if (!map[t.itemName]) map[t.itemName] = { name: t.itemName, unit: t.unit, kirim: 0, chiqim: 0, kirimSum: 0, chiqimSum: 0 };
      if (t.direction === "kirim") { map[t.itemName].kirim += t.quantity; map[t.itemName].kirimSum += t.total; }
      else { map[t.itemName].chiqim += t.quantity; map[t.itemName].chiqimSum += t.total; }
    });
    return Object.values(map).sort((a, b) => (b.kirimSum + b.chiqimSum) - (a.kirimSum + a.chiqimSum));
  }, [inRange]);

  const downloadCsv = () => {
    const header = ["Sana", "Mahsulot", "Turi", "Miqdor", "Birlik", "Narx", "Summa", "Izoh"];
    const rows = inRange.map((t) => [t.date, t.itemName, t.direction, t.quantity, t.unit, t.price, t.total, t.note || ""]);
    const csv = [header, ...rows].map((r) => r.map((c) => `"${String(c).replace(/"/g, '""')}"`).join(",")).join("\n");
    const blob = new Blob(["\uFEFF" + csv], { type: "text/csv;charset=utf-8;" });
    const url = URL.createObjectURL(blob);
    const a = document.createElement("a");
    a.href = url;
    a.download = `hisobot_${from}_${to}.csv`;
    a.click();
    URL.revokeObjectURL(url);
  };

  return (
    <div>
      <div style={{ display: "flex", gap: 10, alignItems: "flex-end", flexWrap: "wrap", marginBottom: 18 }}>
        <Field label="Boshlanish sanasi">
          <input style={inputStyle} type="date" value={from} onChange={(e) => setFrom(e.target.value)} />
        </Field>
        <Field label="Tugash sanasi">
          <input style={inputStyle} type="date" value={to} onChange={(e) => setTo(e.target.value)} />
        </Field>
        <Button onClick={downloadCsv}><Download size={14} /> CSV yuklab olish</Button>
      </div>

      <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fit, minmax(150px, 1fr))", gap: 12, marginBottom: 18 }}>
        <MetricCard label="Kirim summasi" value={som(kirimTotal)} icon={TrendingDown} tone="blue" />
        <MetricCard label="Chiqim summasi" value={som(chiqimTotal)} icon={TrendingUp} tone="rust" />
        <MetricCard
          label="Balans"
          value={som(kirimTotal - chiqimTotal)}
          icon={Wallet}
          tone={kirimTotal - chiqimTotal >= 0 ? "green" : "rust"}
        />
        <MetricCard label="Tranzaksiyalar" value={inRange.length} icon={ClipboardList} tone="amber" />
      </div>

      <Card style={{ padding: 0 }}>
        <div style={{ padding: "14px 16px 4px" }}>
          <div style={{ fontFamily: F.display, fontWeight: 600, fontSize: 14 }}>Mahsulotlar kesimida</div>
        </div>
        {byItem.length === 0 ? (
          <EmptyState text="Bu davrda tranzaksiya yo'q" icon={BarChart3} />
        ) : (
          <div style={{ overflowX: "auto" }}>
            <table style={{ width: "100%", borderCollapse: "collapse", fontSize: 13 }}>
              <thead>
                <tr style={{ background: C.surface2 }}>
                  {["Nomi", "Kirim miqdori", "Kirim summasi", "Chiqim miqdori", "Chiqim summasi"].map((h, i) => (
                    <th key={h} style={{
                      textAlign: i === 0 ? "left" : "right", padding: "10px 14px", color: C.textMuted,
                      fontFamily: F.mono, fontSize: 11, fontWeight: 500, borderBottom: `1px solid ${C.border}`,
                    }}>{h.toUpperCase()}</th>
                  ))}
                </tr>
              </thead>
              <tbody>
                {byItem.map((r) => (
                  <tr key={r.name} style={{ borderBottom: `1px solid ${C.border}` }}>
                    <td style={{ padding: "10px 14px", fontWeight: 500 }}>{r.name}</td>
                    <td style={{ padding: "10px 14px", textAlign: "right", fontFamily: F.mono, color: C.blue }}>{num(r.kirim, r.unit)}</td>
                    <td style={{ padding: "10px 14px", textAlign: "right", fontFamily: F.mono }}>{som(r.kirimSum)}</td>
                    <td style={{ padding: "10px 14px", textAlign: "right", fontFamily: F.mono, color: C.rust }}>{num(r.chiqim, r.unit)}</td>
                    <td style={{ padding: "10px 14px", textAlign: "right", fontFamily: F.mono }}>{som(r.chiqimSum)}</td>
                  </tr>
                ))}
              </tbody>
            </table>
          </div>
        )}
      </Card>
    </div>
  );
}

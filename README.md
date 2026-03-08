import { useState, useEffect, useMemo, useRef } from "react";
import {
  AreaChart, Area, LineChart, Line, XAxis, YAxis, CartesianGrid,
  Tooltip, ResponsiveContainer, PieChart, Pie, Cell,
} from "recharts";

/* ─────────────────────────────────────────────────────────────────────────────
   CHART DATA ENGINE — deterministic per ticker+timeframe
───────────────────────────────────────────────────────────────────────────── */
function generateData(basePrice, timeframe, tickerSeed) {
  const configs = {
    "1H":  { points: 60,  interval: 1,   unit: "m",  volatility: 0.0007 },
    "24H": { points: 96,  interval: 15,  unit: "h",  volatility: 0.0014 },
    "7J":  { points: 84,  interval: 120, unit: "h",  volatility: 0.0028 },
    "YTD": { points: 180, interval: 48,  unit: "d",  volatility: 0.005  },
    "1AN": { points: 252, interval: 24,  unit: "d",  volatility: 0.007  },
  };
  const cfg = configs[timeframe] || configs["24H"];
  const { points, interval, unit, volatility } = cfg;

  let seed = tickerSeed + timeframe.charCodeAt(0) * 997;
  const rand = () => {
    seed = (seed * 1664525 + 1013904223) & 0xffffffff;
    return (seed >>> 0) / 0xffffffff;
  };

  const data = [];
  let price = basePrice * (1 - volatility * points * 0.35);

  for (let i = 0; i < points; i++) {
    price *= 1 + (rand() - 0.487) * volatility;
    let label;
    const now = new Date();
    if (unit === "m") {
      label = i === points - 1 ? "Now" : `-${(points - 1 - i) * interval}m`;
    } else if (unit === "h" && timeframe === "24H") {
      const d = new Date(now - (points - 1 - i) * interval * 60000);
      label = `${d.getHours().toString().padStart(2,"0")}:${d.getMinutes().toString().padStart(2,"0")}`;
    } else if (unit === "h") {
      const d = new Date(now - (points - 1 - i) * interval * 60000);
      label = `${d.getDate()}/${d.getMonth() + 1}`;
    } else {
      const d = new Date(now - (points - 1 - i) * interval * 3600000);
      label = `${d.getDate()}/${d.getMonth() + 1}`;
    }
    data.push({ label, price: +price.toFixed(2) });
  }
  data[data.length - 1].price = basePrice;
  return data;
}

/* ─────────────────────────────────────────────────────────────────────────────
   ASSET DATABASE
───────────────────────────────────────────────────────────────────────────── */
const ASSETS = {
  SPY: {
    name: "S&P 500 ETF", type: "ETF", sector: "Equity", seed: 5421,
    price: 542.18,
    changes: { "1H": 0.32, "24H": 1.24, "7J": -0.87, "YTD": 14.2, "1AN": 22.4 },
    sentiment: 72,
    allocation: [{ name: "Actions", v: 99 }, { name: "Cash", v: 1 }],
    geo: [{ name: "USA", v: 85 }, { name: "Europe", v: 8 }, { name: "Asie", v: 7 }],
    cap: [{ name: "Large Cap", v: 84 }, { name: "Mid Cap", v: 13 }, { name: "Small Cap", v: 3 }],
    desc: "Réplique l'indice S&P 500, regroupant les 500 plus grandes entreprises cotées aux États-Unis. Référence mondiale pour la performance des actions américaines à grande capitalisation.",
  },
  QQQ: {
    name: "Nasdaq 100 ETF", type: "ETF", sector: "Equity", seed: 4713,
    price: 471.33,
    changes: { "1H": 0.54, "24H": 1.87, "7J": 1.12, "YTD": 18.9, "1AN": 31.2 },
    sentiment: 81,
    allocation: [{ name: "Actions", v: 99.5 }, { name: "Cash", v: 0.5 }],
    geo: [{ name: "USA", v: 92 }, { name: "Global", v: 8 }],
    cap: [{ name: "Large Cap", v: 95 }, { name: "Mid Cap", v: 5 }],
    desc: "Suit les 100 plus grandes sociétés non-financières du Nasdaq. Fortement concentré sur la technologie avec Apple, Microsoft et Nvidia comme positions principales.",
  },
  AGG: {
    name: "US Aggregate Bond", type: "Bond", sector: "Bond", seed: 9644,
    price: 96.44,
    changes: { "1H": -0.08, "24H": -0.31, "7J": 0.21, "YTD": -1.1, "1AN": 2.3 },
    sentiment: 42,
    allocation: [{ name: "Obligations", v: 97 }, { name: "Cash", v: 3 }],
    geo: [{ name: "USA", v: 100 }],
    cap: [],
    desc: "Suit l'ensemble du marché obligataire américain. Inclut obligations d'État, d'entreprises investment grade et titres adossés à des actifs hypothécaires.",
    duration: 6.2, creditQuality: "AA",
  },
  GLD: {
    name: "Gold ETF (SPDR)", type: "Commodity", sector: "Commodity", seed: 2187,
    price: 218.76,
    changes: { "1H": 0.11, "24H": 0.63, "7J": 2.14, "YTD": 16.3, "1AN": 28.7 },
    sentiment: 68,
    allocation: [{ name: "Or Physique", v: 100 }],
    geo: [{ name: "Global", v: 100 }],
    cap: [],
    desc: "Réplique le cours spot de l'or physique stocké dans des coffres sécurisés. Valeur refuge par excellence en période d'incertitude macroéconomique.",
  },
  BTC: {
    name: "Bitcoin", type: "Crypto", sector: "Crypto", seed: 6742,
    price: 67420.0,
    changes: { "1H": -1.23, "24H": 2.87, "7J": -4.21, "YTD": 51.3, "1AN": 142.8 },
    sentiment: 59,
    allocation: [{ name: "Crypto", v: 100 }],
    geo: [{ name: "Global", v: 100 }],
    cap: [],
    desc: "Première cryptomonnaie décentralisée. Offre numérique limité à 21 millions d'unités, considéré comme réserve de valeur et couverture contre la dévaluation monétaire.",
  },
  VWO: {
    name: "Emerging Markets ETF", type: "ETF", sector: "Equity", seed: 4321,
    price: 43.21,
    changes: { "1H": 0.18, "24H": -0.42, "7J": 1.33, "YTD": 7.8, "1AN": 11.2 },
    sentiment: 51,
    allocation: [{ name: "Actions", v: 97 }, { name: "Cash", v: 3 }],
    geo: [{ name: "Chine", v: 29 }, { name: "Inde", v: 21 }, { name: "Brésil", v: 9 }, { name: "Autres", v: 41 }],
    cap: [{ name: "Large Cap", v: 68 }, { name: "Mid Cap", v: 25 }, { name: "Small Cap", v: 7 }],
    desc: "Exposition diversifiée aux marchés émergents d'Asie, d'Amérique latine et d'Europe de l'Est. Idéal pour capter la croissance économique mondiale hors pays développés.",
  },
};

/* ─────────────────────────────────────────────────────────────────────────────
   NEWS with real URLs
───────────────────────────────────────────────────────────────────────────── */
const NEWS = [
  { id: 1, time: "09:32", tag: "Market Mover", impact: "bullish", asset: "SPY, AGG",
    title: "Fed signals potential rate cut in Q4 2025",
    excerpt: "Jerome Powell hints at monetary easing if inflation continues its downward trend toward the 2% target.",
    source: "Reuters", url: "https://www.reuters.com/markets/us/" },
  { id: 2, time: "08:15", tag: "Breaking", impact: "bullish", asset: "QQQ",
    title: "Nvidia Q2 earnings beat estimates by 18%",
    excerpt: "Revenue surged to $30.04B driven by explosive AI chip demand from hyperscalers worldwide.",
    source: "Bloomberg", url: "https://www.bloomberg.com/markets/" },
  { id: 3, time: "07:44", tag: "Market Mover", impact: "bullish", asset: "GLD",
    title: "Gold rallies on renewed geopolitical tensions in the Middle East",
    excerpt: "Safe-haven demand surges; spot gold up 1.2% in the Asian session as conflicts escalate.",
    source: "Financial Times", url: "https://www.ft.com/markets" },
  { id: 4, time: "06:58", tag: "Alert", impact: "bearish", asset: "BTC",
    title: "Bitcoin flash crash triggers $420M in liquidations",
    excerpt: "A cascade of long liquidations wiped $420M in under 30 minutes as price pierced the $65K support.",
    source: "CoinDesk", url: "https://www.coindesk.com/markets/" },
  { id: 5, time: "06:12", tag: "Market Mover", impact: "bearish", asset: "VWO",
    title: "China Q2 GDP misses consensus at 4.7% vs 5.1% expected",
    excerpt: "Growth below forecast raises concerns over global demand slowdown and emerging market outlook.",
    source: "Wall Street Journal", url: "https://www.wsj.com/economy/" },
  { id: 6, time: "05:30", tag: "Data", impact: "neutral", asset: "SPY, AGG",
    title: "US initial jobless claims rise slightly to 238K",
    excerpt: "Claims slightly above consensus signal mild labor market softening; dollar weakens modestly.",
    source: "CNBC", url: "https://www.cnbc.com/economy/" },
];

const BRIEFING = `Les marchés américains terminent en légère hausse, portés par des résultats tech solides et un discours Fed accommodant. Le dollar recule face à l'euro (−0.3%), soutenant les marchés émergents en début de semaine.

L'or progresse dans un contexte de tensions géopolitiques persistantes au Moyen-Orient, tandis que Bitcoin consolide après une forte volatilité nocturne. Le pétrole reste stable malgré les perturbations logistiques en mer Rouge.

À surveiller aujourd'hui : publication des minutes du FOMC à 14h00 ET, PMI services zone euro à 10h00 CET, et résultats trimestriels attendus de plusieurs poids lourds du S&P 500.`;

/* ─────────────────────────────────────────────────────────────────────────────
   DESIGN TOKENS
───────────────────────────────────────────────────────────────────────────── */
const C = {
  bg:        "#05090f",
  surface:   "#080e1b",
  surfaceAlt:"#0c1424",
  border:    "#111c2e",
  borderAlt: "#1a2740",
  text:      "#e8edf5",
  textMuted: "#4a607a",
  textDim:   "#2a3a50",
  blue:      "#3b82f6",
  green:     "#10b981",
  red:       "#ef4444",
  amber:     "#f59e0b",
  purple:    "#8b5cf6",
  cyan:      "#06b6d4",
};

const PIE_COLORS = [C.blue, C.green, C.amber, C.red, C.purple, C.cyan];
const TIMEFRAMES  = ["1H", "24H", "7J", "YTD", "1AN"];

const chgColor = (v) => v > 0 ? C.green : v < 0 ? C.red : C.textMuted;
const sentColor = (s) => s > 65 ? C.green : s < 40 ? C.red : C.amber;
const impColor  = (i) => ({ bullish: C.green, bearish: C.red, neutral: C.textMuted }[i] || C.textMuted);

const fmtPrice = (v, isBTC) =>
  isBTC ? `$${v.toLocaleString("en-US", { maximumFractionDigits: 0 })}` : `$${v.toFixed(2)}`;

/* ─────────────────────────────────────────────────────────────────────────────
   CHART TOOLTIP
───────────────────────────────────────────────────────────────────────────── */
function ChartTooltip({ active, payload, label, isBTC }) {
  if (!active || !payload?.length) return null;
  return (
    <div style={{ background: C.surfaceAlt, border: `1px solid ${C.borderAlt}`, borderRadius: 8, padding: "8px 14px", boxShadow: "0 8px 32px #00000080" }}>
      <div style={{ fontSize: 10, color: C.textMuted, marginBottom: 3 }}>{label}</div>
      <div style={{ fontSize: 15, fontWeight: 700, color: C.text, fontFamily: "monospace" }}>{fmtPrice(payload[0].value, isBTC)}</div>
    </div>
  );
}

/* ─────────────────────────────────────────────────────────────────────────────
   MAIN CHART — data updates per timeframe selection
───────────────────────────────────────────────────────────────────────────── */
function AssetChart({ ticker }) {
  const [tf, setTf] = useState("24H");
  const asset = ASSETS[ticker];
  const isBTC = ticker === "BTC";
  const chg   = asset.changes[tf] ?? 0;
  const isUp  = chg >= 0;
  const color  = isUp ? C.green : C.red;
  const gradId = `g-${ticker}`;

  const data = useMemo(() => generateData(asset.price, tf, asset.seed), [ticker, tf]);

  const prices  = data.map(d => d.price);
  const minP    = Math.min(...prices);
  const maxP    = Math.max(...prices);
  const pad     = (maxP - minP) * 0.12 || asset.price * 0.005;

  // thin out labels
  const step = Math.max(1, Math.floor(data.length / 7));

  return (
    <div>
      {/* Controls row */}
      <div style={{ display: "flex", alignItems: "center", gap: 6, marginBottom: 14 }}>
        {TIMEFRAMES.map(t => (
          <button key={t} onClick={() => setTf(t)} style={{
            background: tf === t ? color + "20" : "transparent",
            color: tf === t ? color : C.textMuted,
            border: `1px solid ${tf === t ? color + "60" : C.border}`,
            borderRadius: 6, padding: "4px 13px",
            fontSize: 11, fontWeight: 700, cursor: "pointer",
            transition: "all 0.18s",
          }}>{t}</button>
        ))}
        <div style={{ marginLeft: "auto", display: "flex", alignItems: "center", gap: 8 }}>
          <span style={{ fontSize: 22, fontWeight: 800, fontFamily: "monospace", color }}>
            {chg > 0 ? "+" : ""}{chg.toFixed(2)}%
          </span>
          <span style={{ fontSize: 10, color: C.textMuted }}>sur {tf}</span>
        </div>
      </div>

      {/* Chart area */}
      <div style={{ background: C.bg, border: `1px solid ${C.border}`, borderRadius: 12, padding: "16px 0 8px" }}>
        <ResponsiveContainer width="100%" height={230}>
          <AreaChart data={data} margin={{ top: 4, right: 20, bottom: 0, left: 4 }}>
            <defs>
              <linearGradient id={gradId} x1="0" y1="0" x2="0" y2="1">
                <stop offset="0%"   stopColor={color} stopOpacity={0.22} />
                <stop offset="100%" stopColor={color} stopOpacity={0}    />
              </linearGradient>
            </defs>
            <CartesianGrid strokeDasharray="2 4" stroke={C.border} vertical={false} />
            <XAxis
              dataKey="label"
              tick={{ fontSize: 9, fill: C.textDim }}
              tickLine={false}
              axisLine={false}
              interval={step - 1}
            />
            <YAxis
              domain={[minP - pad, maxP + pad]}
              tick={{ fontSize: 9, fill: C.textDim }}
              tickLine={false}
              axisLine={false}
              width={isBTC ? 70 : 56}
              tickFormatter={v => isBTC ? `$${(v / 1000).toFixed(0)}K` : `$${v.toFixed(1)}`}
            />
            <Tooltip content={<ChartTooltip isBTC={isBTC} />} />
            <Area
              type="monotone"
              dataKey="price"
              stroke={color}
              strokeWidth={2}
              fill={`url(#${gradId})`}
              dot={false}
              activeDot={{ r: 4, fill: color, strokeWidth: 0 }}
              isAnimationActive={true}
              animationDuration={400}
            />
          </AreaChart>
        </ResponsiveContainer>
      </div>
    </div>
  );
}

/* ─────────────────────────────────────────────────────────────────────────────
   MINI SPARK
───────────────────────────────────────────────────────────────────────────── */
function MiniSpark({ ticker }) {
  const asset = ASSETS[ticker];
  const isUp  = asset.changes["24H"] >= 0;
  const data  = useMemo(() => {
    const d = generateData(asset.price, "24H", asset.seed);
    return d.filter((_, i) => i % 6 === 0);
  }, [ticker]);
  return (
    <ResponsiveContainer width={68} height={26}>
      <LineChart data={data}>
        <Line type="monotone" dataKey="price" dot={false} strokeWidth={1.5} stroke={isUp ? C.green : C.red} />
      </LineChart>
    </ResponsiveContainer>
  );
}

/* ─────────────────────────────────────────────────────────────────────────────
   SIDEBAR ROW
───────────────────────────────────────────────────────────────────────────── */
function SidebarRow({ ticker, selected, onSelect, onRemove }) {
  const asset   = ASSETS[ticker];
  const isBTC   = ticker === "BTC";
  const isActive = selected === ticker;
  const vol1h   = Math.abs(asset.changes["1H"]);

  return (
    <div
      onClick={() => onSelect(ticker)}
      style={{
        display: "flex", alignItems: "center", gap: 10,
        padding: "10px 14px",
        cursor: "pointer",
        background: isActive ? `${C.blue}0d` : "transparent",
        borderLeft: `2px solid ${isActive ? C.blue : "transparent"}`,
        borderBottom: `1px solid ${C.border}`,
        transition: "all 0.15s",
      }}
      onMouseEnter={e => { if (!isActive) e.currentTarget.style.background = `${C.text}04`; }}
      onMouseLeave={e => { if (!isActive) e.currentTarget.style.background = "transparent"; }}
    >
      {/* Info */}
      <div style={{ flex: 1, minWidth: 0 }}>
        <div style={{ display: "flex", alignItems: "center", gap: 6, marginBottom: 2 }}>
          <span style={{ fontWeight: 700, fontSize: 12, color: C.text }}>{ticker}</span>
          {vol1h >= 2 && (
            <span style={{ fontSize: 8, fontWeight: 700, color: C.amber, background: `${C.amber}18`, border: `1px solid ${C.amber}35`, borderRadius: 3, padding: "1px 5px" }}>⚡{vol1h.toFixed(1)}%</span>
          )}
        </div>
        <div style={{ fontSize: 10, color: C.textMuted, overflow: "hidden", textOverflow: "ellipsis", whiteSpace: "nowrap" }}>{asset.name}</div>
      </div>

      <MiniSpark ticker={ticker} />

      {/* Price */}
      <div style={{ textAlign: "right", flexShrink: 0 }}>
        <div style={{ fontSize: 11, fontWeight: 700, color: C.text, fontFamily: "monospace" }}>
          {fmtPrice(asset.price, isBTC)}
        </div>
        <div style={{ fontSize: 10, fontFamily: "monospace", color: chgColor(asset.changes["24H"]), marginTop: 1 }}>
          {asset.changes["24H"] > 0 ? "+" : ""}{asset.changes["24H"].toFixed(2)}%
        </div>
      </div>

      {/* Remove */}
      <button
        onClick={e => { e.stopPropagation(); onRemove(ticker); }}
        style={{ background: "none", border: "none", color: C.textDim, cursor: "pointer", fontSize: 16, padding: "0 2px", lineHeight: 1, flexShrink: 0, transition: "color 0.1s" }}
        onMouseEnter={e => e.currentTarget.style.color = C.red}
        onMouseLeave={e => e.currentTarget.style.color = C.textDim}
      >×</button>
    </div>
  );
}

/* ─────────────────────────────────────────────────────────────────────────────
   DETAIL PANEL
───────────────────────────────────────────────────────────────────────────── */
function DetailPanel({ ticker }) {
  const asset = ASSETS[ticker];
  const isBTC = ticker === "BTC";

  return (
    <div style={{ padding: 24, display: "flex", flexDirection: "column", gap: 22 }}>

      {/* ── Header ── */}
      <div style={{ display: "flex", justifyContent: "space-between", alignItems: "flex-start", gap: 16, flexWrap: "wrap" }}>
        <div>
          <div style={{ display: "flex", alignItems: "center", gap: 10, marginBottom: 3 }}>
            <h1 style={{ margin: 0, fontSize: 28, fontWeight: 800, color: C.text, letterSpacing: -0.5 }}>{ticker}</h1>
            <span style={{ fontSize: 9, fontWeight: 700, letterSpacing: 1, color: C.blue, background: `${C.blue}18`, border: `1px solid ${C.blue}35`, borderRadius: 5, padding: "2px 8px" }}>{asset.type}</span>
          </div>
          <div style={{ fontSize: 12, color: C.textMuted, marginBottom: 12 }}>{asset.name}</div>
          <div style={{ fontSize: 34, fontWeight: 800, color: C.text, fontFamily: "monospace", letterSpacing: -1 }}>
            {fmtPrice(asset.price, isBTC)}
          </div>
        </div>

        {/* Sentiment card */}
        <div style={{ background: C.surfaceAlt, border: `1px solid ${C.borderAlt}`, borderRadius: 12, padding: "16px 20px", textAlign: "center", minWidth: 130 }}>
          <div style={{ fontSize: 8, color: C.textMuted, fontWeight: 700, letterSpacing: 1.5, marginBottom: 8 }}>SENTIMENT IA</div>
          <div style={{ fontSize: 32, fontWeight: 900, color: sentColor(asset.sentiment), lineHeight: 1 }}>{asset.sentiment}</div>
          <div style={{ fontSize: 8, color: sentColor(asset.sentiment), fontWeight: 700, letterSpacing: 1.5, marginTop: 4 }}>
            {asset.sentiment > 65 ? "HAUSSIER" : asset.sentiment < 40 ? "BAISSIER" : "NEUTRE"}
          </div>
          <div style={{ marginTop: 10, height: 3, background: C.border, borderRadius: 2, overflow: "hidden" }}>
            <div style={{ width: `${asset.sentiment}%`, height: "100%", background: sentColor(asset.sentiment), borderRadius: 2 }} />
          </div>
        </div>
      </div>

      {/* ── Variation tiles ── */}
      <div>
        <div style={{ fontSize: 9, color: C.textMuted, fontWeight: 700, letterSpacing: 1.5, marginBottom: 10 }}>VARIATIONS</div>
        <div style={{ display: "grid", gridTemplateColumns: "repeat(5,1fr)", gap: 8 }}>
          {TIMEFRAMES.map(tf => {
            const v = asset.changes[tf];
            return (
              <div key={tf} style={{ background: C.surfaceAlt, border: `1px solid ${C.border}`, borderRadius: 9, padding: "12px 14px" }}>
                <div style={{ fontSize: 9, color: C.textMuted, fontWeight: 700, letterSpacing: 1, marginBottom: 8 }}>{tf}</div>
                <div style={{ fontSize: 16, fontWeight: 800, fontFamily: "monospace", color: chgColor(v) }}>
                  {v > 0 ? "+" : ""}{v.toFixed(2)}%
                </div>
              </div>
            );
          })}
        </div>
      </div>

      {/* ── MAIN CHART ── */}
      <div>
        <div style={{ fontSize: 9, color: C.textMuted, fontWeight: 700, letterSpacing: 1.5, marginBottom: 10 }}>GRAPHIQUE</div>
        <AssetChart ticker={ticker} />
      </div>

      {/* ── Allocation + Geo ── */}
      <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 14 }}>

        {/* Allocation */}
        <div style={{ background: C.surfaceAlt, border: `1px solid ${C.border}`, borderRadius: 12, padding: 18 }}>
          <div style={{ fontSize: 9, color: C.textMuted, fontWeight: 700, letterSpacing: 1.5, marginBottom: 14 }}>ALLOCATION</div>
          <ResponsiveContainer width="100%" height={90}>
            <PieChart>
              <Pie data={asset.allocation} dataKey="v" cx="50%" cy="50%" outerRadius={40} innerRadius={20} strokeWidth={0}>
                {asset.allocation.map((_, i) => <Cell key={i} fill={PIE_COLORS[i]} />)}
              </Pie>
              <Tooltip contentStyle={{ background: C.surfaceAlt, border: `1px solid ${C.border}`, borderRadius: 6, fontSize: 10 }} />
            </PieChart>
          </ResponsiveContainer>
          {asset.allocation.map((a, i) => (
            <div key={i} style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginTop: 8 }}>
              <div style={{ display: "flex", alignItems: "center", gap: 7 }}>
                <div style={{ width: 7, height: 7, borderRadius: 2, background: PIE_COLORS[i], flexShrink: 0 }} />
                <span style={{ fontSize: 11, color: "#94a3b8" }}>{a.name}</span>
              </div>
              <span style={{ fontSize: 12, fontWeight: 700, fontFamily: "monospace", color: PIE_COLORS[i] }}>{a.v}%</span>
            </div>
          ))}
        </div>

        {/* Geography */}
        <div style={{ background: C.surfaceAlt, border: `1px solid ${C.border}`, borderRadius: 12, padding: 18 }}>
          <div style={{ fontSize: 9, color: C.textMuted, fontWeight: 700, letterSpacing: 1.5, marginBottom: 14 }}>GÉOGRAPHIE</div>
          {asset.geo.map((g, i) => (
            <div key={i} style={{ marginBottom: 12 }}>
              <div style={{ display: "flex", justifyContent: "space-between", marginBottom: 5 }}>
                <span style={{ fontSize: 11, color: "#94a3b8" }}>{g.name}</span>
                <span style={{ fontSize: 11, fontFamily: "monospace", fontWeight: 700, color: C.text }}>{g.v}%</span>
              </div>
              <div style={{ height: 3, background: C.border, borderRadius: 2, overflow: "hidden" }}>
                <div style={{ width: `${g.v}%`, height: "100%", background: PIE_COLORS[i % PIE_COLORS.length], borderRadius: 2, transition: "width 0.5s" }} />
              </div>
            </div>
          ))}
          {asset.sector === "Bond" && (
            <div style={{ borderTop: `1px solid ${C.border}`, paddingTop: 12, marginTop: 4 }}>
              <div style={{ display: "flex", justifyContent: "space-between", marginBottom: 6 }}>
                <span style={{ fontSize: 11, color: C.textMuted }}>Duration</span>
                <span style={{ fontSize: 12, fontFamily: "monospace", fontWeight: 700, color: C.blue }}>{asset.duration} ans</span>
              </div>
              <div style={{ display: "flex", justifyContent: "space-between" }}>
                <span style={{ fontSize: 11, color: C.textMuted }}>Qualité crédit</span>
                <span style={{ fontSize: 12, fontFamily: "monospace", fontWeight: 700, color: C.green }}>{asset.creditQuality}</span>
              </div>
            </div>
          )}
        </div>
      </div>

      {/* Description */}
      <div style={{ background: C.surfaceAlt, border: `1px solid ${C.border}`, borderRadius: 12, padding: 18 }}>
        <div style={{ fontSize: 9, color: C.textMuted, fontWeight: 700, letterSpacing: 1.5, marginBottom: 10 }}>DESCRIPTION</div>
        <p style={{ margin: 0, fontSize: 12, color: "#94a3b8", lineHeight: 1.8 }}>{asset.desc}</p>
      </div>
    </div>
  );
}

/* ─────────────────────────────────────────────────────────────────────────────
   NEWS PANEL
───────────────────────────────────────────────────────────────────────────── */
function NewsPanel() {
  const [briefingOpen, setBriefingOpen] = useState(false);

  return (
    <div style={{ padding: 24, display: "flex", flexDirection: "column", gap: 20 }}>

      {/* Morning Briefing */}
      <div style={{ background: "#060f20", border: `1px solid #1a3050`, borderRadius: 12, overflow: "hidden" }}>
        <div
          style={{ display: "flex", justifyContent: "space-between", alignItems: "center", padding: "14px 18px", cursor: "pointer" }}
          onClick={() => setBriefingOpen(o => !o)}
        >
          <div style={{ display: "flex", alignItems: "center", gap: 10 }}>
            <span style={{ fontSize: 20 }}>🌅</span>
            <div>
              <div style={{ fontSize: 11, fontWeight: 800, color: C.blue, letterSpacing: 1 }}>MORNING BRIEFING</div>
              <div style={{ fontSize: 10, color: C.textMuted, marginTop: 1 }}>
                {new Date().toLocaleDateString("fr-FR", { weekday: "long", day: "numeric", month: "long" })} · Généré par IA
              </div>
            </div>
            <span style={{ fontSize: 8, fontWeight: 700, color: C.blue, background: `${C.blue}18`, border: `1px solid ${C.blue}35`, borderRadius: 3, padding: "2px 7px", letterSpacing: 1 }}>IA</span>
          </div>
          <span style={{ color: C.textMuted, fontSize: 12 }}>{briefingOpen ? "▲" : "▼"}</span>
        </div>
        {briefingOpen && (
          <div style={{ padding: "0 18px 16px", borderTop: `1px solid #1a3050` }}>
            <p style={{ margin: "14px 0 0", fontSize: 12, color: "#94a3b8", lineHeight: 1.85, whiteSpace: "pre-line" }}>{BRIEFING}</p>
          </div>
        )}
      </div>

      {/* Section label */}
      <div style={{ fontSize: 9, color: C.textDim, fontWeight: 700, letterSpacing: 2 }}>MARKET MOVERS — {NEWS.length} articles · Cliquez pour ouvrir</div>

      {/* Articles */}
      <div style={{ display: "flex", flexDirection: "column", gap: 8 }}>
        {NEWS.map(n => (
          <a
            key={n.id}
            href={n.url}
            target="_blank"
            rel="noopener noreferrer"
            style={{ textDecoration: "none", display: "block" }}
          >
            <div
              style={{
                background: C.surfaceAlt,
                border: `1px solid ${C.border}`,
                borderLeft: `3px solid ${impColor(n.impact)}`,
                borderRadius: 10,
                padding: "14px 16px",
                transition: "all 0.15s",
                cursor: "pointer",
              }}
              onMouseEnter={e => {
                e.currentTarget.style.background = "#111d30";
                e.currentTarget.style.transform = "translateX(2px)";
              }}
              onMouseLeave={e => {
                e.currentTarget.style.background = C.surfaceAlt;
                e.currentTarget.style.transform = "translateX(0)";
              }}
            >
              {/* Meta row */}
              <div style={{ display: "flex", alignItems: "center", gap: 6, marginBottom: 7, flexWrap: "wrap" }}>
                <span style={{ fontSize: 10, color: C.textDim, fontFamily: "monospace" }}>{n.time}</span>

                {/* Tag badge */}
                {(() => {
                  const tc = n.tag === "Breaking" ? C.red : n.tag === "Alert" ? C.amber : C.blue;
                  return <span style={{ fontSize: 8, fontWeight: 700, letterSpacing: 0.5, color: tc, background: `${tc}18`, border: `1px solid ${tc}35`, borderRadius: 3, padding: "2px 7px" }}>{n.tag.toUpperCase()}</span>;
                })()}

                {/* Impact badge */}
                <span style={{ fontSize: 8, fontWeight: 700, letterSpacing: 0.5, color: impColor(n.impact), background: `${impColor(n.impact)}15`, border: `1px solid ${impColor(n.impact)}35`, borderRadius: 3, padding: "2px 7px" }}>
                  {n.impact.toUpperCase()}
                </span>

                <span style={{ fontSize: 9, color: C.textDim }}>#{n.asset}</span>

                {/* Source + arrow */}
                <span style={{ marginLeft: "auto", fontSize: 10, color: C.textMuted, display: "flex", alignItems: "center", gap: 4 }}>
                  {n.source}
                  <span style={{ fontSize: 12 }}>↗</span>
                </span>
              </div>

              {/* Title */}
              <div style={{ fontSize: 13, fontWeight: 700, color: C.text, marginBottom: 5, lineHeight: 1.4 }}>{n.title}</div>

              {/* Excerpt */}
              <div style={{ fontSize: 11, color: C.textMuted, lineHeight: 1.65 }}>{n.excerpt}</div>
            </div>
          </a>
        ))}
      </div>
    </div>
  );
}

/* ─────────────────────────────────────────────────────────────────────────────
   COMPARE PANEL
───────────────────────────────────────────────────────────────────────────── */
const CHART_COLORS = [C.blue, C.green, C.amber, C.red, C.purple, C.cyan];

function ComparePanel({ watchlist }) {
  const [tf, setTf] = useState("7J");

  const merged = useMemo(() => {
    const datasets = watchlist.map(t => generateData(ASSETS[t].price, tf, ASSETS[t].seed));
    const len = Math.min(...datasets.map(d => d.length));
    return Array.from({ length: len }, (_, i) => {
      const pt = { label: datasets[0][i].label };
      watchlist.forEach((t, di) => {
        const base = datasets[di][0].price;
        pt[t] = +((datasets[di][i].price / base - 1) * 100).toFixed(3);
      });
      return pt;
    });
  }, [watchlist, tf]);

  const step = Math.max(1, Math.floor(merged.length / 7));

  return (
    <div style={{ padding: 24 }}>
      <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: 16 }}>
        <div style={{ fontSize: 9, color: C.textMuted, fontWeight: 700, letterSpacing: 1.5 }}>PERFORMANCE RELATIVE (base 0%)</div>
        <div style={{ display: "flex", gap: 4 }}>
          {TIMEFRAMES.map(t => (
            <button key={t} onClick={() => setTf(t)} style={{
              background: tf === t ? `${C.blue}20` : "transparent",
              color: tf === t ? C.blue : C.textMuted,
              border: `1px solid ${tf === t ? `${C.blue}60` : C.border}`,
              borderRadius: 6, padding: "4px 12px",
              fontSize: 11, fontWeight: 700, cursor: "pointer", transition: "all 0.15s",
            }}>{t}</button>
          ))}
        </div>
      </div>

      <div style={{ background: C.bg, border: `1px solid ${C.border}`, borderRadius: 12, padding: "16px 0 8px", marginBottom: 16 }}>
        <ResponsiveContainer width="100%" height={240}>
          <LineChart data={merged} margin={{ top: 4, right: 20, bottom: 0, left: 4 }}>
            <CartesianGrid strokeDasharray="2 4" stroke={C.border} vertical={false} />
            <XAxis dataKey="label" tick={{ fontSize: 9, fill: C.textDim }} tickLine={false} axisLine={false} interval={step - 1} />
            <YAxis tick={{ fontSize: 9, fill: C.textDim }} tickLine={false} axisLine={false} tickFormatter={v => `${v >= 0 ? "+" : ""}${v.toFixed(1)}%`} />
            <Tooltip
              contentStyle={{ background: C.surfaceAlt, border: `1px solid ${C.border}`, borderRadius: 8, fontSize: 10 }}
              formatter={(v, name) => [`${v >= 0 ? "+" : ""}${v.toFixed(2)}%`, name]}
            />
            {watchlist.map((t, i) => (
              <Line key={t} type="monotone" dataKey={t} dot={false} strokeWidth={2}
                stroke={CHART_COLORS[i % CHART_COLORS.length]}
                activeDot={{ r: 3, fill: CHART_COLORS[i % CHART_COLORS.length] }}
              />
            ))}
          </LineChart>
        </ResponsiveContainer>
      </div>

      {/* Summary cards */}
      <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fill,minmax(155px,1fr))", gap: 10 }}>
        {watchlist.map((t, i) => {
          const a = ASSETS[t];
          const col = CHART_COLORS[i % CHART_COLORS.length];
          return (
            <div key={t} style={{ background: C.surfaceAlt, border: `1px solid ${C.border}`, borderTop: `2px solid ${col}`, borderRadius: 10, padding: 14 }}>
              <div style={{ fontWeight: 800, fontSize: 13, color: C.text }}>{t}</div>
              <div style={{ fontSize: 10, color: C.textMuted, marginBottom: 10, overflow: "hidden", textOverflow: "ellipsis", whiteSpace: "nowrap" }}>{a.name}</div>
              {["24H", "YTD", "1AN"].map(tf2 => (
                <div key={tf2} style={{ display: "flex", justifyContent: "space-between", fontSize: 11, marginBottom: 4 }}>
                  <span style={{ color: C.textDim }}>{tf2}</span>
                  <span style={{ fontFamily: "monospace", fontWeight: 700, color: chgColor(a.changes[tf2]) }}>
                    {a.changes[tf2] > 0 ? "+" : ""}{a.changes[tf2].toFixed(2)}%
                  </span>
                </div>
              ))}
            </div>
          );
        })}
      </div>
    </div>
  );
}

/* ─────────────────────────────────────────────────────────────────────────────
   CORRELATION MATRIX
───────────────────────────────────────────────────────────────────────────── */
function CorrelationMatrix({ tickers }) {
  const corr = useMemo(() => {
    const m = {};
    tickers.forEach(a => {
      m[a] = {};
      tickers.forEach(b => {
        if (a === b) { m[a][b] = 1; return; }
        const s = [...(a+b)].reduce((acc,c) => acc + c.charCodeAt(0), 0);
        m[a][b] = +((((s * 13 + 7) % 100) / 100) * 2 - 1).toFixed(2);
      });
    });
    return m;
  }, [tickers]);

  const cellColor = v => {
    if (v === 1) return { bg: C.border, fg: C.text };
    if (v >= 0.7) return { bg: `${C.red}20`, fg: C.red };
    if (v >= 0.3) return { bg: `${C.amber}15`, fg: C.amber };
    if (v <= -0.3) return { bg: `${C.blue}15`, fg: C.blue };
    return { bg: "transparent", fg: C.textMuted };
  };

  return (
    <div>
      <table style={{ borderCollapse: "separate", borderSpacing: 3, fontSize: 10, width: "100%" }}>
        <thead>
          <tr>
            <th style={{ color: C.textDim, fontWeight: 600, padding: "3px 6px", textAlign: "left" }} />
            {tickers.map(t => <th key={t} style={{ color: C.textMuted, fontWeight: 700, padding: "3px 8px", textAlign: "center", fontSize: 9 }}>{t}</th>)}
          </tr>
        </thead>
        <tbody>
          {tickers.map(a => (
            <tr key={a}>
              <td style={{ color: C.textMuted, fontWeight: 700, padding: "4px 6px", fontSize: 9 }}>{a}</td>
              {tickers.map(b => {
                const v = corr[a][b];
                const { bg, fg } = cellColor(v);
                return (
                  <td key={b} style={{ background: bg, color: fg, fontFamily: "monospace", fontWeight: 700, padding: "4px 8px", textAlign: "center", borderRadius: 4 }}>
                    {v.toFixed(2)}
                  </td>
                );
              })}
            </tr>
          ))}
        </tbody>
      </table>
      <div style={{ display: "flex", gap: 10, marginTop: 8, flexWrap: "wrap" }}>
        {[{ c: C.red, l: "> 0.7 corrélé" }, { c: C.blue, l: "< -0.3 décorrélé" }].map(i => (
          <div key={i.l} style={{ display: "flex", alignItems: "center", gap: 5, fontSize: 9, color: C.textMuted }}>
            <div style={{ width: 8, height: 8, borderRadius: 2, background: i.c }} />{i.l}
          </div>
        ))}
      </div>
    </div>
  );
}

/* ─────────────────────────────────────────────────────────────────────────────
   ROOT APP
───────────────────────────────────────────────────────────────────────────── */
export default function App() {
  const [tab, setTab]           = useState("dashboard");
  const [watchlist, setWatchlist] = useState(["SPY", "QQQ", "GLD", "BTC"]);
  const [selected, setSelected]   = useState("SPY");
  const [search, setSearch]       = useState("");
  const [searchOpen, setSearchOpen] = useState(false);
  const [time, setTime]           = useState(new Date());

  useEffect(() => {
    const t = setInterval(() => setTime(new Date()), 1000);
    return () => clearInterval(t);
  }, []);

  const searchResults = search.length >= 1
    ? Object.keys(ASSETS).filter(k =>
        (k.startsWith(search.toUpperCase()) || ASSETS[k].name.toLowerCase().includes(search.toLowerCase())) &&
        !watchlist.includes(k)
      )
    : [];

  const addAsset = (t) => { setWatchlist(w => [...w, t]); setSearch(""); setSearchOpen(false); };
  const removeAsset = (t) => {
    const next = watchlist.filter(x => x !== t);
    setWatchlist(next);
    if (selected === t) setSelected(next[0] || null);
  };

  const exportCSV = () => {
    const rows = [["Ticker","Nom","Prix","1H%","24H%","7J%","YTD%","1AN%","Sentiment"]];
    watchlist.forEach(t => {
      const a = ASSETS[t];
      rows.push([t, `"${a.name}"`, a.price, ...TIMEFRAMES.map(tf => a.changes[tf]), a.sentiment]);
    });
    const blob = new Blob([rows.map(r => r.join(",")).join("\n")], { type: "text/csv" });
    const url = URL.createObjectURL(blob);
    Object.assign(document.createElement("a"), { href: url, download: "nexus_portfolio.csv" }).click();
  };

  const TABS = [
    { id: "dashboard", label: "Dashboard" },
    { id: "compare",   label: "Comparaison" },
    { id: "news",      label: "News" },
  ];

  return (
    <div style={{ minHeight: "100vh", background: C.bg, color: C.text, fontFamily: "'SF Pro Text','Helvetica Neue',system-ui,sans-serif", display: "flex", flexDirection: "column" }}>
      <style>{`* { box-sizing:border-box; } ::-webkit-scrollbar{width:3px;height:3px} ::-webkit-scrollbar-track{background:${C.bg}} ::-webkit-scrollbar-thumb{background:${C.border};border-radius:2px} a{color:inherit;}`}</style>

      {/* ── NAV ── */}
      <nav style={{ background: C.surface, borderBottom: `1px solid ${C.border}`, padding: "0 20px", display: "flex", alignItems: "center", gap: 20, height: 50, position: "sticky", top: 0, zIndex: 100, flexShrink: 0 }}>
        {/* Logo */}
        <div style={{ display: "flex", alignItems: "center", gap: 8, flexShrink: 0 }}>
          <div style={{ width: 26, height: 26, borderRadius: 7, background: `linear-gradient(135deg,#1d4ed8,${C.blue})`, display: "flex", alignItems: "center", justifyContent: "center", fontSize: 14, fontWeight: 900, color: "#fff" }}>Σ</div>
          <span style={{ fontWeight: 800, fontSize: 14, letterSpacing: 1.5, color: C.text }}>NEXUS</span>
        </div>
        <div style={{ width: 1, height: 16, background: C.border }} />

        {/* Tabs */}
        {TABS.map(t => (
          <button key={t.id} onClick={() => setTab(t.id)} style={{
            background: "none", border: "none",
            color: tab === t.id ? C.text : C.textMuted,
            fontSize: 12, fontWeight: tab === t.id ? 700 : 400,
            cursor: "pointer", padding: "4px 0",
            borderBottom: `2px solid ${tab === t.id ? C.blue : "transparent"}`,
            transition: "all 0.15s",
          }}>{t.label}</button>
        ))}

        <div style={{ marginLeft: "auto", display: "flex", alignItems: "center", gap: 10 }}>
          {/* Search */}
          <div style={{ position: "relative" }}>
            <input
              value={search}
              onChange={e => setSearch(e.target.value)}
              onFocus={() => setSearchOpen(true)}
              onBlur={() => setTimeout(() => setSearchOpen(false), 200)}
              placeholder="+ Ajouter un actif"
              style={{ background: C.surfaceAlt, border: `1px solid ${C.border}`, borderRadius: 7, padding: "5px 12px", color: C.text, fontSize: 11, outline: "none", width: 150 }}
            />
            {searchOpen && searchResults.length > 0 && (
              <div style={{ position: "absolute", top: 34, right: 0, background: C.surface, border: `1px solid ${C.borderAlt}`, borderRadius: 8, width: 230, zIndex: 999, boxShadow: "0 16px 48px #000000a0", overflow: "hidden" }}>
                {searchResults.map(t => (
                  <div key={t} onClick={() => addAsset(t)}
                    style={{ padding: "9px 14px", cursor: "pointer", display: "flex", justifyContent: "space-between", alignItems: "center", borderBottom: `1px solid ${C.border}`, transition: "background 0.1s" }}
                    onMouseEnter={e => e.currentTarget.style.background = C.surfaceAlt}
                    onMouseLeave={e => e.currentTarget.style.background = "transparent"}
                  >
                    <span style={{ fontWeight: 700, fontSize: 12, color: C.text }}>{t}</span>
                    <span style={{ fontSize: 10, color: C.textMuted }}>{ASSETS[t].name}</span>
                  </div>
                ))}
              </div>
            )}
          </div>

          <button onClick={exportCSV} style={{ background: C.surfaceAlt, border: `1px solid ${C.border}`, borderRadius: 7, padding: "5px 12px", color: C.textMuted, fontSize: 11, cursor: "pointer", fontWeight: 600 }}>↓ CSV</button>

          <div style={{ fontFamily: "monospace", fontSize: 11, color: C.textDim, display: "flex", alignItems: "center", gap: 6 }}>
            {time.toLocaleTimeString("fr-FR")}
            <div style={{ width: 6, height: 6, borderRadius: "50%", background: C.green, boxShadow: `0 0 6px ${C.green}` }} />
          </div>
        </div>
      </nav>

      {/* ── BODY ── */}
      <div style={{ display: "flex", flex: 1, overflow: "hidden", minHeight: 0 }}>

        {/* Sidebar */}
        <div style={{ width: 280, minWidth: 280, background: C.surface, borderRight: `1px solid ${C.border}`, display: "flex", flexDirection: "column", overflowY: "auto", flexShrink: 0 }}>
          <div style={{ padding: "10px 14px 6px", fontSize: 8, fontWeight: 700, letterSpacing: 1.5, color: C.textDim }}>WATCHLIST</div>
          {watchlist.map(t => (
            <SidebarRow key={t} ticker={t} selected={selected} onSelect={setSelected} onRemove={removeAsset} />
          ))}
          {watchlist.length >= 2 && (
            <div style={{ padding: 16, borderTop: `1px solid ${C.border}`, marginTop: "auto" }}>
              <div style={{ fontSize: 8, color: C.textDim, fontWeight: 700, letterSpacing: 1.5, marginBottom: 12 }}>CORRÉLATION</div>
              <CorrelationMatrix tickers={watchlist} />
            </div>
          )}
        </div>

        {/* Main content */}
        <div style={{ flex: 1, overflowY: "auto" }}>
          {tab === "dashboard" && selected && <DetailPanel ticker={selected} />}
          {tab === "compare"   && <ComparePanel watchlist={watchlist} />}
          {tab === "news"      && <NewsPanel />}
        </div>
      </div>

      {/* ── STATUS BAR ── */}
      <div style={{ background: C.surface, borderTop: `1px solid ${C.border}`, padding: "4px 20px", display: "flex", justifyContent: "space-between", alignItems: "center", flexShrink: 0 }}>
        <div style={{ display: "flex", gap: 16 }}>
          {[["SPY", "24H", 1.24], ["QQQ", "24H", 1.87], ["BTC", "24H", 2.87], ["GLD", "1AN", 28.7]].map(([t, tf, v]) => (
            <span key={t} style={{ fontSize: 10, color: C.textDim, fontFamily: "monospace" }}>
              {t} <span style={{ color: v > 0 ? C.green : C.red }}>{v > 0 ? "+" : ""}{v}%</span>
            </span>
          ))}
        </div>
        <span style={{ fontSize: 9, color: C.textDim }}>NEXUS Finance · Données simulées · Aucun conseil d'investissement</span>
      </div>
    </div>
  );
}

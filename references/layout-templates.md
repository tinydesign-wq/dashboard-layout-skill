# 三套高级感后台布局代码骨架模板（React + Tailwind CSS）

> 以下骨架已按 `SKILL.md` 的精确比例、暗黑玻璃质感（`#050506` 画布 + 卡片微渐变 + `1px` 顶光描边）与 `tabular-nums` 数字对齐规范写好，AI 生成页面时可直接复用骨架结构并替换业务数据与真实图表。

---

## 模板 01：便当盒网格（Bento Grid）

适用：营收总览、运营首页、多维度数据看板（顶部 `64% : 36%` + 底部三等分）。

```tsx
export function BentoDashboard() {
  return (
    <div className="min-h-screen bg-[#050506] text-[#F5F6F8] flex">
      {/* Left Icon Rail (76px) */}
      <aside className="w-[76px] shrink-0 bg-[#0B0C0F] border-r border-white/[0.06] flex flex-col items-center py-6 justify-between">
        <div className="w-8 h-8 rounded-lg bg-white text-[#050506] font-bold flex items-center justify-center">D</div>
        <nav className="flex flex-col gap-3">
          <button className="w-11 h-11 rounded-xl bg-white text-[#050506] flex items-center justify-center">⌂</button>
          <button className="w-11 h-11 rounded-xl text-[#6B707D] hover:bg-white/5 flex items-center justify-center">☰</button>
          <button className="w-11 h-11 rounded-xl text-[#6B707D] hover:bg-white/5 flex items-center justify-center">◫</button>
        </nav>
        <button className="w-10 h-10 text-[#6B707D]">↪</button>
      </aside>

      {/* Main Content */}
      <main className="flex-1 p-7 flex flex-col gap-5 max-w-[1440px] mx-auto">
        {/* Top Header */}
        <header className="flex items-center justify-between">
          <h1 className="text-2xl font-semibold tracking-tight">Overview</h1>
          <div className="flex items-center gap-3">
            <input
              placeholder="Search..."
              className="w-64 h-10 px-4 rounded-full bg-[#15161B] border border-white/[0.08] text-sm text-[#F5F6F8] placeholder-[#6B707D] outline-none"
            />
            <div className="h-10 px-3 rounded-full bg-[#15161B] border border-white/[0.08] flex items-center gap-2.5 text-sm">
              <span className="w-7 h-7 rounded-full bg-[#8B6F4E] flex items-center justify-center text-xs font-semibold">EP</span>
              <span>Emma Parson</span>
            </div>
          </div>
        </header>

        {/* Row 1: 64% Hero Chart + 36% Calendar & Cashflow */}
        <section className="grid grid-cols-1 lg:grid-cols-12 gap-5">
          {/* Hero Revenue Card (8 cols ≈ 64%) */}
          <div className="lg:col-span-8 rounded-[22px] p-6 bg-gradient-to-b from-[#1E1F23] to-[#141518] border border-white/[0.08] flex flex-col justify-between min-h-[420px]">
            <div className="flex items-start justify-between">
              <div>
                <p className="text-sm text-[#A1A6B3]">Revenue</p>
                <div className="mt-2 flex items-baseline gap-3">
                  <span className="text-4xl font-bold tabular-nums tracking-tight">$28,165</span>
                  <span className="px-2.5 py-0.5 rounded-full text-xs font-semibold bg-[#22C55E]/15 text-[#34D399] tabular-nums">
                    ▲ 8.3%
                  </span>
                  <span className="text-xs text-[#6B707D] tabular-nums">vs 24,280 last period</span>
                </div>
              </div>
              <div className="flex items-center gap-1 p-1 rounded-full bg-[#0F1014] border border-white/[0.06] text-xs">
                <button className="px-3 py-1.5 rounded-full text-[#8A8F98]">Weekly</button>
                <button className="px-3 py-1.5 rounded-full text-[#8A8F98]">Monthly</button>
                <button className="px-3 py-1.5 rounded-full bg-white text-[#090A0D] font-semibold">Yearly</button>
              </div>
            </div>
            {/* Replace with Recharts / ECharts hatched bar chart + single #5B9BFF active bar */}
            <div className="mt-6 flex-1 rounded-2xl bg-white/[0.02] border border-white/[0.04] flex items-center justify-center text-xs text-[#6B707D]">
              [核心趋势柱状图：非焦点柱深灰斜纹 + 单根蓝色高亮焦柱]
            </div>
          </div>

          {/* Side Calendar + Daily Volume Card (4 cols ≈ 36%) */}
          <div className="lg:col-span-4 rounded-[22px] p-6 bg-gradient-to-b from-[#1E1F23] to-[#141518] border border-white/[0.08] flex flex-col justify-between min-h-[420px]">
            <div className="flex items-center justify-between">
              <button className="w-8 h-8 rounded-full bg-white/5 text-xs">‹</button>
              <span className="text-sm font-medium">January, 2026</span>
              <button className="w-8 h-8 rounded-full bg-white/5 text-xs">›</button>
            </div>
            <div className="my-4 flex-1 rounded-2xl bg-white/[0.02] border border-white/[0.04] flex items-center justify-center text-xs text-[#6B707D]">
              [月历网格 · 选中日期蓝底高亮]
            </div>
            <div className="rounded-2xl px-4 py-3.5 bg-[#111216] border border-white/[0.07] flex items-center justify-between">
              <span className="text-2xl font-bold tabular-nums">$1,434</span>
              <span className="text-xs font-semibold text-[#34D399] tabular-nums">▲ 12.4%</span>
            </div>
          </div>
        </section>

        {/* Row 2: Equal 3-Column Support Row (1/3 · 1/3 · 1/3) */}
        <section className="grid grid-cols-1 md:grid-cols-3 gap-5">
          {/* Card A: AI Assistant */}
          <div className="rounded-[22px] p-6 bg-gradient-to-b from-[#1E1F23] to-[#141518] border border-white/[0.08] flex flex-col justify-between min-h-[300px]">
            <div>
              <h2 className="text-base font-medium">✦ How can I help you?</h2>
              <p className="mt-2 text-xs leading-relaxed text-[#8A8F98]">
                Your financial activity this period remains stable. Revenue shows expected seasonal variation.
              </p>
              <div className="mt-4 grid grid-cols-2 gap-3">
                <div className="p-3 rounded-2xl bg-[#111216] border border-white/[0.06]">
                  <p className="text-[11px] text-[#6B707D]">Spending Trends</p>
                  <p className="mt-1 text-lg font-bold tabular-nums">7 <span className="ml-1 text-[11px] px-2 py-0.5 rounded-full bg-[#FF944D]/15 text-[#FF944D]">Stable</span></p>
                </div>
                <div className="p-3 rounded-2xl bg-[#111216] border border-white/[0.06]">
                  <p className="text-[11px] text-[#6B707D]">Payments</p>
                  <p className="mt-1 text-lg font-bold tabular-nums">25 <span className="ml-1 text-[11px] px-2 py-0.5 rounded-full bg-[#22C55E]/15 text-[#34D399]">OK</span></p>
                </div>
              </div>
            </div>
            <input
              placeholder="Ask me anything..."
              className="mt-4 h-10 px-4 rounded-full bg-[#0F1014] border border-white/[0.08] text-xs placeholder-[#6B707D] outline-none"
            />
          </div>

          {/* Card B: Spending Donut */}
          <div className="rounded-[22px] p-6 bg-gradient-to-b from-[#1E1F23] to-[#141518] border border-white/[0.08] flex flex-col justify-between min-h-[300px]">
            <div className="flex items-center justify-between">
              <h2 className="text-base font-medium">Spending</h2>
              <span className="text-xs text-[#8A8F98] px-3 py-1 rounded-full bg-white/5">Last 30 Days ⌄</span>
            </div>
            <div className="my-4 flex-1 rounded-2xl bg-white/[0.02] flex items-center justify-center text-xs text-[#6B707D]">
              [环形占比图 · 中心总额 $28,165 + 右侧图例]
            </div>
            <p className="text-[11px] text-[#8A8F98] px-3 py-2 rounded-xl bg-white/[0.03]">
              Most expenses come from Activity and Meals.
            </p>
          </div>

          {/* Card C: Invoices & Score */}
          <div className="rounded-[22px] p-6 bg-gradient-to-b from-[#1E1F23] to-[#141518] border border-white/[0.08] flex flex-col justify-between min-h-[300px]">
            <div>
              <div className="flex items-center justify-between">
                <h2 className="text-base font-medium">Invoices</h2>
                <button className="w-7 h-7 rounded-full bg-white/5 text-sm">+</button>
              </div>
              <div className="mt-4 p-3 rounded-xl bg-[#111216] border border-white/[0.06] flex items-center justify-between text-xs">
                <span className="text-[#8A8F98]">Payment Score</span>
                <span className="font-bold tabular-nums text-[#F59E0B]">76 / 100</span>
              </div>
            </div>
            <button className="mt-4 text-left text-xs text-[#A1A6B3] hover:text-white">View all invoices ↗</button>
          </div>
        </section>
      </main>
    </div>
  );
}
```

---

## 模板 02：总分明细（Master-Detail）

适用：账单/订单/工单管理（顶部单卡合并 4 指标 + 下方 `8 : 4` 列表与右侧联动明细）。

```tsx
export function MasterDetailDashboard() {
  return (
    <div className="min-h-screen bg-[#050506] text-[#F5F6F8] p-7">
      <div className="max-w-[1440px] mx-auto flex flex-col gap-5">
        {/* Top Unified KPI Strip (Single Card · 4 Metrics · 3 Fading Vertical Dividers) */}
        <section className="rounded-[22px] bg-gradient-to-b from-[#1E1F23] to-[#141518] border border-white/[0.08] grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 divide-y sm:divide-y-0 lg:divide-x divide-white/[0.07]">
          {[
            { label: 'Total Revenue', val: '$28,165', tag: '▲ 8.3%', sub: 'vs 24,280 last period' },
            { label: 'Daily Cashflow', val: '$1,434', tag: '▲ 12.4%', sub: 'January 11, 2026' },
            { label: 'Payment Score', val: '76 / 100', tag: 'Healthy', sub: 'Healthy settlement rate' },
            { label: 'Customer Payments', val: '25', tag: 'Processed', sub: '7 Stable spending trends' },
          ].map((m) => (
            <div key={m.label} className="p-5 flex flex-col justify-between">
              <div className="flex items-center justify-between">
                <span className="text-xs text-[#8A8F98]">{m.label}</span>
                <span className="text-[11px] font-semibold text-[#34D399] tabular-nums">{m.tag}</span>
              </div>
              <div className="mt-2 text-3xl font-bold tabular-nums tracking-tight">{m.val}</div>
              <p className="mt-1 text-[11px] text-[#6B707D]">{m.sub}</p>
            </div>
          ))}
        </section>

        {/* Bottom 8 : 4 Master-Detail Split */}
        <section className="grid grid-cols-1 lg:grid-cols-12 gap-5 items-stretch">
          {/* Left 8 Cols: Master Table */}
          <div className="lg:col-span-8 rounded-[22px] p-6 bg-gradient-to-b from-[#1E1F23] to-[#141518] border border-white/[0.08] flex flex-col">
            <div className="flex items-center justify-between mb-4">
              <h2 className="text-lg font-semibold">Invoices</h2>
              <div className="flex items-center gap-1 p-1 rounded-full bg-[#0F1014] border border-white/[0.06] text-xs">
                <button className="px-3 py-1 rounded-full bg-white text-[#090A0D] font-semibold">All</button>
                <button className="px-3 py-1 rounded-full text-[#8A8F98]">Unpaid</button>
                <button className="px-3 py-1 rounded-full text-[#8A8F98]">Paid</button>
                <button className="px-3 py-1 rounded-full text-[#8A8F98]">Pending</button>
              </div>
            </div>
            {/* Selected Row Example */}
            <div className="rounded-xl px-4 py-3.5 bg-[#2F6BFF]/15 border border-[#5B9BFF]/50 flex items-center justify-between text-sm">
              <span className="font-medium">Sep 9</span>
              <span className="px-2.5 py-0.5 rounded-full text-xs bg-[#F59E0B]/15 text-[#F59E0B]">● Pending</span>
              <span className="font-medium">Anna Spirid</span>
              <span className="text-[#8A8F98]">Activity · Retainer</span>
              <span className="font-semibold text-[#6CA4FF] tabular-nums">$2,080.00</span>
            </div>
          </div>

          {/* Right 4 Cols: Detail Inspector + Sticky Action Buttons */}
          <aside className="lg:col-span-4 rounded-[22px] p-6 bg-gradient-to-b from-[#1E1F23] to-[#141518] border border-white/[0.08] flex flex-col justify-between gap-5">
            <div>
              <p className="text-[11px] uppercase tracking-wider text-[#6B707D]">Invoice Detail</p>
              <div className="mt-1 flex items-center justify-between">
                <h3 className="text-xl font-semibold">Anna Spirid</h3>
                <span className="px-2.5 py-1 rounded-full text-xs bg-[#F59E0B]/15 text-[#F59E0B]">● Pending</span>
              </div>
              <div className="mt-4 flex items-baseline justify-between">
                <span className="text-4xl font-bold tabular-nums">$2,080.00</span>
                <span className="text-xs text-[#6CA4FF]">Due Sep 9, 2026</span>
              </div>
              <div className="mt-5 p-4 rounded-2xl bg-[#111216] border border-white/[0.06] space-y-2.5 text-xs">
                <div className="flex justify-between"><span className="text-[#6B707D]">Invoice ID</span><span className="tabular-nums">#INV-2026-0909</span></div>
                <div className="flex justify-between"><span className="text-[#6B707D]">Payment Method</span><span>ACH Wire Transfer</span></div>
                <div className="flex justify-between"><span className="text-[#6B707D]">Client Reliability</span><span className="text-[#34D399]">94% On-time</span></div>
              </div>
            </div>
            <div className="grid grid-cols-2 gap-3 pt-2">
              <button className="h-11 rounded-full border border-white/15 text-xs font-medium hover:bg-white/5">
                Download PDF
              </button>
              <button className="h-11 rounded-full bg-white text-[#090A0D] text-xs font-semibold hover:opacity-90">
                Send Reminder
              </button>
            </div>
          </aside>
        </section>
      </div>
    </div>
  );
}
```

---

## 模板 03：左右分屏工作台（Split View）

适用：高频切换对象 + 深度看数（右侧固定 `360px` 可筛选列表 + 左侧无边框账户操作栏 + 下方合并单卡内部仅用 `1px` 细线分隔）。

```tsx
export function SplitViewWorkbench() {
  return (
    <div className="min-h-screen bg-[#050506] text-[#F5F6F8] flex flex-col">
      {/* Top Bar */}
      <header className="h-16 px-7 border-b border-white/[0.08] flex items-center justify-between">
        <h1 className="text-lg font-semibold">Overview</h1>
        <input
          placeholder="Search..."
          className="w-64 h-9 px-4 rounded-full bg-[#15161B] border border-white/[0.08] text-xs outline-none"
        />
      </header>

      {/* Split Body */}
      <div className="flex-1 flex flex-col lg:flex-row">
        {/* Left Main Workspace (flex-1) */}
        <main className="flex-1 p-7 flex flex-col gap-5">
          {/* Account Action Bar (No outer card border — sits directly on canvas) */}
          <div className="flex flex-wrap items-center justify-between gap-4">
            <div>
              <h2 className="text-xl font-semibold">Anna Spirid · Account Overview</h2>
              <p className="text-xs text-[#8A8F98] mt-1 tabular-nums">
                Due Sep 9, 2026 · Annual Revenue Contribution $28,165
              </p>
            </div>
            <div className="flex items-center gap-3">
              <button className="h-10 px-5 rounded-full border border-white/15 text-xs font-medium hover:bg-white/5">
                Schedule Call
              </button>
              <button className="h-10 px-5 rounded-full bg-white text-[#090A0D] text-xs font-semibold">
                Approve Invoice
              </button>
            </div>
          </div>

          {/* Single Unified Workspace Card — Internal 1px Hairline Dividers ONLY */}
          <section className="flex-1 rounded-[24px] bg-gradient-to-b from-[#1E1F23] to-[#141518] border border-white/[0.08] flex flex-col overflow-hidden">
            {/* Upper Region: Revenue History */}
            <div className="p-6 border-b border-white/[0.07] min-h-[340px] flex flex-col justify-between">
              <div>
                <p className="text-sm text-[#A1A6B3]">Revenue History</p>
                <p className="mt-1 text-3xl font-bold tabular-nums">$28,165</p>
              </div>
              <div className="mt-4 flex-1 rounded-2xl bg-white/[0.02] flex items-center justify-center text-xs text-[#6B707D]">
                [历史营收柱状图]
              </div>
            </div>

            {/* Lower Region: Divided ONLY by a single 1px vertical hairline */}
            <div className="grid grid-cols-1 md:grid-cols-2 divide-y md:divide-y-0 md:divide-x divide-white/[0.07] flex-1">
              <div className="p-6 min-h-[280px]">
                <h3 className="text-sm font-medium text-[#A1A6B3]">Spending</h3>
                <div className="mt-4 h-48 rounded-2xl bg-white/[0.02] flex items-center justify-center text-xs text-[#6B707D]">
                  [消费结构环形图]
                </div>
              </div>
              <div className="p-6 min-h-[280px] flex flex-col justify-between">
                <div>
                  <h3 className="text-sm font-medium">✦ How can I help you?</h3>
                  <p className="mt-2 text-xs text-[#8A8F98] leading-relaxed">
                    Anna Spirid's payment score is 76 with balanced spending across 7 categories.
                  </p>
                </div>
                <input
                  placeholder="Ask about Anna Spirid's account..."
                  className="mt-4 h-10 px-4 rounded-full bg-[#0F1014] border border-white/[0.08] text-xs outline-none"
                />
              </div>
            </div>
          </section>
        </main>

        {/* Right Fixed 360px Filterable List Pane */}
        <aside className="w-full lg:w-[360px] shrink-0 bg-[#0B0C0F] border-t lg:border-t-0 lg:border-l border-white/[0.08] p-5 flex flex-col gap-3">
          <input
            placeholder="Filter invoices & accounts..."
            className="h-10 px-4 rounded-full bg-[#15161B] border border-white/[0.08] text-xs outline-none"
          />
          <div className="grid grid-cols-4 gap-1 p-1 rounded-full bg-[#141519] text-[11px] text-center">
            <button className="py-1.5 rounded-full bg-white text-[#090A0D] font-semibold">All (6)</button>
            <button className="py-1.5 text-[#8A8F98]">Pending</button>
            <button className="py-1.5 text-[#8A8F98]">Unpaid</button>
            <button className="py-1.5 text-[#8A8F98]">Paid</button>
          </div>
          {/* Active Selected Item */}
          <div className="p-4 rounded-2xl bg-[#2F6BFF]/15 border border-[#5B9BFF]/60 cursor-pointer">
            <div className="flex justify-between text-sm font-medium">
              <span>Anna Spirid</span>
              <span className="text-[#6CA4FF] tabular-nums">$2,080.00</span>
            </div>
            <div className="mt-3 flex items-center justify-between text-xs">
              <span className="px-2 py-0.5 rounded-full bg-[#F59E0B]/15 text-[#F59E0B]">● Pending</span>
              <span className="text-[#6CA4FF]">Sep 9 · Selected</span>
            </div>
          </div>
        </aside>
      </div>
    </div>
  );
}
```

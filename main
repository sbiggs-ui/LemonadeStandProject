import React, { useEffect, useMemo, useState } from "react";
import { Card, CardContent, CardHeader, CardTitle, CardDescription } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Badge } from "@/components/ui/badge";
import { Separator } from "@/components/ui/separator";
import { Tabs, TabsContent, TabsList, TabsTrigger } from "@/components/ui/tabs";
import { Accordion, AccordionContent, AccordionItem, AccordionTrigger } from "@/components/ui/accordion";
import { Switch } from "@/components/ui/switch";
import { Label } from "@/components/ui/label";

// Emoji icon components (offline-safe)
const I = ({ children, className = "" }) => (
  <span className={`inline-flex items-center justify-center ${className}`} aria-hidden>
    {children}
  </span>
);
const Icon = {
  Lemon: (p) => <I {...p}>🍋</I>,
  Sun: (p) => <I {...p}>☀️</I>,
  Clipboard: (p) => <I {...p}>📋</I>,
  Check: (p) => <I {...p}>✅</I>,
  Money: (p) => <I {...p}>💲</I>,
  Cart: (p) => <I {...p}>🧾</I>,
  Box: (p) => <I {...p}>📦</I>,
  Shield: (p) => <I {...p}>🛡️</I>,
  Recipe: (p) => <I {...p}>🥤</I>,
  Goal: (p) => <I {...p}>🎯</I>,
  Trash: (p) => <I {...p}>🗑️</I>,
  Water: (p) => <I {...p}>🚰</I>,
  Clock: (p) => <I {...p}>🕒</I>,
  Print: (p) => <I {...p}>🖨️</I>,
  Sparkle: (p) => <I {...p}>✨</I>,
};

function MiniCard({ title, children, right }) {
  return (
    <div className="rounded-2xl border bg-card p-4 shadow-sm">
      <div className="mb-2 flex items-start justify-between gap-3">
        <div className="text-sm font-semibold">{title}</div>
        {right ? <div className="text-xs text-muted-foreground">{right}</div> : null}
      </div>
      <div className="text-sm text-muted-foreground leading-relaxed">{children}</div>
    </div>
  );
}

function SectionHeader({ icon: IconComp, title, subtitle }) {
  return (
    <div className="flex items-start gap-3">
      <div className="mt-1 rounded-2xl bg-muted p-2 shadow-sm">
        <IconComp className="h-5 w-5" />
      </div>
      <div>
        <h2 className="text-xl font-semibold tracking-tight">{title}</h2>
        {subtitle ? <p className="text-sm text-muted-foreground">{subtitle}</p> : null}
      </div>
    </div>
  );
}

function BulletList({ items }) {
  return (
    <ul className="space-y-2">
      {items.map((t, i) => (
        <li key={i} className="flex gap-2">
          <Icon.Check className="mt-0.5 h-4 w-4 shrink-0" />
          <span className="leading-relaxed">{t}</span>
        </li>
      ))}
    </ul>
  );
}

function formatMoney(n) {
  const v = Number.isFinite(n) ? n : 0;
  return v.toLocaleString(undefined, { style: "currency", currency: "USD" });
}

function clamp(n, min, max) {
  return Math.max(min, Math.min(max, n));
}

export default function SunnySipsLemonadeStand() {
  // --- Brand / goals (editable)
  const [standName, setStandName] = useState("Sunny Sips Lemonade");
  const [kidName, setKidName] = useState("My Niece");
  const [goalText, setGoalText] = useState("Save up for something special and learn how to run a business!");
  const [donatePct, setDonatePct] = useState(0);

  // --- POS settings
  const [price, setPrice] = useState(1.0);
  const [taxRate, setTaxRate] = useState(0);
  const [useTax, setUseTax] = useState(false);

  // --- Inventory + cost model (defaults are editable)
  const [inv, setInv] = useState({
    lemons: 24,
    sugarLb: 4,
    cups: 80,
    iceLb: 20,
    gloves: 50,
    napkins: 100,
  });

  const [unitCosts, setUnitCosts] = useState({
    lemonEach: 0.75,
    sugarPerLb: 0.8,
    cupEach: 0.1,
    icePerLb: 0.25, // assumes buying bag ice (~$2.50 for 10 lb)
    gloveEach: 0.05,
    napkinEach: 0.01,
    signSupplies: 4,
    mvapFee: 6.5,
  });

  // --- Recipe + yield assumptions
  const recipe = useMemo(
    () => ({
      yieldCups: 8,
      lemonsPerPitcher: 6,
      sugarCupsPerPitcher: 1,
      sugarLbPerCup: 0.5 / 1.0, // approx: 1 cup sugar ~ 0.5 lb
      iceLbPerCup: 0.25,
    }),
    []
  );

  // --- POS cart
  const [cartQty, setCartQty] = useState(0);
  const [cashReceived, setCashReceived] = useState(0);
  const [salesLog, setSalesLog] = useState([]); // {ts, qty, subtotal, tax, total, cash, change}

  // --- To-do checklist state
  const defaultTodo = useMemo(
    () => ({
      setup: {
        "Wash hands and tie hair back": true,
        "Put on single-use gloves (for handling cups/lemonade)": false,
        "Set out lidded trash can": false,
        "Set up stand at least 15 ft from curb": false,
        "Make sure we are 25 ft from hydrants/intersections": false,
        "Put price sign on the stand": false,
        "Cooler packed with ice (tap-water ice OK)": false,
      },
      during: {
        "Use scoop for ice (no hands)": false,
        "Don’t touch cup rims": false,
        "Keep lemonade cold": false,
        "Take water breaks + stay in shade": false,
        "Be kind: smile + say thank you": false,
      },
      close: {
        "Stop sales by 5:00 PM": false,
        "Clean up cups/napkins within 50 ft": false,
        "Dump liquid waste into home sewer (not street/gutter)": false,
        "Remove all stand items within 30 minutes": false,
        "Count cash with parent": false,
        "Write what we learned today": false,
      },
    }),
    []
  );

  const [todo, setTodo] = useState(defaultTodo);

  // --- Derived metrics
  const pitchesPossible = useMemo(() => {
    const byLemons = Math.floor(inv.lemons / recipe.lemonsPerPitcher);

    // sugar: convert available lbs into cups
    const sugarCupsAvail = inv.sugarLb / 0.5; // 1 cup ~0.5 lb
    const bySugar = Math.floor(sugarCupsAvail / recipe.sugarCupsPerPitcher);

    const byCups = Math.floor(inv.cups / recipe.yieldCups);

    // ice optional constraint for cost model; not strictly required if customers skip ice
    const cupsIcePossible = Math.floor(inv.iceLb / recipe.iceLbPerCup);
    const byIce = Math.floor(cupsIcePossible / recipe.yieldCups);

    return {
      byLemons,
      bySugar,
      byCups,
      byIce,
      maxPitchers: Math.max(0, Math.min(byLemons, bySugar, byCups, byIce)),
    };
  }, [inv, recipe]);

  const cupsPossible = useMemo(() => pitchesPossible.maxPitchers * recipe.yieldCups, [pitchesPossible, recipe]);

  const variableCostPerCup = useMemo(() => {
    // lemons cost per pitcher
    const lemonsCostPerPitcher = recipe.lemonsPerPitcher * unitCosts.lemonEach;
    const sugarLbPerPitcher = recipe.sugarCupsPerPitcher * 0.5;
    const sugarCostPerPitcher = sugarLbPerPitcher * unitCosts.sugarPerLb;

    const iceCostPerCup = recipe.iceLbPerCup * unitCosts.icePerLb;
    const cupCost = unitCosts.cupEach;

    const costPerPitcher = lemonsCostPerPitcher + sugarCostPerPitcher + (iceCostPerCup * recipe.yieldCups) + (cupCost * recipe.yieldCups);
    return costPerPitcher / recipe.yieldCups;
  }, [recipe, unitCosts]);

  const grossProfitPerCup = useMemo(() => {
    const p = Number(price) || 0;
    return p - variableCostPerCup;
  }, [price, variableCostPerCup]);

  const startupCosts = useMemo(() => {
    // Treat these as one-time items for the day/season
    const sign = unitCosts.signSupplies;
    const permit = unitCosts.mvapFee;
    // Optional: gloves/napkins are partly variable, but families often buy a pack upfront
    const basicSupplies = 0;
    return {
      sign,
      permit,
      basicSupplies,
      total: sign + permit + basicSupplies,
    };
  }, [unitCosts]);

  const breakEvenCups = useMemo(() => {
    const gp = grossProfitPerCup;
    if (gp <= 0) return Infinity;
    return Math.ceil(startupCosts.total / gp);
  }, [grossProfitPerCup, startupCosts]);

  const totals = useMemo(() => {
    const qty = cartQty;
    const subtotal = qty * (Number(price) || 0);
    const tax = useTax ? subtotal * (Number(taxRate) || 0) : 0;
    const total = subtotal + tax;
    const cash = Number(cashReceived) || 0;
    const change = cash - total;
    return { qty, subtotal, tax, total, cash, change };
  }, [cartQty, price, useTax, taxRate, cashReceived]);

  const totalSoldCups = useMemo(() => salesLog.reduce((a, s) => a + s.qty, 0), [salesLog]);
  const totalRevenue = useMemo(() => salesLog.reduce((a, s) => a + s.total, 0), [salesLog]);
  const estVariableCost = useMemo(() => totalSoldCups * variableCostPerCup, [totalSoldCups, variableCostPerCup]);
  const estGrossProfit = useMemo(() => totalRevenue - estVariableCost, [totalRevenue, estVariableCost]);
  const estDonation = useMemo(() => (donatePct > 0 ? estGrossProfit * (donatePct / 100) : 0), [estGrossProfit, donatePct]);

  // --- Helpers
  function updateInv(key, value) {
    setInv((prev) => ({ ...prev, [key]: Math.max(0, Number(value) || 0) }));
  }

  function updateCost(key, value) {
    setUnitCosts((prev) => ({ ...prev, [key]: Math.max(0, Number(value) || 0) }));
  }

  function toggleTodo(group, item) {
    setTodo((prev) => ({
      ...prev,
      [group]: { ...prev[group], [item]: !prev[group][item] },
    }));
  }

  function resetTodo() {
    setTodo(defaultTodo);
  }

  function ringSale() {
    if (totals.qty <= 0) return;
    if (useTax && (Number(taxRate) || 0) < 0) return;

    // Inventory consumption: 1 cup uses 1 cup + ice + fractional pitcher inputs.
    // For simplicity: deduct cups + ice; lemons/sugar deducted per full pitcher as user makes pitchers.
    // But we CAN provide an estimated "cups remaining" and allow manual pitcher-making.

    // Cash validation for change
    if (totals.cash < totals.total) return;

    const entry = {
      ts: new Date().toISOString(),
      qty: totals.qty,
      subtotal: totals.subtotal,
      tax: totals.tax,
      total: totals.total,
      cash: totals.cash,
      change: totals.change,
    };

    // Deduct cups + napkins as typical consumption
    setInv((prev) => ({
      ...prev,
      cups: Math.max(0, prev.cups - totals.qty),
      napkins: Math.max(0, prev.napkins - totals.qty),
      iceLb: Math.max(0, prev.iceLb - totals.qty * recipe.iceLbPerCup),
    }));

    setSalesLog((prev) => [entry, ...prev]);
    setCartQty(0);
    setCashReceived(0);
  }

  function clearSales() {
    setSalesLog([]);
  }

  function makePitcher() {
    // Deduct lemons + sugar from inventory when a pitcher is made
    const needLemons = recipe.lemonsPerPitcher;
    const needSugarLb = recipe.sugarCupsPerPitcher * 0.5;

    setInv((prev) => {
      if (prev.lemons < needLemons || prev.sugarLb < needSugarLb) return prev;
      return {
        ...prev,
        lemons: prev.lemons - needLemons,
        sugarLb: Number((prev.sugarLb - needSugarLb).toFixed(2)),
      };
    });
  }

  // Slightly nicer defaults for tax rate UI
  useEffect(() => {
    if (!useTax) setTaxRate(0);
  }, [useTax]);

  const pages = [
    { key: "home", label: "Home", icon: Icon.Sparkle },
    { key: "pos", label: "Point of Sale", icon: Icon.Cart },
    { key: "todo", label: "Daily To‑Do", icon: Icon.Clipboard },
    { key: "recipe", label: "Recipes", icon: Icon.Recipe },
    { key: "inventory", label: "Inventory & Costs", icon: Icon.Box },
    { key: "compliance", label: "Compliance (Parents)", icon: Icon.Shield },
  ];

  const [active, setActive] = useState("home");

  return (
    <div className="min-h-screen bg-gradient-to-b from-background to-muted/30">
      <header className="sticky top-0 z-20 border-b bg-background/80 backdrop-blur">
        <div className="mx-auto flex max-w-6xl items-center justify-between gap-3 px-4 py-3">
          <div className="flex items-center gap-3">
            <div className="rounded-2xl bg-muted p-2 shadow-sm">
              <Icon.Lemon className="h-5 w-5" />
            </div>
            <div>
              <div className="text-base font-semibold leading-tight">{standName}</div>
              <div className="text-xs text-muted-foreground">Kid-friendly stand planner + POS • South Bend–ready</div>
            </div>
          </div>

          <div className="hidden md:flex items-center gap-2">
            <Button variant="secondary" className="rounded-2xl" onClick={() => window.print()}>
              <Icon.Print className="mr-2 h-4 w-4" /> Print
            </Button>
          </div>
        </div>
      </header>

      <main className="mx-auto max-w-6xl px-4 py-8">
        <div className="grid gap-4 md:grid-cols-12">
          {/* Sidebar */}
          <Card className="rounded-3xl md:col-span-3">
            <CardHeader>
              <CardTitle className="text-lg">Navigate</CardTitle>
              <CardDescription>Switch sections anytime.</CardDescription>
            </CardHeader>
            <CardContent className="space-y-2">
              {pages.map((p) => (
                <Button
                  key={p.key}
                  variant={active === p.key ? "default" : "secondary"}
                  className="w-full justify-start rounded-2xl"
                  onClick={() => setActive(p.key)}
                >
                  <p.icon className="mr-2 h-4 w-4" /> {p.label}
                </Button>
              ))}
              <Separator className="my-3" />
              <div className="rounded-2xl border bg-muted/40 p-3 text-xs text-muted-foreground">
                Tip: Parents can review the <span className="font-semibold">Compliance</span> tab before opening day.
              </div>
            </CardContent>
          </Card>

          {/* Main */}
          <div className="md:col-span-9 space-y-4">
            {active === "home" ? (
              <Card className="rounded-3xl">
                <CardHeader>
                  <SectionHeader
                    icon={Icon.Sparkle}
                    title="Welcome!"
                    subtitle="A fun, safe, and organized lemonade stand plan—made for a 10‑year‑old and her parents."
                  />
                </CardHeader>
                <CardContent className="space-y-4">
                  <div className="grid gap-3 md:grid-cols-3">
                    <MiniCard title="Stand name">
                      <Input value={standName} onChange={(e) => setStandName(e.target.value)} />
                      <div className="mt-2 text-xs">Idea: “Sunny Sips” is cheerful and easy to remember.</div>
                    </MiniCard>
                    <MiniCard title="Kid entrepreneur">
                      <Input value={kidName} onChange={(e) => setKidName(e.target.value)} placeholder="Name" />
                      <div className="mt-2 text-xs">This name appears on the goals and POS screen.</div>
                    </MiniCard>
                    <MiniCard title="Main goal">
                      <Input value={goalText} onChange={(e) => setGoalText(e.target.value)} placeholder="What are we working toward?" />
                      <div className="mt-2 text-xs">Example: “Save for a bike and learn business skills.”</div>
                    </MiniCard>
                  </div>

                  <div className="grid gap-3 md:grid-cols-2">
                    <MiniCard title="What we’re building" right="Quick overview">
                      <BulletList
                        items={[
                          "A daily checklist so nothing is forgotten",
                          "A consistent recipe that tastes great",
                          "Inventory + cost tracking",
                          "A kid-friendly point of sale (POS)",
                          "A parent-focused compliance section",
                        ]}
                      />
                    </MiniCard>
                    <MiniCard title="Today’s focus" right="For the kid">
                      <div className="space-y-2">
                        <div>
                          <span className="font-semibold">{kidName}</span> is opening this stand to:
                        </div>
                        <BulletList items={[goalText, "Practice being kind to customers", "Learn money math"]} />
                        <div className="mt-2 flex items-center gap-3">
                          <Label className="text-xs">Donate some profit?</Label>
                          <Input
                            className="w-24"
                            type="number"
                            value={donatePct}
                            onChange={(e) => setDonatePct(clamp(Number(e.target.value) || 0, 0, 100))}
                          />
                          <span className="text-xs text-muted-foreground">%</span>
                        </div>
                      </div>
                    </MiniCard>
                  </div>

                  <div className="flex flex-wrap gap-2">
                    <Badge className="rounded-2xl" variant="secondary">South Bend climate plan</Badge>
                    <Badge className="rounded-2xl" variant="secondary">Inventory + cost model</Badge>
                    <Badge className="rounded-2xl" variant="secondary">Parent compliance checklist</Badge>
                    <Badge className="rounded-2xl" variant="secondary">Kid-safe POS</Badge>
                  </div>
                </CardContent>
              </Card>
            ) : null}

            {active === "pos" ? (
              <Card className="rounded-3xl">
                <CardHeader>
                  <SectionHeader
                    icon={Icon.Cart}
                    title="Point of Sale"
                    subtitle="Tap cups, take cash, and the app calculates change."
                  />
                </CardHeader>
                <CardContent className="space-y-4">
                  <div className="grid gap-3 md:grid-cols-3">
                    <MiniCard title="Price per cup">
                      <div className="flex items-center gap-2">
                        <span className="text-sm">$</span>
                        <Input type="number" value={price} onChange={(e) => setPrice(Number(e.target.value) || 0)} />
                      </div>
                      <div className="mt-2 text-xs">Tip: $1 is simplest for making change.</div>
                    </MiniCard>

                    <MiniCard title="Tax" right="Optional">
                      <div className="flex items-center justify-between gap-3">
                        <div className="text-xs text-muted-foreground">Turn on only if you choose to collect sales tax.</div>
                        <Switch checked={useTax} onCheckedChange={setUseTax} />
                      </div>
                      <div className="mt-2 flex items-center gap-2">
                        <Input
                          type="number"
                          disabled={!useTax}
                          value={taxRate}
                          onChange={(e) => setTaxRate(Number(e.target.value) || 0)}
                        />
                        <span className="text-xs text-muted-foreground">rate (e.g., 0.07)</span>
                      </div>
                    </MiniCard>

                    <MiniCard title="Cups remaining (estimate)">
                      <div className="text-2xl font-semibold text-foreground">{inv.cups}</div>
                      <div className="mt-1 text-xs">Inventory decreases when you ring a sale.</div>
                    </MiniCard>
                  </div>

                  <div className="grid gap-3 md:grid-cols-2">
                    <MiniCard title="Order">
                      <div className="flex items-center gap-3">
                        <Button className="rounded-2xl" variant="secondary" onClick={() => setCartQty((q) => Math.max(0, q - 1))}>
                          −
                        </Button>
                        <div className="text-3xl font-semibold">{cartQty}</div>
                        <Button className="rounded-2xl" onClick={() => setCartQty((q) => q + 1)}>
                          +
                        </Button>
                        <div className="ml-auto text-sm text-muted-foreground">cups</div>
                      </div>
                      <Separator className="my-3" />
                      <div className="grid gap-2 text-sm">
                        <div className="flex justify-between"><span>Subtotal</span><span className="font-medium">{formatMoney(totals.subtotal)}</span></div>
                        <div className="flex justify-between"><span>Tax</span><span className="font-medium">{formatMoney(totals.tax)}</span></div>
                        <div className="flex justify-between text-base"><span>Total</span><span className="font-semibold">{formatMoney(totals.total)}</span></div>
                      </div>
                    </MiniCard>

                    <MiniCard title="Cash received">
                      <div className="flex items-center gap-2">
                        <span className="text-sm">$</span>
                        <Input type="number" value={cashReceived} onChange={(e) => setCashReceived(Number(e.target.value) || 0)} />
                      </div>
                      <div className="mt-3 rounded-xl border bg-muted/40 p-3">
                        <div className="flex justify-between">
                          <span className="text-sm">Change</span>
                          <span className={`text-sm font-semibold ${totals.change < 0 ? "text-destructive" : "text-foreground"}`}>
                            {formatMoney(totals.change)}
                          </span>
                        </div>
                        {totals.change < 0 ? (
                          <div className="mt-1 text-xs text-destructive">Need more cash to complete this sale.</div>
                        ) : (
                          <div className="mt-1 text-xs text-muted-foreground">If change is $0.00, it’s exact cash.</div>
                        )}
                      </div>
                      <div className="mt-3 flex gap-2">
                        <Button className="rounded-2xl w-full" onClick={ringSale} disabled={cartQty <= 0 || totals.change < 0}>
                          Ring Sale
                        </Button>
                        <Button className="rounded-2xl" variant="secondary" onClick={() => { setCartQty(0); setCashReceived(0); }}>
                          Clear
                        </Button>
                      </div>
                    </MiniCard>
                  </div>

                  <div className="grid gap-3 md:grid-cols-3">
                    <MiniCard title="Sales today" right="auto-calculated">
                      <div className="text-2xl font-semibold text-foreground">{totalSoldCups} cups</div>
                      <div className="mt-1 text-xs">Revenue: {formatMoney(totalRevenue)}</div>
                    </MiniCard>
                    <MiniCard title="Estimated gross profit" right="revenue − ingredients">
                      <div className="text-2xl font-semibold text-foreground">{formatMoney(estGrossProfit)}</div>
                      <div className="mt-1 text-xs">Variable cost estimate: {formatMoney(estVariableCost)}</div>
                    </MiniCard>
                    <MiniCard title="Donation estimate" right={donatePct ? `${donatePct}%` : "off"}>
                      <div className="text-2xl font-semibold text-foreground">{formatMoney(estDonation)}</div>
                      <div className="mt-1 text-xs">(Calculated from estimated gross profit.)</div>
                    </MiniCard>
                  </div>

                  <MiniCard title="Sales log" right="latest first">
                    <div className="flex items-center justify-between gap-2">
                      <div className="text-xs text-muted-foreground">Tip: Use this to count cups and money with a parent at the end.</div>
                      <Button variant="secondary" className="rounded-2xl" onClick={clearSales}>Clear Log</Button>
                    </div>
                    <div className="mt-3 overflow-x-auto">
                      <table className="w-full text-sm">
                        <thead>
                          <tr className="text-left text-muted-foreground">
                            <th className="py-2 pr-2">Time</th>
                            <th className="py-2 pr-2">Qty</th>
                            <th className="py-2 pr-2">Total</th>
                            <th className="py-2 pr-2">Cash</th>
                            <th className="py-2 pr-2">Change</th>
                          </tr>
                        </thead>
                        <tbody>
                          {salesLog.length ? salesLog.slice(0, 12).map((s, idx) => (
                            <tr key={idx} className="border-t">
                              <td className="py-2 pr-2">{new Date(s.ts).toLocaleTimeString([], { hour: "2-digit", minute: "2-digit" })}</td>
                              <td className="py-2 pr-2">{s.qty}</td>
                              <td className="py-2 pr-2 font-medium">{formatMoney(s.total)}</td>
                              <td className="py-2 pr-2">{formatMoney(s.cash)}</td>
                              <td className="py-2 pr-2">{formatMoney(s.change)}</td>
                            </tr>
                          )) : (
                            <tr>
                              <td className="py-3 text-muted-foreground" colSpan={5}>No sales yet. Add cups and ring the first sale!</td>
                            </tr>
                          )}
                        </tbody>
                      </table>
                    </div>
                  </MiniCard>
                </CardContent>
              </Card>
            ) : null}

            {active === "todo" ? (
              <Card className="rounded-3xl">
                <CardHeader>
                  <SectionHeader
                    icon={Icon.Clipboard}
                    title="Daily To‑Do Lists"
                    subtitle="Tap to check items off. Parents can reset the list for the next day."
                  />
                </CardHeader>
                <CardContent className="space-y-4">
                  <div className="flex flex-wrap items-center justify-between gap-2">
                    <div className="text-xs text-muted-foreground">This checklist includes the most important compliance and safety steps.</div>
                    <Button variant="secondary" className="rounded-2xl" onClick={resetTodo}>Reset for New Day</Button>
                  </div>

                  <div className="grid gap-3 md:grid-cols-3">
                    <MiniCard title="Before opening (setup)">
                      <div className="space-y-2">
                        {Object.keys(todo.setup).map((k) => (
                          <button
                            key={k}
                            className={`w-full rounded-xl border px-3 py-2 text-left text-sm ${todo.setup[k] ? "bg-muted/60" : "bg-background"}`}
                            onClick={() => toggleTodo("setup", k)}
                          >
                            <span className="mr-2">{todo.setup[k] ? "✅" : "⬜"}</span>
                            {k}
                          </button>
                        ))}
                      </div>
                    </MiniCard>

                    <MiniCard title="While selling">
                      <div className="space-y-2">
                        {Object.keys(todo.during).map((k) => (
                          <button
                            key={k}
                            className={`w-full rounded-xl border px-3 py-2 text-left text-sm ${todo.during[k] ? "bg-muted/60" : "bg-background"}`}
                            onClick={() => toggleTodo("during", k)}
                          >
                            <span className="mr-2">{todo.during[k] ? "✅" : "⬜"}</span>
                            {k}
                          </button>
                        ))}
                      </div>
                    </MiniCard>

                    <MiniCard title="Closing time">
                      <div className="space-y-2">
                        {Object.keys(todo.close).map((k) => (
                          <button
                            key={k}
                            className={`w-full rounded-xl border px-3 py-2 text-left text-sm ${todo.close[k] ? "bg-muted/60" : "bg-background"}`}
                            onClick={() => toggleTodo("close", k)}
                          >
                            <span className="mr-2">{todo.close[k] ? "✅" : "⬜"}</span>
                            {k}
                          </button>
                        ))}
                      </div>
                    </MiniCard>
                  </div>
                </CardContent>
              </Card>
            ) : null}

            {active === "recipe" ? (
              <Card className="rounded-3xl">
                <CardHeader>
                  <SectionHeader
                    icon={Icon.Recipe}
                    title="Recipes"
                    subtitle="A consistent recipe makes customers happy—and helps planning costs."
                  />
                </CardHeader>
                <CardContent className="space-y-4">
                  <div className="grid gap-3 md:grid-cols-2">
                    <MiniCard title="Classic Lemonade (1 pitcher ≈ 8 cups)">
                      <ul className="list-disc pl-5 space-y-1">
                        <li>6 lemons (about 1 cup juice)</li>
                        <li>1 cup sugar</li>
                        <li>6 cups cold municipal tap water</li>
                        <li>Ice</li>
                      </ul>
                      <Separator className="my-3" />
                      <ol className="list-decimal pl-5 space-y-1">
                        <li>Wash lemons.</li>
                        <li>Juice lemons (adult helps).</li>
                        <li>Mix lemon juice + sugar until dissolved.</li>
                        <li>Add water and stir.</li>
                        <li>Taste: add a little water if too strong.</li>
                        <li>Keep cold in cooler.</li>
                      </ol>
                    </MiniCard>

                    <MiniCard title="Scaling up (quick math)">
                      <div className="space-y-2">
                        <div className="text-sm text-muted-foreground">For each pitcher (8 cups):</div>
                        <BulletList items={["+6 lemons", "+1 cup sugar", "+6 cups water", "Keep ice stocked"]} />
                        <Separator className="my-3" />
                        <div className="text-sm">
                          <span className="font-semibold">Make a pitcher</span> button (inventory helper):
                        </div>
                        <Button className="rounded-2xl" variant="secondary" onClick={makePitcher}>
                          I made 1 pitcher (use lemons + sugar)
                        </Button>
                        <div className="mt-2 text-xs text-muted-foreground">
                          This subtracts lemons + sugar from inventory. (Cups subtract when you ring sales.)
                        </div>
                      </div>
                    </MiniCard>
                  </div>

                  <MiniCard title="Food safety reminders">
                    <BulletList
                      items={[
                        "Use gloves when handling cups/lemonade",
                        "Use scoop for ice (no hands)",
                        "Don’t touch cup rims",
                        "Keep lemonade cold",
                        "Wash hands after breaks",
                      ]}
                    />
                  </MiniCard>
                </CardContent>
              </Card>
            ) : null}

            {active === "inventory" ? (
              <Card className="rounded-3xl">
                <CardHeader>
                  <SectionHeader
                    icon={Icon.Box}
                    title="Inventory & Cost Model"
                    subtitle="Track supplies, estimate how many cups you can sell, and see break-even." 
                  />
                </CardHeader>
                <CardContent className="space-y-4">
                  <div className="grid gap-3 md:grid-cols-3">
                    <MiniCard title="Cups possible today" right="based on lemons/sugar/cups/ice">
                      <div className="text-3xl font-semibold text-foreground">{cupsPossible}</div>
                      <div className="mt-1 text-xs">Max pitchers: {pitchesPossible.maxPitchers}</div>
                    </MiniCard>
                    <MiniCard title="Variable cost per cup" right="ingredients + cup + ice">
                      <div className="text-3xl font-semibold text-foreground">{formatMoney(variableCostPerCup)}</div>
                      <div className="mt-1 text-xs">Gross profit per cup: {formatMoney(grossProfitPerCup)}</div>
                    </MiniCard>
                    <MiniCard title="Break-even" right="startup ÷ profit/cup">
                      <div className="text-3xl font-semibold text-foreground">
                        {breakEvenCups === Infinity ? "∞" : breakEvenCups}
                      </div>
                      <div className="mt-1 text-xs">Startup: {formatMoney(startupCosts.total)}</div>
                    </MiniCard>
                  </div>

                  <div className="grid gap-3 md:grid-cols-2">
                    <Card className="rounded-3xl">
                      <CardHeader>
                        <CardTitle className="text-base">Inventory counts</CardTitle>
                        <CardDescription>Change these as you shop or run out.</CardDescription>
                      </CardHeader>
                      <CardContent className="space-y-3">
                        <div className="grid grid-cols-2 gap-3">
                          <div>
                            <Label className="text-xs">Lemons (each)</Label>
                            <Input type="number" value={inv.lemons} onChange={(e) => updateInv("lemons", e.target.value)} />
                          </div>
                          <div>
                            <Label className="text-xs">Sugar (lbs)</Label>
                            <Input type="number" value={inv.sugarLb} onChange={(e) => updateInv("sugarLb", e.target.value)} />
                          </div>
                          <div>
                            <Label className="text-xs">Cups (count)</Label>
                            <Input type="number" value={inv.cups} onChange={(e) => updateInv("cups", e.target.value)} />
                          </div>
                          <div>
                            <Label className="text-xs">Ice (lbs)</Label>
                            <Input type="number" value={inv.iceLb} onChange={(e) => updateInv("iceLb", e.target.value)} />
                          </div>
                          <div>
                            <Label className="text-xs">Gloves (count)</Label>
                            <Input type="number" value={inv.gloves} onChange={(e) => updateInv("gloves", e.target.value)} />
                          </div>
                          <div>
                            <Label className="text-xs">Napkins (count)</Label>
                            <Input type="number" value={inv.napkins} onChange={(e) => updateInv("napkins", e.target.value)} />
                          </div>
                        </div>
                        <Separator className="my-2" />
                        <MiniCard title="What limits cups the most?" right="helpful for shopping">
                          <div className="grid gap-1">
                            <div>By lemons: {pitchesPossible.byLemons} pitchers</div>
                            <div>By sugar: {pitchesPossible.bySugar} pitchers</div>
                            <div>By cups: {pitchesPossible.byCups} pitchers</div>
                            <div>By ice: {pitchesPossible.byIce} pitchers</div>
                          </div>
                        </MiniCard>
                      </CardContent>
                    </Card>

                    <Card className="rounded-3xl">
                      <CardHeader>
                        <CardTitle className="text-base">Unit costs</CardTitle>
                        <CardDescription>Edit these to match your store receipts.</CardDescription>
                      </CardHeader>
                      <CardContent className="space-y-3">
                        <div className="grid grid-cols-2 gap-3">
                          <div>
                            <Label className="text-xs">Lemon ($ each)</Label>
                            <Input type="number" value={unitCosts.lemonEach} onChange={(e) => updateCost("lemonEach", e.target.value)} />
                          </div>
                          <div>
                            <Label className="text-xs">Sugar ($ per lb)</Label>
                            <Input type="number" value={unitCosts.sugarPerLb} onChange={(e) => updateCost("sugarPerLb", e.target.value)} />
                          </div>
                          <div>
                            <Label className="text-xs">Cup ($ each)</Label>
                            <Input type="number" value={unitCosts.cupEach} onChange={(e) => updateCost("cupEach", e.target.value)} />
                          </div>
                          <div>
                            <Label className="text-xs">Ice ($ per lb)</Label>
                            <Input type="number" value={unitCosts.icePerLb} onChange={(e) => updateCost("icePerLb", e.target.value)} />
                          </div>
                          <div>
                            <Label className="text-xs">Glove ($ each)</Label>
                            <Input type="number" value={unitCosts.gloveEach} onChange={(e) => updateCost("gloveEach", e.target.value)} />
                          </div>
                          <div>
                            <Label className="text-xs">Napkin ($ each)</Label>
                            <Input type="number" value={unitCosts.napkinEach} onChange={(e) => updateCost("napkinEach", e.target.value)} />
                          </div>
                          <div>
                            <Label className="text-xs">Sign supplies ($)</Label>
                            <Input type="number" value={unitCosts.signSupplies} onChange={(e) => updateCost("signSupplies", e.target.value)} />
                          </div>
                          <div>
                            <Label className="text-xs">MVAP fee ($)</Label>
                            <Input type="number" value={unitCosts.mvapFee} onChange={(e) => updateCost("mvapFee", e.target.value)} />
                          </div>
                        </div>

                        <Separator className="my-2" />
                        <MiniCard title="Money-saving tips" right="keep it simple">
                          <BulletList
                            items={[
                              "Freeze tap-water ice at home (saves $)",
                              "Buy lemons in bags or on sale",
                              "Choose store-brand sugar",
                              "Buy cups in 50–100 packs",
                              "Borrow table, pitcher, cooler",
                              "Keep menu to lemonade only",
                            ]}
                          />
                        </MiniCard>
                      </CardContent>
                    </Card>
                  </div>
                </CardContent>
              </Card>
            ) : null}

            {active === "compliance" ? (
              <Card className="rounded-3xl">
                <CardHeader>
                  <SectionHeader
                    icon={Icon.Shield}
                    title="Compliance (Parents)"
                    subtitle="A simple checklist that matches municipal + HOA rules."
                  />
                </CardHeader>
                <CardContent className="space-y-4">
                  <div className="grid gap-3 md:grid-cols-2">
                    <MiniCard title="Permits (required)">
                      <BulletList
                        items={[
                          "Town permit: MVAP (fee $6.50) before operating",
                          "HOA permit: email-register TVP‑L at least 24 hours before",
                          "Only up to 4 non‑consecutive days per calendar year (and HOA monthly limits—be conservative)",
                        ]}
                      />
                    </MiniCard>

                    <MiniCard title="Hours + days (HOA is stricter)">
                      <BulletList
                        items={[
                          "Operate 11:00 AM – 5:00 PM only",
                          "Weekends or official school holidays only",
                          "Close immediately for storms or unsafe conditions",
                        ]}
                      />
                    </MiniCard>
                  </div>

                  <div className="grid gap-3 md:grid-cols-2">
                    <MiniCard title="Location + setbacks">
                      <BulletList
                        items={[
                          "Stand fully on your lot (not sidewalk/common area)",
                          "At least 15 ft from curb",
                          "At least 25 ft from hydrants, intersections, crosswalks",
                          "Do not block sidewalks/ramps/fire lanes/utility rights-of-way",
                        ]}
                      />
                    </MiniCard>

                    <MiniCard title="Structure + signs">
                      <BulletList
                        items={[
                          "Temporary stand only (no permanent structure)",
                          "Max size: 6 ft high × 5 ft wide × 3 ft deep",
                          "Canopy ≤ 6 ft × 6 ft (optional)",
                          "Signs: max 2 signs, each ≤ 4 sq ft; keep them on the stand",
                          "Price list must be displayed and applied equally",
                        ]}
                      />
                    </MiniCard>
                  </div>

                  <div className="grid gap-3 md:grid-cols-2">
                    <MiniCard title="Water, gloves, trash">
                      <BulletList
                        items={[
                          "Water + ice must be from municipal potable source (tap water)",
                          "Single‑use gloves for handling drinks/cups",
                          "Provide lidded trash can for customers",
                          "Clean area (including sidewalk within ~50 ft) after closing",
                        ]}
                      />
                    </MiniCard>

                    <MiniCard title="Liquid waste (important)">
                      <BulletList
                        items={[
                          "Do NOT dump melted ice or leftover lemonade into street/gutter/storm drain",
                          "Dispose liquid waste via the home sanitary sewer connection",
                          "Remove all remnants of stand promptly after closing",
                        ]}
                      />
                    </MiniCard>
                  </div>

                  <MiniCard title="Products allowed">
                    <BulletList
                      items={[
                        "Lemonade only (safe and simple)",
                        "No complex food, no non-food merchandise",
                        "Keep it low-risk, occasional, and supervised",
                      ]}
                    />
                  </MiniCard>

                  <div className="rounded-2xl border bg-muted/40 p-3 text-xs text-muted-foreground">
                    Educational guidance only. If you ever receive a question from HOA or the town, be polite, show your permits, and follow any on-the-spot safety instructions.
                  </div>
                </CardContent>
              </Card>
            ) : null}
          </div>
        </div>

        <footer className="mt-10 pb-8 text-xs text-muted-foreground">
          <Separator className="mb-4" />
          <div className="flex flex-col gap-2 md:flex-row md:items-center md:justify-between">
            <div>© {standName} • Kid-friendly lemonade stand planner</div>
            <div className="flex flex-wrap items-center gap-2">
              <Badge className="rounded-2xl" variant="outline">POS</Badge>
              <Badge className="rounded-2xl" variant="outline">Daily to-do</Badge>
              <Badge className="rounded-2xl" variant="outline">Inventory</Badge>
              <Badge className="rounded-2xl" variant="outline">Compliance</Badge>
            </div>
          </div>
        </footer>
      </main>

      <style>{`
        @media print {
          header, footer, .no-print { display: none !important; }
          main { padding: 0 !important; }
          .shadow-sm { box-shadow: none !important; }
          button { border: 1px solid #ddd !important; }
        }
      `}</style>
    </div>
  );
}

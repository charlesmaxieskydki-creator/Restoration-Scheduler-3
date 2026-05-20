import React, { useEffect, useMemo, useState } from "react";
import { motion } from "framer-motion";
import {
  AlertTriangle,
  CalendarDays,
  CheckCircle2,
  ChevronLeft,
  ChevronRight,
  ClipboardList,
  Clock,
  Copy,
  Filter,
  Home,
  LayoutGrid,
  ListChecks,
  Mail,
  MapPin,
  Package,
  Phone,
  Plus,
  Save,
  Search,
  Settings,
  ShieldCheck,
  Trash2,
  Users,
  Wrench,
  X,
} from "lucide-react";
import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";

const STORAGE_KEY = "sky-restoration-scheduler-v2";
const SETTINGS_KEY = "sky-restoration-scheduler-settings-v2";
const DAY_NAMES = ["Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"];

const DEFAULT_SETTINGS = {
  companyName: "SKY Restoration DKI",
  scheduleStart: 7,
  scheduleEnd: 18,
  slotDuration: 1,
  defaultDuration: 2,
  showWeekends: true,
  requireInsurance: true,
  warnCrewConflicts: true,
  warnMissingReadiness: true,
  trades: ["Mitigation", "Demo", "Framing", "Electrical", "Plumbing", "Drywall", "Paint", "Flooring", "Cleaning", "Contents", "Roofing", "Inspection"],
  crews: ["Water Mitigation Crew A", "Demo Crew 2", "Drywall Sub 1", "Electrical Partner", "Paint Crew B", "Flooring Sub 3", "Final Clean Team", "Unassigned Crew"],
  phases: ["New intake", "Inspection", "Mitigation", "Demo", "Rebuild", "Punch list", "Final clean", "Closed"],
  customFields: ["Claim #", "Adjuster", "Carrier", "Cause of Loss"],
};

const TRADE_COLORS = {
  Mitigation: "bg-sky-100 text-sky-900 border-sky-300",
  Demo: "bg-orange-100 text-orange-900 border-orange-300",
  Framing: "bg-amber-100 text-amber-900 border-amber-300",
  Electrical: "bg-yellow-100 text-yellow-900 border-yellow-300",
  Plumbing: "bg-cyan-100 text-cyan-900 border-cyan-300",
  Drywall: "bg-violet-100 text-violet-900 border-violet-300",
  Paint: "bg-pink-100 text-pink-900 border-pink-300",
  Flooring: "bg-emerald-100 text-emerald-900 border-emerald-300",
  Cleaning: "bg-slate-100 text-slate-900 border-slate-300",
  Contents: "bg-indigo-100 text-indigo-900 border-indigo-300",
  Roofing: "bg-red-100 text-red-900 border-red-300",
  Inspection: "bg-lime-100 text-lime-900 border-lime-300",
};

const blankJob = {
  name: "",
  address: "",
  customer: "",
  phone: "",
  email: "",
  jobType: "Water Loss",
  trade: "Mitigation",
  crew: "Unassigned Crew",
  day: null,
  start: null,
  duration: 2,
  priority: "Normal",
  status: "Intake",
  phase: "New intake",
  notes: "",
  lossDate: "",
  targetStart: "",
  insuranceCarrier: "",
  claimNumber: "",
  adjuster: "",
  readiness: {
    signedWorkAuth: false,
    moistureMap: false,
    materialSelected: false,
    estimateApproved: false,
    contentsProtected: false,
  },
  custom: {},
};

const initialProjects = [
  {
    ...blankJob,
    id: "p1",
    name: "J&T Property Management",
    address: "1711 O'Brien Ct., Bowling Green, KY",
    customer: "J&T Property Management",
    phone: "270-555-0188",
    email: "manager@example.com",
    jobType: "Water Loss",
    trade: "Mitigation",
    crew: "Water Mitigation Crew A",
    day: 0,
    start: 8,
    duration: 3,
    priority: "High",
    status: "In Progress",
    phase: "Mitigation",
    notes: "Check equipment readings, humidity, and moisture map.",
    claimNumber: "SKY-24018",
    insuranceCarrier: "State Farm",
    readiness: { signedWorkAuth: true, moistureMap: true, materialSelected: false, estimateApproved: true, contentsProtected: true },
  },
  {
    ...blankJob,
    id: "p2",
    name: "Burton Minton",
    address: "6697 Hammonsville Rd., Bonnieville, KY",
    customer: "Burton Minton",
    phone: "270-555-0124",
    email: "burton@example.com",
    jobType: "Fire / Smoke",
    trade: "Demo",
    crew: "Demo Crew 2",
    day: 0,
    start: 13,
    duration: 4,
    priority: "High",
    status: "Scheduled",
    phase: "Demo",
    notes: "Remove affected drywall and flooring after contents are protected.",
    claimNumber: "BM-6697",
    insuranceCarrier: "Farm Bureau",
    readiness: { signedWorkAuth: true, moistureMap: true, materialSelected: false, estimateApproved: true, contentsProtected: true },
  },
  {
    ...blankJob,
    id: "p3",
    name: "Smith Residence",
    address: "Glasgow, KY",
    customer: "Smith",
    phone: "270-555-0143",
    jobType: "Rebuild",
    trade: "Drywall",
    crew: "Drywall Sub 1",
    day: 1,
    start: 9,
    duration: 6,
    priority: "Normal",
    status: "Scheduled",
    phase: "Rebuild",
    notes: "Requires insulation inspection signoff first.",
    readiness: { signedWorkAuth: true, moistureMap: true, materialSelected: true, estimateApproved: true, contentsProtected: true },
  },
  {
    ...blankJob,
    id: "p4",
    name: "Hampton Water Loss",
    address: "Horse Cave, KY",
    customer: "Hampton",
    phone: "270-555-0199",
    jobType: "Water Loss",
    trade: "Flooring",
    crew: "Flooring Sub 3",
    day: 4,
    start: 11,
    duration: 5,
    priority: "High",
    status: "At Risk",
    phase: "Rebuild",
    notes: "Material delivery must be confirmed by Thursday.",
    readiness: { signedWorkAuth: true, moistureMap: true, materialSelected: false, estimateApproved: true, contentsProtected: true },
  },
];

function safeJsonParse(value, fallback) {
  try {
    return value ? JSON.parse(value) : fallback;
  } catch {
    return fallback;
  }
}

function storageGet(key, fallback) {
  try {
    if (typeof window === "undefined" || !window.localStorage) return fallback;
    return safeJsonParse(window.localStorage.getItem(key), fallback);
  } catch {
    return fallback;
  }
}

function storageSet(key, value) {
  try {
    if (typeof window === "undefined" || !window.localStorage) return;
    window.localStorage.setItem(key, JSON.stringify(value));
  } catch {
    // Storage can be unavailable in some preview/sandboxed iframe contexts.
  }
}

function hourLabel(hour) {
  if (hour === null || hour === undefined) return "Unscheduled";
  const suffix = hour >= 12 ? "PM" : "AM";
  const h = hour > 12 ? hour - 12 : hour;
  return `${h}:00 ${suffix}`;
}

function readinessScore(job) {
  const values = Object.values(job.readiness || {});
  if (!values.length) return 0;
  return Math.round((values.filter(Boolean).length / values.length) * 100);
}

function createId() {
  return `p${Date.now()}${Math.floor(Math.random() * 1000)}`;
}

function ProjectCard({ project, compact = false, onDragStart, onClick, conflict = false }) {
  const color = TRADE_COLORS[project.trade] || "bg-gray-100 text-gray-900 border-gray-300";
  const ready = readinessScore(project);
  return (
    <motion.div
      layout
      draggable
      onDragStart={(event) => onDragStart(event, project.id)}
      onClick={() => onClick(project)}
      className={`cursor-grab rounded-2xl border p-3 shadow-sm transition hover:shadow-md ${color}`}
      whileHover={{ scale: 1.01 }}
    >
      <div className="flex items-start justify-between gap-2">
        <div>
          <div className="font-semibold leading-tight">{project.name || "Untitled job"}</div>
          {!compact && <div className="mt-1 text-xs opacity-80">{project.address}</div>}
        </div>
        {(project.status === "At Risk" || conflict || ready < 80) && <AlertTriangle className="h-4 w-4 shrink-0" />}
      </div>
      <div className="mt-2 flex flex-wrap gap-1 text-xs">
        <span className="rounded-full bg-white/60 px-2 py-1">{project.trade}</span>
        <span className="rounded-full bg-white/60 px-2 py-1">{hourLabel(project.start)}</span>
        <span className="rounded-full bg-white/60 px-2 py-1">{project.duration}h</span>
        <span className="rounded-full bg-white/60 px-2 py-1">Ready {ready}%</span>
      </div>
      {!compact && (
        <div className="mt-2 flex items-center gap-1 text-xs opacity-80">
          <Users className="h-3.5 w-3.5" /> {project.crew}
        </div>
      )}
    </motion.div>
  );
}

function StatCard({ icon: Icon, label, value }) {
  return (
    <Card className="rounded-2xl border-0 shadow-sm">
      <CardContent className="flex items-center gap-3 p-4">
        <div className="rounded-2xl bg-slate-100 p-3"><Icon className="h-5 w-5" /></div>
        <div>
          <div className="text-sm text-slate-500">{label}</div>
          <div className="text-2xl font-bold">{value}</div>
        </div>
      </CardContent>
    </Card>
  );
}

function Field({ label, children }) {
  return <label className="space-y-1 text-sm font-medium text-slate-700"><span>{label}</span>{children}</label>;
}

function TextInput(props) {
  return <input {...props} className="w-full rounded-2xl border bg-white px-3 py-2 text-sm outline-none focus:ring-2 focus:ring-slate-300" />;
}

function SelectInput(props) {
  return <select {...props} className="w-full rounded-2xl border bg-white px-3 py-2 text-sm outline-none focus:ring-2 focus:ring-slate-300" />;
}

function JobFormModal({ open, onClose, onSave, settings, editingJob }) {
  const [form, setForm] = useState(blankJob);

  useEffect(() => {
    setForm(editingJob ? { ...blankJob, ...editingJob, readiness: { ...blankJob.readiness, ...(editingJob.readiness || {}) }, custom: editingJob.custom || {} } : { ...blankJob, duration: settings.defaultDuration, custom: {} });
  }, [editingJob, open, settings.defaultDuration]);

  if (!open) return null;

  function update(key, value) {
    setForm((current) => ({ ...current, [key]: value }));
  }

  function updateReadiness(key) {
    setForm((current) => ({ ...current, readiness: { ...current.readiness, [key]: !current.readiness[key] } }));
  }

  function updateCustom(key, value) {
    setForm((current) => ({ ...current, custom: { ...current.custom, [key]: value } }));
  }

  function save(asScheduled) {
    if (!form.name.trim()) return alert("Enter a job name before saving.");
    if (!form.customer.trim()) return alert("Enter a customer name before saving.");
    const next = {
      ...form,
      id: form.id || createId(),
      duration: Number(form.duration) || settings.defaultDuration,
      day: asScheduled ? Number(form.day ?? 0) : null,
      start: asScheduled ? Number(form.start ?? settings.scheduleStart) : null,
      status: asScheduled ? "Scheduled" : "Intake",
    };
    onSave(next);
  }

  return (
    <div className="fixed inset-0 z-50 flex items-center justify-center bg-slate-950/50 p-4">
      <motion.div initial={{ opacity: 0, y: 16 }} animate={{ opacity: 1, y: 0 }} className="max-h-[92vh] w-full max-w-5xl overflow-y-auto rounded-3xl bg-white shadow-2xl">
        <div className="sticky top-0 z-10 flex items-center justify-between border-b bg-white p-5">
          <div>
            <h2 className="text-2xl font-bold">{editingJob ? "Edit job" : "Job intake"}</h2>
            <p className="text-sm text-slate-500">Capture the loss details before the job is placed on the schedule.</p>
          </div>
          <Button variant="secondary" className="rounded-2xl" onClick={onClose}><X className="h-4 w-4" /></Button>
        </div>

        <div className="grid gap-5 p-5 lg:grid-cols-[1.2fr_.8fr]">
          <div className="space-y-5">
            <Card className="rounded-3xl shadow-sm"><CardContent className="grid gap-3 p-5 md:grid-cols-2">
              <Field label="Job name"><TextInput value={form.name} onChange={(e) => update("name", e.target.value)} placeholder="Example: Main Street Water Loss" /></Field>
              <Field label="Customer"><TextInput value={form.customer} onChange={(e) => update("customer", e.target.value)} placeholder="Customer or property manager" /></Field>
              <Field label="Phone"><TextInput value={form.phone} onChange={(e) => update("phone", e.target.value)} placeholder="270-000-0000" /></Field>
              <Field label="Email"><TextInput value={form.email} onChange={(e) => update("email", e.target.value)} placeholder="customer@email.com" /></Field>
              <Field label="Address"><TextInput value={form.address} onChange={(e) => update("address", e.target.value)} placeholder="Street, city, state" /></Field>
              <Field label="Loss date"><TextInput type="date" value={form.lossDate} onChange={(e) => update("lossDate", e.target.value)} /></Field>
            </CardContent></Card>

            <Card className="rounded-3xl shadow-sm"><CardContent className="grid gap-3 p-5 md:grid-cols-3">
              <Field label="Job type"><SelectInput value={form.jobType} onChange={(e) => update("jobType", e.target.value)}><option>Water Loss</option><option>Fire / Smoke</option><option>Mold</option><option>Storm</option><option>Rebuild</option><option>Contents</option><option>Commercial</option></SelectInput></Field>
              <Field label="Trade"><SelectInput value={form.trade} onChange={(e) => update("trade", e.target.value)}>{settings.trades.map((trade) => <option key={trade}>{trade}</option>)}</SelectInput></Field>
              <Field label="Crew / Subcontractor"><SelectInput value={form.crew} onChange={(e) => update("crew", e.target.value)}>{settings.crews.map((crew) => <option key={crew}>{crew}</option>)}</SelectInput></Field>
              <Field label="Priority"><SelectInput value={form.priority} onChange={(e) => update("priority", e.target.value)}><option>Low</option><option>Normal</option><option>High</option><option>Emergency</option></SelectInput></Field>
              <Field label="Phase"><SelectInput value={form.phase} onChange={(e) => update("phase", e.target.value)}>{settings.phases.map((phase) => <option key={phase}>{phase}</option>)}</SelectInput></Field>
              <Field label="Duration hours"><TextInput type="number" min="1" value={form.duration} onChange={(e) => update("duration", e.target.value)} /></Field>
            </CardContent></Card>

            <Card className="rounded-3xl shadow-sm"><CardContent className="grid gap-3 p-5 md:grid-cols-3">
              <Field label="Insurance carrier"><TextInput value={form.insuranceCarrier} onChange={(e) => update("insuranceCarrier", e.target.value)} /></Field>
              <Field label="Claim #"><TextInput value={form.claimNumber} onChange={(e) => update("claimNumber", e.target.value)} /></Field>
              <Field label="Adjuster"><TextInput value={form.adjuster} onChange={(e) => update("adjuster", e.target.value)} /></Field>
              {settings.customFields.map((field) => (
                <Field key={field} label={field}><TextInput value={form.custom?.[field] || ""} onChange={(e) => updateCustom(field, e.target.value)} /></Field>
              ))}
            </CardContent></Card>

            <Card className="rounded-3xl shadow-sm"><CardContent className="space-y-3 p-5">
              <div className="font-bold">Readiness checklist</div>
              <div className="grid gap-2 md:grid-cols-2">
                {Object.entries({ signedWorkAuth: "Signed work authorization", moistureMap: "Moisture map / photos", materialSelected: "Materials selected", estimateApproved: "Estimate approved", contentsProtected: "Contents protected" }).map(([key, label]) => (
                  <button key={key} type="button" onClick={() => updateReadiness(key)} className={`flex items-center gap-2 rounded-2xl border p-3 text-left text-sm ${form.readiness?.[key] ? "bg-emerald-50 text-emerald-900" : "bg-slate-50"}`}>
                    <CheckCircle2 className="h-4 w-4" /> {label}
                  </button>
                ))}
              </div>
            </CardContent></Card>
          </div>

          <div className="space-y-5">
            <Card className="rounded-3xl shadow-sm"><CardContent className="space-y-3 p-5">
              <div className="font-bold">Optional schedule placement</div>
              <Field label="Day"><SelectInput value={form.day ?? 0} onChange={(e) => update("day", e.target.value)}>{DAY_NAMES.map((day, index) => <option value={index} key={day}>{day}</option>)}</SelectInput></Field>
              <Field label="Start time"><SelectInput value={form.start ?? settings.scheduleStart} onChange={(e) => update("start", e.target.value)}>{Array.from({ length: settings.scheduleEnd - settings.scheduleStart + 1 }, (_, i) => settings.scheduleStart + i).map((hour) => <option value={hour} key={hour}>{hourLabel(hour)}</option>)}</SelectInput></Field>
              <Field label="Target start date"><TextInput type="date" value={form.targetStart} onChange={(e) => update("targetStart", e.target.value)} /></Field>
            </CardContent></Card>

            <Card className="rounded-3xl shadow-sm"><CardContent className="space-y-3 p-5">
              <div className="font-bold">Internal notes</div>
              <textarea value={form.notes} onChange={(e) => update("notes", e.target.value)} rows={8} placeholder="Scope notes, access details, pets, lockbox, material needs..." className="w-full rounded-2xl border bg-white p-3 text-sm outline-none focus:ring-2 focus:ring-slate-300" />
            </CardContent></Card>

            <div className="flex flex-col gap-2">
              <Button className="rounded-2xl" onClick={() => save(false)}><Save className="mr-2 h-4 w-4" /> Save to intake queue</Button>
              <Button variant="secondary" className="rounded-2xl" onClick={() => save(true)}><CalendarDays className="mr-2 h-4 w-4" /> Save and place on schedule</Button>
            </div>
          </div>
        </div>
      </motion.div>
    </div>
  );
}

function SettingsModal({ open, onClose, settings, onSave, onReset }) {
  const [draft, setDraft] = useState(settings);
  useEffect(() => setDraft(settings), [settings, open]);
  if (!open) return null;

  function listToArray(value) {
    return value.split(new RegExp("\r?\n")).map((x) => x.trim()).filter(Boolean);
  }

  return (
    <div className="fixed inset-0 z-50 flex items-center justify-center bg-slate-950/50 p-4">
      <motion.div initial={{ opacity: 0, y: 16 }} animate={{ opacity: 1, y: 0 }} className="max-h-[92vh] w-full max-w-4xl overflow-y-auto rounded-3xl bg-white shadow-2xl">
        <div className="sticky top-0 z-10 flex items-center justify-between border-b bg-white p-5">
          <div><h2 className="text-2xl font-bold">Customize scheduler</h2><p className="text-sm text-slate-500">These settings are saved in browser memory.</p></div>
          <Button variant="secondary" className="rounded-2xl" onClick={onClose}><X className="h-4 w-4" /></Button>
        </div>
        <div className="grid gap-5 p-5 md:grid-cols-2">
          <Card className="rounded-3xl shadow-sm"><CardContent className="space-y-3 p-5">
            <Field label="Company / display name"><TextInput value={draft.companyName} onChange={(e) => setDraft({ ...draft, companyName: e.target.value })} /></Field>
            <div className="grid grid-cols-2 gap-3">
              <Field label="Start hour"><TextInput type="number" value={draft.scheduleStart} onChange={(e) => setDraft({ ...draft, scheduleStart: Number(e.target.value) })} /></Field>
              <Field label="End hour"><TextInput type="number" value={draft.scheduleEnd} onChange={(e) => setDraft({ ...draft, scheduleEnd: Number(e.target.value) })} /></Field>
            </div>
            <Field label="Default job duration"><TextInput type="number" value={draft.defaultDuration} onChange={(e) => setDraft({ ...draft, defaultDuration: Number(e.target.value) })} /></Field>
            <button onClick={() => setDraft({ ...draft, showWeekends: !draft.showWeekends })} className="rounded-2xl border p-3 text-left text-sm">{draft.showWeekends ? "✓" : "○"} Show weekends</button>
            <button onClick={() => setDraft({ ...draft, warnCrewConflicts: !draft.warnCrewConflicts })} className="rounded-2xl border p-3 text-left text-sm">{draft.warnCrewConflicts ? "✓" : "○"} Warn about crew conflicts</button>
            <button onClick={() => setDraft({ ...draft, warnMissingReadiness: !draft.warnMissingReadiness })} className="rounded-2xl border p-3 text-left text-sm">{draft.warnMissingReadiness ? "✓" : "○"} Warn about missing readiness items</button>
          </CardContent></Card>

          <Card className="rounded-3xl shadow-sm"><CardContent className="space-y-3 p-5">
            <Field label="Trades, one per line"><textarea rows={7} value={draft.trades.join("\n")} onChange={(e) => setDraft({ ...draft, trades: listToArray(e.target.value) })} className="w-full rounded-2xl border p-3 text-sm" /></Field>
            <Field label="Crews / subs, one per line"><textarea rows={7} value={draft.crews.join("\n")} onChange={(e) => setDraft({ ...draft, crews: listToArray(e.target.value) })} className="w-full rounded-2xl border p-3 text-sm" /></Field>
            <Field label="Custom intake fields, one per line"><textarea rows={5} value={draft.customFields.join("\n")} onChange={(e) => setDraft({ ...draft, customFields: listToArray(e.target.value) })} className="w-full rounded-2xl border p-3 text-sm" /></Field>
          </CardContent></Card>
        </div>
        <div className="flex justify-between gap-2 border-t p-5">
          <Button variant="secondary" className="rounded-2xl" onClick={onReset}>Reset defaults</Button>
          <Button className="rounded-2xl" onClick={() => onSave(draft)}><Save className="mr-2 h-4 w-4" /> Save settings</Button>
        </div>
      </motion.div>
    </div>
  );
}

export default function RestorationSchedulerApp() {
  const [settings, setSettings] = useState(() => ({ ...DEFAULT_SETTINGS, ...storageGet(SETTINGS_KEY, {}) }));
  const [projects, setProjects] = useState(() => storageGet(STORAGE_KEY, initialProjects));
  const [view, setView] = useState("week");
  const [selectedDay, setSelectedDay] = useState(0);
  const [query, setQuery] = useState("");
  const [tradeFilter, setTradeFilter] = useState("All");
  const [selectedProject, setSelectedProject] = useState(projects[0] || null);
  const [draggedProjectId, setDraggedProjectId] = useState(null);
  const [jobModalOpen, setJobModalOpen] = useState(false);
  const [settingsOpen, setSettingsOpen] = useState(false);
  const [editingJob, setEditingJob] = useState(null);

  const hours = useMemo(() => Array.from({ length: settings.scheduleEnd - settings.scheduleStart + 1 }, (_, i) => settings.scheduleStart + i), [settings.scheduleStart, settings.scheduleEnd]);
  const daysToShow = settings.showWeekends ? [0, 1, 2, 3, 4, 5, 6] : [0, 1, 2, 3, 4];
  const visibleDays = view === "day" ? [selectedDay] : daysToShow;

  useEffect(() => storageSet(STORAGE_KEY, projects), [projects]);
  useEffect(() => storageSet(SETTINGS_KEY, settings), [settings]);

  const scheduledProjects = projects.filter((p) => p.day !== null && p.start !== null);
  const intakeProjects = projects.filter((p) => p.day === null || p.start === null);

  const filteredProjects = useMemo(() => {
    const q = query.trim().toLowerCase();
    return scheduledProjects.filter((p) => {
      const matchesQuery = !q || [p.name, p.address, p.customer, p.trade, p.crew, p.status, p.claimNumber, p.insuranceCarrier].join(" ").toLowerCase().includes(q);
      const matchesTrade = tradeFilter === "All" || p.trade === tradeFilter;
      return matchesQuery && matchesTrade;
    });
  }, [scheduledProjects, query, tradeFilter]);

  const conflicts = useMemo(() => {
    const conflictIds = new Set();
    scheduledProjects.forEach((a) => {
      scheduledProjects.forEach((b) => {
        if (a.id === b.id || a.crew !== b.crew || a.day !== b.day) return;
        const aEnd = a.start + a.duration;
        const bEnd = b.start + b.duration;
        if (a.start < bEnd && b.start < aEnd) {
          conflictIds.add(a.id);
          conflictIds.add(b.id);
        }
      });
    });
    return conflictIds;
  }, [scheduledProjects]);

  const warnings = useMemo(() => {
    const items = [];
    if (settings.warnCrewConflicts) conflicts.forEach((id) => {
      const job = projects.find((p) => p.id === id);
      if (job) items.push(`Crew conflict: ${job.crew} is double-booked on ${DAY_NAMES[job.day]}.`);
    });
    if (settings.warnMissingReadiness) projects.filter((p) => p.day !== null && readinessScore(p) < 80).forEach((job) => items.push(`Readiness warning: ${job.name} is scheduled but only ${readinessScore(job)}% ready.`));
    return [...new Set(items)].slice(0, 6);
  }, [conflicts, projects, settings.warnCrewConflicts, settings.warnMissingReadiness]);

  const stats = useMemo(() => ({
    active: projects.length,
    intake: intakeProjects.length,
    high: projects.filter((p) => ["High", "Emergency"].includes(p.priority)).length,
    risk: projects.filter((p) => p.status === "At Risk" || readinessScore(p) < 80 || conflicts.has(p.id)).length,
  }), [projects, intakeProjects.length, conflicts]);

  function onDragStart(event, projectId) {
    setDraggedProjectId(projectId);
    event.dataTransfer.setData("text/plain", projectId);
  }

  function onDrop(day, start) {
    const id = draggedProjectId;
    if (!id) return;
    setProjects((current) => current.map((p) => (p.id === id ? { ...p, day, start, status: p.status === "Intake" ? "Scheduled" : p.status } : p)));
    setDraggedProjectId(null);
  }

  function saveJob(job) {
    setProjects((current) => {
      const exists = current.some((p) => p.id === job.id);
      return exists ? current.map((p) => (p.id === job.id ? job : p)) : [...current, job];
    });
    setSelectedProject(job);
    setJobModalOpen(false);
    setEditingJob(null);
  }

  function deleteJob(id) {
    setProjects((current) => current.filter((p) => p.id !== id));
    setSelectedProject((current) => (current?.id === id ? null : current));
  }

  function duplicateJob(job) {
    const next = { ...job, id: createId(), name: `${job.name} copy`, day: null, start: null, status: "Intake" };
    setProjects((current) => [...current, next]);
    setSelectedProject(next);
  }

  function openNewJob() {
    setEditingJob(null);
    setJobModalOpen(true);
  }

  function openEditJob(job) {
    setEditingJob(job);
    setJobModalOpen(true);
  }

  return (
    <div className="min-h-screen bg-slate-50 p-4 text-slate-950 md:p-6">
      <JobFormModal open={jobModalOpen} onClose={() => setJobModalOpen(false)} onSave={saveJob} settings={settings} editingJob={editingJob} />
      <SettingsModal
        open={settingsOpen}
        onClose={() => setSettingsOpen(false)}
        settings={settings}
        onSave={(next) => { setSettings({ ...DEFAULT_SETTINGS, ...next }); setSettingsOpen(false); }}
        onReset={() => setSettings(DEFAULT_SETTINGS)}
      />

      <div className="mx-auto max-w-7xl space-y-5">
        <div className="flex flex-col gap-4 md:flex-row md:items-center md:justify-between">
          <div>
            <div className="flex items-center gap-2 text-sm font-medium text-slate-500"><Home className="h-4 w-4" /> {settings.companyName} Scheduling</div>
            <h1 className="mt-1 text-3xl font-bold tracking-tight md:text-4xl">Restoration Project Scheduler</h1>
            <p className="mt-2 max-w-3xl text-slate-600">Enter jobs through intake, save them to memory, drag them from the unscheduled queue, and customize trades, crews, fields, and schedule rules.</p>
          </div>
          <div className="flex flex-wrap gap-2">
            <Button variant={view === "week" ? "default" : "secondary"} onClick={() => setView("week")} className="rounded-2xl"><LayoutGrid className="mr-2 h-4 w-4" /> Week</Button>
            <Button variant={view === "day" ? "default" : "secondary"} onClick={() => setView("day")} className="rounded-2xl"><ListChecks className="mr-2 h-4 w-4" /> Day</Button>
            <Button variant="secondary" onClick={() => setSettingsOpen(true)} className="rounded-2xl"><Settings className="mr-2 h-4 w-4" /> Customize</Button>
            <Button onClick={openNewJob} className="rounded-2xl"><Plus className="mr-2 h-4 w-4" /> New job intake</Button>
          </div>
        </div>

        <div className="grid gap-3 md:grid-cols-4">
          <StatCard icon={CalendarDays} label="Total jobs" value={stats.active} />
          <StatCard icon={ClipboardList} label="Intake queue" value={stats.intake} />
          <StatCard icon={ShieldCheck} label="Priority jobs" value={stats.high} />
          <StatCard icon={AlertTriangle} label="Warnings" value={stats.risk} />
        </div>

        {warnings.length > 0 && (
          <Card className="rounded-3xl border-amber-200 bg-amber-50 shadow-sm"><CardContent className="p-4">
            <div className="mb-2 flex items-center gap-2 font-bold text-amber-900"><AlertTriangle className="h-5 w-5" /> Schedule warnings</div>
            <div className="grid gap-2 md:grid-cols-2">{warnings.map((warning) => <div key={warning} className="rounded-2xl bg-white/70 p-3 text-sm text-amber-950">{warning}</div>)}</div>
          </CardContent></Card>
        )}

        <div className="grid gap-5 xl:grid-cols-[280px_1fr_340px]">
          <Card className="rounded-3xl border-0 shadow-sm">
            <CardContent className="p-4">
              <div className="mb-3 flex items-center justify-between"><div className="font-bold">Intake queue</div><span className="rounded-full bg-slate-100 px-2 py-1 text-xs">{intakeProjects.length}</span></div>
              <p className="mb-3 text-xs text-slate-500">Drag a job from here onto the calendar, or open it to edit before scheduling.</p>
              <div className="space-y-2">
                {intakeProjects.length === 0 && <div className="rounded-2xl bg-slate-100 p-3 text-sm text-slate-500">No unscheduled jobs.</div>}
                {intakeProjects.map((project) => <ProjectCard key={project.id} project={project} compact onDragStart={onDragStart} onClick={setSelectedProject} />)}
              </div>
            </CardContent>
          </Card>

          <Card className="overflow-hidden rounded-3xl border-0 shadow-sm">
            <CardContent className="p-0">
              <div className="flex flex-col gap-3 border-b bg-white p-4 md:flex-row md:items-center md:justify-between">
                <div className="flex flex-col gap-2 md:flex-row">
                  <div className="relative w-full md:w-80"><Search className="absolute left-3 top-1/2 h-4 w-4 -translate-y-1/2 text-slate-400" /><input value={query} onChange={(e) => setQuery(e.target.value)} placeholder="Search job, claim, crew..." className="w-full rounded-2xl border bg-slate-50 py-2 pl-9 pr-3 outline-none focus:ring-2 focus:ring-slate-300" /></div>
                  <div className="relative w-full md:w-52"><Filter className="absolute left-3 top-1/2 h-4 w-4 -translate-y-1/2 text-slate-400" /><select value={tradeFilter} onChange={(e) => setTradeFilter(e.target.value)} className="w-full rounded-2xl border bg-slate-50 py-2 pl-9 pr-3 outline-none focus:ring-2 focus:ring-slate-300"><option>All</option>{settings.trades.map((trade) => <option key={trade}>{trade}</option>)}</select></div>
                </div>
                <div className="flex items-center gap-2"><Button variant="secondary" size="sm" className="rounded-2xl" onClick={() => setSelectedDay((d) => Math.max(0, d - 1))}><ChevronLeft className="h-4 w-4" /></Button><div className="min-w-24 text-center text-sm font-semibold">{view === "day" ? DAY_NAMES[selectedDay] : "This week"}</div><Button variant="secondary" size="sm" className="rounded-2xl" onClick={() => setSelectedDay((d) => Math.min(settings.showWeekends ? 6 : 4, d + 1))}><ChevronRight className="h-4 w-4" /></Button></div>
              </div>

              <div className="grid overflow-x-auto" style={{ gridTemplateColumns: `88px repeat(${visibleDays.length}, minmax(${view === "day" ? "520px" : "180px"}, 1fr))` }}>
                <div className="sticky left-0 z-10 border-b border-r bg-white p-3 text-sm font-semibold text-slate-500">Time</div>
                {visibleDays.map((day) => <div key={day} className="border-b border-r bg-white p-3 text-center font-bold">{DAY_NAMES[day]}</div>)}
                {hours.map((hour) => (
                  <React.Fragment key={hour}>
                    <div className="sticky left-0 z-10 border-r bg-white p-3 text-xs font-medium text-slate-500">{hourLabel(hour)}</div>
                    {visibleDays.map((day) => {
                      const items = filteredProjects.filter((p) => p.day === day && p.start === hour);
                      return (
                        <div key={`${day}-${hour}`} onDragOver={(e) => e.preventDefault()} onDrop={() => onDrop(day, hour)} className="min-h-28 border-r border-t bg-slate-50/60 p-2 transition hover:bg-slate-100">
                          <div className="space-y-2">{items.map((project) => <ProjectCard key={project.id} project={project} compact={view === "week"} conflict={conflicts.has(project.id)} onDragStart={onDragStart} onClick={setSelectedProject} />)}</div>
                        </div>
                      );
                    })}
                  </React.Fragment>
                ))}
              </div>
            </CardContent>
          </Card>

          <aside className="space-y-4">
            <Card className="rounded-3xl border-0 shadow-sm"><CardContent className="p-5">
              <div className="mb-3 flex items-center justify-between"><div className="flex items-center gap-2 font-bold"><ClipboardList className="h-5 w-5" /> Job details</div>{selectedProject && <span className="rounded-full bg-slate-100 px-2 py-1 text-xs">Ready {readinessScore(selectedProject)}%</span>}</div>
              {selectedProject ? (
                <div className="space-y-3">
                  <div><h2 className="text-xl font-bold">{selectedProject.name}</h2><p className="text-sm text-slate-500">{selectedProject.customer}</p></div>
                  <div className="space-y-2 text-sm text-slate-600">
                    <div className="flex gap-2"><MapPin className="h-4 w-4 shrink-0" /> {selectedProject.address || "No address"}</div>
                    <div className="flex gap-2"><Phone className="h-4 w-4 shrink-0" /> {selectedProject.phone || "No phone"}</div>
                    <div className="flex gap-2"><Mail className="h-4 w-4 shrink-0" /> {selectedProject.email || "No email"}</div>
                  </div>
                  <div className="grid grid-cols-2 gap-2 text-sm">
                    <div className="rounded-2xl bg-slate-100 p-3"><div className="text-slate-500">Trade</div><div className="font-semibold">{selectedProject.trade}</div></div>
                    <div className="rounded-2xl bg-slate-100 p-3"><div className="text-slate-500">Status</div><div className="font-semibold">{selectedProject.status}</div></div>
                    <div className="rounded-2xl bg-slate-100 p-3"><div className="text-slate-500">Crew</div><div className="font-semibold">{selectedProject.crew}</div></div>
                    <div className="rounded-2xl bg-slate-100 p-3"><div className="text-slate-500">When</div><div className="font-semibold">{selectedProject.day === null ? "Unscheduled" : `${DAY_NAMES[selectedProject.day]}, ${hourLabel(selectedProject.start)}`}</div></div>
                  </div>
                  <div className="rounded-2xl border p-3"><div className="mb-1 flex items-center gap-2 text-sm font-semibold"><Package className="h-4 w-4" /> Insurance / claim</div><p className="text-sm text-slate-600">{selectedProject.insuranceCarrier || "Carrier not entered"} {selectedProject.claimNumber ? `• ${selectedProject.claimNumber}` : ""}</p></div>
                  <div className="rounded-2xl border p-3"><div className="mb-1 flex items-center gap-2 text-sm font-semibold"><Wrench className="h-4 w-4" /> Current phase</div><p className="text-sm text-slate-600">{selectedProject.phase}</p></div>
                  <div className="rounded-2xl border p-3"><div className="mb-1 flex items-center gap-2 text-sm font-semibold"><Clock className="h-4 w-4" /> Field notes</div><p className="whitespace-pre-wrap text-sm text-slate-600">{selectedProject.notes || "No notes entered."}</p></div>
                  <div className="grid grid-cols-2 gap-2"><Button variant="secondary" className="rounded-2xl" onClick={() => openEditJob(selectedProject)}><Wrench className="mr-2 h-4 w-4" /> Edit</Button><Button variant="secondary" className="rounded-2xl" onClick={() => duplicateJob(selectedProject)}><Copy className="mr-2 h-4 w-4" /> Copy</Button><Button variant="secondary" className="rounded-2xl text-red-700" onClick={() => deleteJob(selectedProject.id)}><Trash2 className="mr-2 h-4 w-4" /> Delete</Button></div>
                </div>
              ) : <p className="text-sm text-slate-500">Select a job to see details.</p>}
            </CardContent></Card>
          </aside>
        </div>
      </div>
    </div>
  );
}

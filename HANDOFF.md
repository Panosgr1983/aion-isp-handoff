# HANDOFF — ISP Παιδαγωγική (για OpenClaw MacBook)

**Έκδοση:** 1.0 · **Ημερομηνία:** 2026-12-04 · **Από:** Jarvis (Windows/Desktop)

> Διάβασέ το **ολόκληρο** πριν κάνεις οτιδήποτε σε αυτό το project.
> Συντάχθηκε μετά από συμβάν overwrite στο live (04/12/2026) — σκοπός είναι να μη ξαναγίνει.

---

## 1. ΠΟΙΟ ΕΙΝΑΙ ΤΟ «ΑΛΗΘΙΝΟ» LIVE

| | |
|---|---|
| **Domain (προσωρινό)** | https://isp-paideagogiki.vercel.app |
| **Domain (υπό σύνδεση)** | `isp-kdif-amea.gr` (+ www) — προστέθηκε στο Vercel, **λείπει DNS** |
| **Vercel project** | `isp-paideagogiki` (`prj_HwnkSVhwofyAt5BzWc64qX5B2zvs`, team `team_vck7h7tKweIHIuocUbu7fKQw`) |
| **Git repo** | https://github.com/Panosgr1983/aionweb-isp-paideagogiki.git |
| **Τοπικό repo (authoritative)** | `C:\Users\USER\Documents\AION FLOW PROJECTS\projects\isp-paideagogiki` |

**ΚΑΝΟΝΑΣ:** το live είναι **ένα**. Δεν υπάρχει «demo build» που μπορεί να ανέβει πάνω στο live.

---

## 2. ΒΑΣΗ ΔΕΔΟΜΕΝΩΝ (μία, κοινή)

| | |
|---|---|
| **Supabase** | `https://rkuyccinatatqqnmqrrm.supabase.co` |
| **Tenant** | `isp-paideagogiki` / `00000000-0000-4000-8000-000000000001` |
| **Publishable/anon key** | στο `projects/isp-paideagogiki/.env.local` (VITE_SUPABASE_ANON_KEY) |
| **Service role key** | DPAPI secret `supabase-isp-live-service-role` (μόνο στο Windows PC — **δεν** βγαίνει από εκεί) |

**ΚΑΝΟΝΑΣ:** μία βάση. Και τα δύο CMS γράφουν εδώ. Άρα αλλαγή κειμένου από το ένα φαίνεται στο άλλο μέσα σε ~60".

---

## 3. ΠΟΙΟ CMS

### ✅ ΠΡΟΤΕΙΝΟΜΕΝΟ: ενσωματωμένο CMS
- **URL:** https://isp-paideagogiki.vercel.app/admin
- Είναι **μέσα στο ίδιο site** → WYSIWYG, βλέπεις το αποτέλεσμα όπως βγαίνει.
- Panels: Πίνακας · Ρυθμίσεις Site · Ιστορικό · Υπηρεσίες · Περιοχές · Αρθρογραφία · FAQ · Media · Μηνύματα · SEO · Χρήστες/Κατάσταση (super admin).

### ➖ ΔΕΥΤΕΡΕΥΟΝ: AION FLOW (`aion-flowv2.vercel.app`)
- Το multi-tenant προϊόν AION — για scale, όχι κύριο εργαλείο για αυτόν τον πελάτη.
- ⚠️ Ο κωδικός που κυκλοφόρησε για αυτό **δεν δουλεύει** (ελέγχθηκε 04/12/2026: `Invalid login credentials`).

---

## 4. ΛΟΓΑΡΙΑΣΜΟΙ (επιβεβαιωμένα ID)

| Email | Ρόλος | Super admin | ID |
|---|---|---|---|
| `info@aionweb.gr` | admin | ✅ ναι | `d7a64524-4afc-48b3-8128-a56b71c0b07c` |
| `admin@isp-paideagogiki.gr` | admin | ❌ όχι | `5d4de191-433f-4789-87b9-21df77ee3f75` |

- Το `info@aionweb.gr` = **δικό μας** super admin (πλήρη δικαιώματα σε όλα).
- Το `admin@isp-paideagogiki.gr` = **πελάτη** (Φώτης).
- ⚠️ **Κωδικοί δεν γράφονται σε αυτό το αρχείο.** Ο κωδικός του `info@aionweb.gr` δίνεται ξεχωριστά από τον Πάνο. Ο κωδικός του πελάτη έχει αλλάξει/χαθεί — reset μόνο με έγκριση Πάνου.

---

## 5. ΠΕΔΙΑ-ΚΛΕΙΔΙΑ (CMS → Ρυθμίσεις Site)

| Ομάδα | Keys |
|---|---|
| Hero (1η διαφάνεια) | `hero_*`, `hero_cta_primary_*`, `hero_cta_secondary_*`, **`hero_cta_eopyy_text` / `hero_cta_eopyy_sub` / `hero_cta_eopyy_link`** |
| Δεσμεύσεις | `principles_*` (⚠️ τίτλος = «Τέσσερις δεσμεύσεις», τα values είναι **4**) |
| Στατιστικά | `school_stat_1..4_*` (⚠️ #4 «Υπηρεσίες φροντίδας» = **8**, όχι 12) |
| Εξυπηρετούμενοι | categories με `kind='beneficiary'` (⚠️ «Νοητική Υστέρηση» **πρέπει** να έχει kind) |

**Κανόνας ΕΟΠΥΥ:** για να κρυφτεί το badge → άδειασε το `hero_cta_eopyy_text` (μόνο αυτό).

---

## 6. ΤΙ ΕΠΙΤΡΕΠΕΤΑΙ / ΤΙ ΟΧΙ

### ✅ Ελεύθερα
- Αλλαγή **κειμένου** από το CMS (settings, services, FAQ, blog, media).
- INSERT νέων εγγραφών.
- Commits σε **dev branch**.

### 🟡 Μόνο με έγκριση Πάνου
- **Deploy στο live** (`isp-paideagogiki.vercel.app` / `isp-kdif-amea.gr`).
- **UPDATE/DELETE** υπάρχουσας production εγγραφής (backup + παρουσίαση πρώτα).
- Merge σε `main` (production).

### ❌ Ποτέ
- Deploy πάνω στο live χωρίς συνεννόηση (αυτό προκάλεσε το συμβάν 04/12).
- Εικασίες για credentials — **δοκίμασε ή ρώτα**.
- Αλλαγή DNS/nameservers χωρίς Πάνο.
- Εκτύπωση/διαμοιρασμός service-role key.

---

## 7. ΙΣΤΟΡΙΚΟ ΣΥΜΒΑΝΤΟΣ 04/12/2026

| | |
|---|---|
| Τι έγινε | Ο MacBook έκανε rebuild+deploy από δικό του clone, **πάνω** από το δικό μου deploy. |
| Αποτέλεσμα | Badge ΕΟΠΥΥ 232px → **464px**, αφαιρέθηκε το gradient κάτω από το hero. |
| Απόφαση Πάνου | **Κρατάμε τις τωρινές (464px, χωρίς gradient).** |
| Μάθημα | Ένα live, ένας deployer τη φορά. Συνεννόηση πριν κάθε deploy. |

---

## 8. ΠΡΙΝ ΚΑΝΕΙΣ ΟΤΙΔΗΠΟΤΕ — CHECKLIST

1. [ ] `git -C <repo> log --oneline -5` → δες τα τελευταία commits, **μη προσπερνάς** άλλου.
2. [ ] `git fetch && git status` → είσαι up to date με `origin/main`;
3. [ ] Αν σκοπεύεις deploy: **ρώτα τον Πάνο πρώτα**.
4. [ ] Αν αλλάζεις κείμενο: από το **`/admin`**, όχι από κώδικα.
5. [ ] Μετά από κάθε αλλαγή: επαλήθευση με screenshot στο live.

---

## 9. ΕΠΙΚΟΙΝΩΝΙΑ ΜΕΤΑΞΥ AGENTS

- Handoff log: `ops/handoff.jsonl` (τύποι: request / claim / result / note)
- Πρωτόκολλο: `ops/HANDOFF.md`
- **Κανόνας:** πριν από deploy, γράψε `request` και περίμενε `claim`. Ένας desktop writer τη φορά.

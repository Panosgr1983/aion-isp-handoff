# ΤΙ ΒΛΕΠΕΙ / ΤΙ ΔΕΝ ΑΓΓΙΖΕΙ — ISP Παιδαγωγική

Σκοπός: ο MacBook (και κάθε άλλος agent) να έχει **την ίδια εικόνα** με το Windows PC.

---

## ✅ ΒΛΕΠΕΙ (και μπορεί να δουλέψει)

| Τι | Πού |
|---|---|
| Site (live) | `isp-paideagogiki.vercel.app` · `isp-kdif-amea.gr` (μετά το DNS) |
| CMS | `isp-paideagogiki.vercel.app/admin` |
| Repo | `Panosgr1983/aionweb-isp-paideagogiki` (main) |
| Βάση | Supabase `rkuyccinatatqqnmqrrm`, tenant `isp-paideagogiki` |
| Vercel project | `isp-paideagogiki` (team `team_vck7h7tKweIHIuocUbu7fKQw`) |
| Τοπικός φάκελος (δικός μου/αλήθεια) | `Documents/AION FLOW PROJECTS/projects/isp-paideagogiki` |

---

## 🟡 ΒΛΕΠΕΙ ΑΛΛΑ ΡΩΤΑ ΠΡΙΝ

- **Deploy στο live** → ρώτα Πάνο.
- **Αλλαγή σε production εγγραφή** (UPDATE/DELETE) → backup + παρουσίαση + έγκριση.
- **Merge σε main** → μόνο μέσω της ροής που έχει εγκριθεί.
- **DNS / nameservers** στο Papaki → μόνο ο Πάνος (χειροκίνητα ή με ρητή οδηγία).

---

## ❌ ΔΕΝ ΑΓΓΙΖΕΙ

| Τι | Γιατί |
|---|---|
| Το `dist/` του live χωρίς rebuild από το σωστό repo | Αυτό προκάλεσε το overwrite 04/12 |
| Service-role key | Μόνο Windows DPAPI, δεν βγαίνει |
| Λογαριασμό πελάτη (`admin@isp-paideagogiki.gr`) κωδικό | Χάθηκε/άλλαξε — reset με έγκριση |
| Άλλα projects / άλλους clients | Δεν είναι scope του ISP |
| `melisa-shop`, `olia`, `dialogounoisis`, `goneas-stin-praxi` | Ξεχωριστά frozen/protected projects |

---

## 🔑 ΚΑΝΟΝΑΣ ΧΡΥΣΟΣ

> **Πριν από κάθε deploy:** `git log -5` + `git fetch` + **ρώτα τον Πάνο**.
> Ένας deployer τη φορά. Το live είναι ένα.

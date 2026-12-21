<!-- Generated from docs/scenarios.md by scripts/sync-wiki.py; edit that file instead. -->

# Scenarios

Concrete use cases with the chain to run and a first prompt to type. For the
one-line "when to use" of every skill, see [how-to.md](https://github.com/atalariq/agents.fn/blob/main/docs/how-to.md); for skill
groups and facts, [reference.md](https://github.com/atalariq/agents.fn/blob/main/docs/reference.md).

## How to start a skill

- In Pi, type `/skill:<name>` (or mention `$<name>` in prose). In other harnesses
  the description decides; any phrasing that matches it works.
- `ship`, `retro`, and `card-approve` are manual-only: the model never starts
  them. Everything else can fire from a matching prompt.
- A chain below is a reading path, not a mandatory pipeline. Skip a step whose
  decision is already settled, and stop when the outcome is reached.
- Give the skill the artifact (path or paste), the constraint, and what "done"
  means. Without those three, the skill has to guess.
- Answers come in the language of the prompt; skills work in English and
  Indonesian.

## Starting from an idea

| You have | Chain | First prompt |
|---|---|---|
| An idea you are about to commit to | `propose` → (`grilling`) → `writing-plans` | "Saya mau bikin X. Tantang dulu sebelum saya mulai." |
| Two or more named options | `decide` | "Pilih A atau B untuk kasus ini; bandingkan biayanya." |
| A branching plan with open choices | `grilling` (round mode) → `writing-plans` | "Grill me soal rencana ini; ini dokumennya." |
| A vague report, issue, or message | `triage` → `grilling` → `writing-plans` | "Triage laporan ini: scope, acceptance, siap dikerjakan atau belum." |
| A product idea that needs funding or a go/no-go | `product-discovery` → `product-brief` | "Tulis product brief untuk X, sebutkan apa yang bisa memfalsifikasi idenya." |
| A product problem before shaping the solution | `product-discovery` | "Rancang wawancara pengguna dan kriteria validasi untuk masalah X." |
| An interface or business boundary | `architect` | "Buat ADR untuk batas antara modul A dan B." |
| A team or several writers need one spec | `to-spec` → `orchestrate` | "Jadikan keputusan ini spec dengan tiket per slice." |
| An agreed plan that should survive failure | `pre-mortem` | "Pre-mortem rencana ini: apa yang paling mungkin bikin gagal?" |
| A plan a stranger must build from | `review-plan` | "Review plan ini sebelum dibangun; apa yang tidak dijelaskan?" |
| Work to split across agents without collisions | `orchestrate` | "Bagi kerja ini ke beberapa lane; tidak ada dua penulis di file sama." |

## Building and shipping code

| You have | Chain | First prompt |
|---|---|---|
| One clear, authorized change | `implement` → `verify` → `review-diff` | "Implement perubahan X di file ini, lalu buktikan." |
| Behavior that should be driven by a test | `tdd` → `verify` | "Tulis test yang gagal dulu untuk bug ini, lalu perbaiki." |
| A failure whose cause is unknown | `diagnose` → `tdd` → `verify` | "Debug kenapa test ini flaky; cari akar penyebabnya." |
| A diff polluted by AI noise | `deslop` | "Deslop diff ini tanpa mengubah perilaku." |
| Acceptance evidence from real entry points | `verify` | "Verify perubahan ini lewat entry point nyata." |
| A patch that needs review against its base | `review-diff` | "Review diff ini terhadap main; temuan berurut severity." |
| A whole repo audit or deletion candidates | `review-diff` (repo audit) | "Audit repo ini; apa yang bisa dihapus?" |
| A PR that should be easy to review | `make-pr-easy-to-review` | "Buat PR ini mudah direview; peta diff dan urutan commit." |
| A verified change ready to release | `ship` (manual) → `handoff-write` | "/skill:ship" |
| Work interrupted mid-way | `handoff-write` / `handoff-read` | "Tulis handoff untuk sesi berikutnya." / "Baca handoff ini dan lanjut." |
| A finished work item to learn from | `retro` (manual) | "/skill:retro" |
| A daily accountability report | `standup` | "Standup dari git log dan task queue." |

## Design and interface

| You have | Chain | First prompt |
|---|---|---|
| A new page, screen, or flow | `ux-design` → `design-ui` | "Rancang alur onboarding ini lalu mockup di kode." |
| A UI brief with no decided look | `design-ui` | "Design halaman harga ini; cek state dulu sebelum menggambar." |
| Existing UI that feels off | `design-ui` (critique) | "Kritik UI yang sudah jadi ini; perbaiki temuan lalu laporkan." |
| UX research or validation needed before UI | `ux-design` | "Buat rencana riset dan wireframe untuk alur ini." |

## Writing, editing, explaining

| You have | Chain | First prompt |
|---|---|---|
| New Indonesian text (caption, blog, email, microcopy, thesis) | `prose-id` | "Tulis caption Instagram untuk produk ini, 3 varian." |
| Existing text that sounds like a machine | `prose-edit` | "Rapikan tulisan ini biar nggak kayak AI; jangan ubah angkanya." |
| A long document to digest for one reader | `explain` (digest) | "Ringkas dokumen ini untuk CFO yang mau putuskan perpanjangan." |
| An idea, code, or error to explain at one level | `explain` | "Jelaskan error ini ke junior; sebut akar penyebabnya." |
| A passage to survive a WhatsApp group | `to-wa` | "Jadikan format WA buat grup tim." |
| A skill to author or review | `writing-skills` | "Review deskripsi dan isi SKILL.md ini." |
| A claim to check against sources | `source-audit` | "Audit artikel ini: kredibel atau tidak, dan kenapa." |
| A question needing a cited note | `research` | "Riset X dari sumber primer, tulis catatan bertautan." |
| An external skill to compare with this library | `adopt-skill` | "Apakah skill ini layak diadopsi ke repo?" |
| A cheap model to judge against the baseline | `benchmark-models` | "Benchmark model murah opencode-go untuk korpus ini." |

## Learning

| You have | Chain | First prompt |
|---|---|---|
| A source to understand by questioning | `distill` → `card` → `card-approve` (manual) | "Ajarkan bab ini lewat pertanyaan lalu tulis ke note." |
| A note whose Q/A or cloze pairs are filled | `card` → `card-approve` (manual) | "Buat kartu Anki dari note ini, lalu siapkan sinkronisasinya." |
| An idea you want explained simply | `explain` | "Jelaskan konsep ini ke anak SMA pakai analogi." |

## Running agents and machines

| You have | Chain | First prompt |
|---|---|---|
| Long-running commands, other agents, remote machines, Herdr window | `herdr-core` | "Jalankan build ini di terminal herdr-core dan kabari saat selesai." |

## Prompt patterns that work

- **State the artifact.** "Di `docs/plan.md`" beats "rencananya yang tadi".
- **State the boundary.** What may change, what must not, and whether the
  output may be written to disk.
- **State acceptance.** "Selesai kalau test X lolos dan Y tidak berubah".
- **One decision per turn.** When a skill asks a round, answer by number:
  "1 ya, 2 opsi B, 3 tidak karena …".
- **Stop and confirm.** `grilling` ends with a confirmation gate; a confirmed
  plan goes to `writing-plans`, not straight to code.

## If the answer is not enough

- The skill missed your case: say which part of the answer was wrong, and the
  skill redoes that part.
- You are unsure which skill fits: read [how-to.md](https://github.com/atalariq/agents.fn/blob/main/docs/how-to.md) or describe your
  task and let the model pick from the descriptions.
- A helper answer does not settle the decision: return to the main skill and ask
  the owner; a helper's recommendation is not approval.

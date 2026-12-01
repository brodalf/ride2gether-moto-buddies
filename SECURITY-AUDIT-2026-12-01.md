# Security-Audit — ride2gether-moto-buddies (2026-12-01)

**Typ:** Monatlicher Folge-Audit (automatisiert, Kurzreport)
**Basis:** `origin/main` @ `bfc37b8` (letzter Commit 2026-07-17)

## Ergebnis

Keine Code-Änderungen seit 2026-11-01 (`security/audit-2026-11-01`, gleiche Basis `bfc37b8`). Vorherige Findings gelten unverändert, kein Deep-Scan.

Hinweis: Die Audit-Reports vom 08-03 bis 11-01 liegen weiterhin nur auf eigenen Branches (`security/audit-*`) und sind nicht in `main`. In `main` liegt als neuester Report nur `SECURITY-AUDIT-2026-05-09-R2.md`. Empfehlung: die Audit-Branches per PR mergen oder schließen.

Kurze Stichproben gegen `main`:
- Kein `sb_secret_*`/service_role-Key im Working Tree (Git-Verlauf nicht durchsucht).
- `dangerouslySetInnerHTML` weiterhin nur in `src/components/ui/chart.tsx` (shadcn-Standard, kein User-Input).
- `npm audit --omit=dev` erneut ausgeführt: jetzt **12** Advisories (1 critical, 5 high, 6 moderate), vorher 11.

## Neu seit 2026-11-01 (nur Advisory-Datenbank, kein Code-Change)

- **cross-spawn 7.0.0–7.0.6**: Command Injection unter Windows beim Starten von Batch-Dateien (GHSA-ghv9-86vm-4v8m), von npm als *critical* eingestuft. Transitive Abhängigkeit der Build-Tools (`npm ls cross-spawn --omit=dev` findet sie nicht im Produktionsbaum). Nicht im ausgelieferten Bundle, ausnutzbar nur beim Build/Dev unter Windows. Real-Risiko: **LOW**. Fix per `npm audit fix` verfügbar.

## Offene Punkte

| Punkt | Severity | Status |
|---|---|---|
| `npm audit --omit=dev`: 12 Advisories: cross-spawn (critical, s.o.), brace-expansion, nanoid, postcss, source-map-js, zod (<4.6.6, Memory-DoS, Fix nur per Major-Update 4.6.7) (high), glob, minimatch, postcss-selector-parser, sucrase, react-router / react-router-dom (Open-Redirect-Bypass GHSA-wrjc-x8rr-h8h6, Constructor-Injection GHSA-337j-9hxr-rhxg) (moderate) | HIGH (gebündelt; überwiegend Build-Tools) + MEDIUM (react-router) | offen. `npm audit fix` für alle außer zod möglich. Nicht automatisch angewendet (Lockfile-Änderung ohne Build-Test). |
| CSP `script-src 'unsafe-inline'` (V43b) | MEDIUM | offen (Defense-in-Depth) |
| vite/esbuild Dev-Server-Advisory (Q2) | LOW | offen, nur lokale Entwicklung |
| `.env` getrackt (nur URL + `sb_publishable_*`, öffentlich by design) | INFO | offen: `.env` in `.gitignore`, nur `.env.example` tracken |

**Severity-Zähler (real bewertet):** CRITICAL 0 · HIGH 1 (npm-Dependencies, gebündelt) · MEDIUM 2 · LOW/INFO 3

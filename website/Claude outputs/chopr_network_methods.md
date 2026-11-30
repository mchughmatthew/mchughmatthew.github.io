# CHOPR co-authorship network — methods record for review

Prepared 28 November 2026 for Matthew McHugh (Center for Health Outcomes and Policy Research, Penn Nursing). Written so that an independent reviewer (human or AI) can check the choices, find errors, and suggest improvements. The complete pipeline code is in the appendix.

**Deliverable described here:** `chopr_coauthorship_network_v2.png`, a static co-authorship map of CHOPR faculty and their frequent co-authors, 2000–2026. A companion interactive web page uses the same pipeline but currently shows the previous version (version 3 in the history table below).

**Model for the figure:** slide 3 of an internal deck ("CHOPR T32_v3"), a VOSviewer co-authorship map built from Dimensions data on 12 May 2023. That slide reports 94 researchers, 453 links and 14 clusters. This work is an independent rebuild from open data, not a replication of that analysis.

---

## 1. Summary of the final result

| Quantity | Value |
|---|---|
| Records retrieved from OpenAlex | 1,088 |
| Publications after cleaning | 679 |
| Publications used for the network (30 authors or fewer) | 673 |
| Distinct authors across the 679 publications | 1,243 |
| Researchers shown (6 or more papers) | 90 |
| Co-authorship links (pairs with at least one shared paper) | 797 |
| Total co-authorships (sum of link weights) | 3,229 |
| Clusters (Louvain) | 5, sizes 30 / 30 / 19 / 8 / 3 |
| Connected components | 1 |
| Total citations (OpenAlex) | 74,216 |
| Open access (OpenAlex `oa_status` not closed) | 513 of 679 |

Roster paper counts in the final set: Aiken 280, McHugh 185, Lake 119, Sloane 105, Brooks Carthon 95, Lasater 95, Brom 57, Connell 57, Muir 53, Kutney-Lee 40, Clark 39, Turi 37, Golinelli 23, Jarrín Montaner 6.

---

## 2. Data source

- **OpenAlex REST API** (`api.openalex.org`), queried without an API key, on 28 November 2026.
- Works query: `filter=authorships.author.id:<all roster profile IDs joined by OR>,publication_year:2000-2026`, 100 per page, page-based paging, 11 pages.
- Fields kept: `id, doi, title, publication_year, publication_date, type, cited_by_count, primary_location, open_access, authorships`.
- No second source (Dimensions, Scopus, PubMed, Web of Science) was used or compared against.

---

## 3. Roster and author matching

**Roster (14 people).** The 13 people listed on the Penn Nursing CHOPR faculty page (https://www.nursing.upenn.edu/chopr/leadership-history/faculty/) on 28 Nov 2026, plus Douglas M. Sloane, added at Matthew's instruction.

**Matching to OpenAlex author profiles.**

| Person | How matched | OpenAlex profile IDs used |
|---|---|---|
| Matthew D. McHugh | ORCID 0000-0002-1263-0697 (from his website) + name search | A5017734058, A5112967653 |
| J. Margo Brooks Carthon | ORCID 0000-0002-9797-7007 (his notes) + name search | A5089178765, A5015968836, A5028418734, A5116503861, A5111393565, A5074336009 |
| Eileen T. Lake | ORCID 0000-0002-8823-3436 (notes) | A5110339235 |
| Karen B. Lasater | ORCID 0000-0002-5834-1954 (notes) | A5079992766 |
| Heather Brom | ORCID 0000-0002-4295-6372 (notes) | A5082552275 |
| Rebecca Clark | ORCID 0000-0001-7284-3523 (notes) | A5059637144 |
| Kathryn Connell | Name search only; profile shows ORCID 0000-0002-9687-1630 | A5135775453 |
| Daniela Golinelli | ORCID 0000-0002-6433-1752 (notes) | A5017844529 |
| Olga F. Jarrín Montaner | Name search only; profile shows ORCID 0000-0002-3349-476X | A5007670183, A5092184774 |
| Ann Kutney-Lee | ORCID 0000-0002-3934-8122 (notes) + name search | A5019971929, A5002884742 |
| K. Jane Muir | ORCID 0000-0003-0815-1340 (notes) | A5012466606 |
| Douglas M. Sloane | Name search; profile shows ORCID 0000-0003-2541-9783 | A5039661948 |
| Eleanor Turi | Name search only; profile shows ORCID 0000-0003-3614-5968 | A5001061511 |
| Linda H. Aiken | ORCID 0000-0001-8004-3630 (notes) | A5080888037 |

Where several IDs are listed, OpenAlex had split one person across profiles; the extra profiles were found by name search and merged by hand after looking at name and affiliations. The three name-only matches have **not** been confirmed by the people concerned.

**Byline check.** An authorship counts for a roster member only if that member's surname appears in the raw byline name on the record. This guards against OpenAlex attaching someone else's paper to a roster profile. For Connell the check accepts either "Connell" or "Riman", because the same profile and ORCID carries papers under both surnames.

**Non-roster authors.** Each is keyed by first given name + last surname token, after stripping accents, punctuation, hyphens and suffixes; if the first name is only an initial, the OpenAlex author ID is used instead. This merges name variants ("Jessica G. Smith" / "Jessica Smith") and split profiles. A hand-written table maps roster name variants to the roster member. The displayed name is the most frequent variant.

---

## 4. Rules about whose papers count (set by Matthew)

1. **Golinelli** counts as a roster member only for papers published in 2024 or later.
2. **Jarrín Montaner and Kutney-Lee:** a paper counts only if at least one other counting roster member is also an author.
3. **Bettencourt** is not on the roster, and her circle is removed from the network. She remains in the author lists of papers she co-wrote with roster members.
4. All other roster members' papers count for the whole 2000–2026 window, including work done before they joined CHOPR.

A paper enters the set only if at least one roster member counts for it under these rules.

---

## 5. Cleaning steps and counts

| Step | Records left |
|---|---|
| Retrieved | 1,088 |
| At least one counting roster author, and a title | 806 |
| Type is article, review, editorial or letter | 750 |
| Has a DOI, or its primary source is PubMed | 715 |
| Not a meeting abstract | 709 |
| Not a recurring column | 690 |
| After removing duplicate titles | 679 |

Details:

- **Types dropped:** conference abstracts, books, book chapters, datasets, preprints, reports, dissertations, errata and similar.
- **Meeting-abstract heuristic:** title is more than 90% upper-case letters, or starts with "Abstract" or "Poster". Mostly catches *Innovation in Aging* supplement abstracts typed as articles.
- **Recurring columns:** any title stem (digits removed, first 45 normalised characters) appearing four or more times. This removed "Research and Professional Literature to Inform Practice" (10) and "Toward Evidence-Based Practice" (9).
- **Duplicates:** records with identical normalised titles longer than 25 characters are collapsed to one, preferring a journal-sourced record, then the most cited.

---

## 6. Network construction

- **Hyper-authored papers:** papers with more than 30 authors are excluded from the network only (6 papers). They stay in the publication set.
- **Nodes:** authors with at least 6 of the remaining 673 papers, minus Bettencourt. Result: 90.
- **Links:** full counting. Each pair of node authors on a paper adds 1 to that pair's weight.
- **Clusters:** `networkx.community.louvain_communities` on raw link weights, resolution 1.0, random seed 7.
- **Software:** Python, networkx 3.7, numpy, matplotlib.

---

## 7. Layout and drawing

This is a custom layout, **not** VOSviewer's VOS mapping.

1. Link weights for layout only are association-strength normalised: `s_ij = 2m · c_ij / (w_i · w_j)`, where `c_ij` is shared papers, `w_i` is a node's weighted degree and `2m` is the sum of weighted degrees. The layout uses `s_ij ^ 0.5`.
2. Fruchterman–Reingold (`networkx.spring_layout`), `k = 2.2/√n`, 800 iterations.
3. Centre on the median, rotate to principal axes, then pull outliers inward: coordinates beyond the 80th percentile of absolute value on each axis are compressed by a factor of 0.35.
4. Scale each axis to ±1 and stretch x by 1.9 for a landscape figure.
5. Circle radius = `0.016 + 0.054 · √(papers / max papers)` in layout units. Because of the floor, area is only approximately proportional to paper count.
6. Collision relaxation pushes overlapping circles apart, with extra spacing around "hubs" (roster members and anyone with 25 or more papers) so their labels fit. Pushes are biased sideways.
7. Four random starts (seeds 7, 11, 42, 3). The one that labels every roster member and then the most co-authors is used (seed 42).
8. Labels are first initial + surname, placed greedily (roster first, then by paper count) to the right, left, below or above the circle; a label is dropped if it would overlap another label or circle. 86 of 90 nodes are labelled.
9. Colours are the Paul Tol "bright" palette, one per cluster. Dark outlines mark roster members. Link thickness and opacity increase with shared papers.
10. Output: 7.2 × 4.5 in at 300 dpi.

---

## 8. Version history

The node threshold was changed at each step to keep the map near the 94 researchers on the original slide. A reviewer should treat this as a discretionary choice.

| Version | Roster and rules | Window | Papers | Min papers | Researchers | Links | Co-authorships | Clusters |
|---|---|---|---|---|---|---|---|---|
| 1 | Nine faculty guessed by the assistant | 2016–2026 | 417 | 5 | 80 | 604 | 2,239 | 5 |
| 2 | 13 from the faculty page | 2000–2026 | 854 | 8 | 92 | 699 | 4,143 | 7 |
| 3 | + Sloane; Golinelli from 2024; Bettencourt node removed | 2000–2026 | 755 | 7 | 87 | 750 | 3,333 | 6 |
| 4 (final) | + Jarrín Montaner / Kutney-Lee partner rule | 2000–2026 | 679 | 6 | 90 | 797 | 3,229 | 5 |

---

## 9. Checks that were done

- Every stage prints counts; yearly counts sum to the total.
- Figure checked by code for text overlaps, clipped text and undersized text (none found), and by eye.
- **One external cross-check, on version 1 only:** McHugh's OpenAlex papers for 2016–2026 were compared with the `publications.bib` on his website. 118 of 124 bib entries were found in the OpenAlex set; OpenAlex also listed 34 papers not in the bib, most apparently genuine and at least one probably misattributed. This check was not repeated for later versions or done for any other roster member.

## 10. Checks that were not done

- No comparison with Dimensions, Scopus or each person's CV.
- No confirmation of the three name-only profile matches or of the merged split profiles.
- No sensitivity analysis for the threshold, clustering seed or resolution, or the 30-author cut-off.
- No manual review of the 409 records removed during cleaning.

---

## 11. Known weaknesses and questions for the reviewer

1. **Author disambiguation.** OpenAlex profiles can merge different people or split one person. Only roster members were checked for split profiles. Is the second McHugh profile (A5112967653) safe to merge? Could common names such as "Rebecca Clark" have absorbed another author's papers that still pass the surname check?
2. **Name-key merging of co-authors.** First name + last surname can merge two different people, and authors recorded only by initials are not merged at all. Is there a better approach, such as ORCID-first matching?
3. **Coverage.** Requiring a DOI or PubMed record drops some older legitimate items. Books and chapters are excluded. Is that appropriate for a 27-year window?
4. **Duplicate and abstract heuristics.** Title-only matching could remove distinct items with identical titles, and will miss preprint/published pairs whose titles differ.
5. **Threshold chosen to hit a target size.** The minimum-papers cut-off moved from 5 to 8 to 7 to 6 across versions. Should it be fixed in advance, or should the map show a fixed top-N instead?
6. **Cluster instability.** The cluster count changed (5, 7, 6, 5) with modest data changes and depends on the random seed. Clustering uses raw counts while the layout uses normalised weights. Would a consensus over many seeds, or Leiden, be more defensible?
7. **Full versus fractional counting.** Full counting favours people on many-author papers. The 30-author cut-off is arbitrary (VOSviewer's default is 25).
8. **Asymmetric roster rules.** Golinelli's cut-off year, the partner rule for two members, and the removal of one co-author are judgement calls by the centre director. They are documented but make the map a curated view rather than a neutral bibliometric one. Should the figure caption say so?
9. **Current-roster bias.** The roster is today's faculty applied back to 2000. Former faculty and fellows appear only as co-authors, and pre-2000 work is absent.
10. **Layout fidelity.** Outlier compression and collision spacing improve legibility but distort distances. Is the figure still fair to read as "closer means more collaboration"?
11. **Metrics.** Citation counts and open-access status are OpenAlex's and were not verified.
12. **Reproducibility.** Results depend on the OpenAlex snapshot of 28 Nov 2026 and on hand-entered profile IDs. Layout and clustering are seeded.

---

## Appendix A. Run configuration for the final figure

```python
FROM_YEAR = {"Daniela Golinelli": 2024}
NEEDS_PARTNER = {"Olga F. Jarrín Montaner", "Ann Kutney-Lee"}
OMIT_SUBSTR = ("bettencourt",)
MIN_DOCS = 6
LAYOUT_SEEDS = (7, 11, 42, 3)
TITLE = "CHOPR co-authorship network, 2000–2026"
```

The script below reads the saved OpenAlex records (`works_raw_v3.json`). The figure-drawing section relies on matplotlib (`plt`, `Circle`, `LineCollection`, `patheffects as pe`) and a styling helper (`apply_figure_style`) loaded beforehand.

## Appendix B. Pipeline code

```python

import json, os, re, math, itertools, collections, unicodedata, pathlib
import numpy as np, networkx as nx
CACHE = pathlib.Path(os.environ.get("CS_WORKDIR", ".")).absolute() / ".cache"; scratch = CACHE
works = json.load(open(CACHE / "works_raw_v3.json"))
SEED = {
 "Matthew D. McHugh": ["A5017734058", "A5112967653"],
 "J. Margo Brooks Carthon": ["A5089178765", "A5015968836", "A5028418734", "A5116503861", "A5111393565", "A5074336009"],
 "Eileen T. Lake": ["A5110339235"], "Karen B. Lasater": ["A5079992766"], "Heather Brom": ["A5082552275"],
 "Rebecca Clark": ["A5059637144"], "Kathryn Connell": ["A5135775453"], "Daniela Golinelli": ["A5017844529"],
 "Olga F. Jarrín Montaner": ["A5007670183", "A5092184774"], "Ann Kutney-Lee": ["A5019971929", "A5002884742"],
 "K. Jane Muir": ["A5012466606"], "Douglas M. Sloane": ["A5039661948"], "Eleanor Turi": ["A5001061511"], "Linda H. Aiken": ["A5080888037"]}
SURN = {"Matthew D. McHugh": ("mchugh",), "J. Margo Brooks Carthon": ("carthon",), "Eileen T. Lake": ("lake",), "Karen B. Lasater": ("lasater",),
        "Heather Brom": ("brom",), "Rebecca Clark": ("clark",), "Kathryn Connell": ("connell", "riman"), "Daniela Golinelli": ("golinelli",),
        "Olga F. Jarrín Montaner": ("jarrin",), "Ann Kutney-Lee": ("kutney",), "K. Jane Muir": ("muir",), "Douglas M. Sloane": ("sloane",),
        "Eleanor Turi": ("turi",), "Linda H. Aiken": ("aiken",)}
ID2SEED = {i: n for n, v in SEED.items() for i in v}
def norm(s):
    s = unicodedata.normalize("NFKD", s or "").encode("ascii", "ignore").decode().lower()
    return re.sub(r"[^a-z0-9 ]+", " ", s).strip()
def aid_of(a):
    i = (a.get("author") or {}).get("id"); return i.rsplit("/", 1)[1] if i else None
def surn_ok(seed, raw): return any(x in raw for x in SURN[seed])
def src_of(w): return ((w.get("primary_location") or {}).get("source") or {})
def clean_title(t): return re.sub(r"\s+", " ", re.sub(r"<[^>]+>", "", t or "")).strip()
def counts_as_roster(seed, w): return w["publication_year"] >= FROM_YEAR.get(seed, 0)
def namekey(disp):
    t = [x for x in norm(re.sub(r"[-‐‑–]", "", disp or "")).split() if x not in ("jr", "ii", "iii", "phd", "rn", "md", "msn", "faan")]
    return t[0] + " " + t[-1] if len(t) >= 2 and len(t[0]) > 1 else None
seedkeys = {"matthew mchugh": "Matthew D. McHugh", "margo carthon": "J. Margo Brooks Carthon", "jacqueline carthon": "J. Margo Brooks Carthon",
            "margo brookscarthon": "J. Margo Brooks Carthon", "jacqueline brookscarthon": "J. Margo Brooks Carthon", "eileen lake": "Eileen T. Lake",
            "karen lasater": "Karen B. Lasater", "heather brom": "Heather Brom", "kathryn connell": "Kathryn Connell", "kathryn riman": "Kathryn Connell",
            "katie connell": "Kathryn Connell", "daniela golinelli": "Daniela Golinelli", "olga jarrin": "Olga F. Jarrín Montaner",
            "olga montaner": "Olga F. Jarrín Montaner", "ann kutneylee": "Ann Kutney-Lee", "kathryn muir": "K. Jane Muir", "jane muir": "K. Jane Muir",
            "douglas sloane": "Douglas M. Sloane", "eleanor turi": "Eleanor Turi", "linda aiken": "Linda H. Aiken"}
# author keys and roster flags for every work
disp_all = collections.defaultdict(collections.Counter)
for w in works:
    ks = []
    for a in w["authorships"]:
        aid = aid_of(a); disp = ((a.get("author") or {}).get("display_name") or a.get("raw_author_name") or "").replace("‐", "-")
        raw = norm(a.get("raw_author_name") or disp).replace(" ", "")
        if aid in ID2SEED and surn_ok(ID2SEED[aid], raw): k, disp = "SEED:" + ID2SEED[aid], ID2SEED[aid]
        else:
            nk = namekey(disp) or namekey(a.get("raw_author_name") or "")
            if nk and seedkeys.get(nk): k, disp = "SEED:" + seedkeys[nk], seedkeys[nk]
            else: k = "N:" + nk if nk else "ID:" + str(aid or norm(disp))
        ks.append((k, disp))
    w["_kd"] = list(dict(ks).items()); w["_keys"] = [k for k, _ in w["_kd"]]
    seeds = [s for s in SEED if "SEED:" + s in w["_keys"] and counts_as_roster(s, w)]
    if len(seeds) == 1 and seeds[0] in NEEDS_PARTNER: seeds = []      # these members' papers count only with another roster author
    w["_seeds"] = seeds
KEEP = {"article", "review", "editorial", "letter"}
step = collections.OrderedDict(); cur = works; step["retrieved"] = len(cur)
cur = [w for w in cur if w["_seeds"] and w.get("title")]; step["with a counting roster author"] = len(cur)
cur = [w for w in cur if w["type"] in KEEP]; step["article/review/editorial/letter"] = len(cur)
cur = [w for w in cur if w["doi"] or src_of(w).get("display_name") == "PubMed"]; step["has DOI or PubMed record"] = len(cur)
def is_abstract(w):
    t = clean_title(w["title"]); L = [c for c in t if c.isalpha()]
    return (len(L) > 12 and sum(c.isupper() for c in L) / len(L) > 0.9) or bool(re.search(r"^(abstract|poster)\b", t, re.I))
cur = [w for w in cur if not is_abstract(w)]; step["not a meeting abstract"] = len(cur)
stem = lambda w: re.sub(r"\d+", "", norm(w["title"]))[:45]
cols = {s: c for s, c in collections.Counter(stem(w) for w in cur).items() if c >= 4}
cur = [w for w in cur if stem(w) not in cols]; step["not a recurring column"] = len(cur)
groups = collections.defaultdict(list)
for w in cur: groups[norm(w["title"])].append(w)
kept2 = []
for t, ws in groups.items():
    if len(ws) > 1 and len(t) > 25:
        kept2.append(sorted(ws, key=lambda w: (src_of(w).get("type") == "journal", w["cited_by_count"]), reverse=True)[0])
    else: kept2 += ws
step["after removing duplicate titles"] = len(kept2)
for k, v in step.items(): print(f"  {v:5d}  {k}")
disp_votes = collections.defaultdict(collections.Counter)
for w in kept2:
    for k, dname in w["_kd"]: disp_votes[k][dname] += 1
name_of = {k: v.most_common(1)[0][0] for k, v in disp_votes.items()}
MAX_AUTH = 30
net_works = [w for w in kept2 if len(w["_keys"]) <= MAX_AUTH]
ndocs = collections.Counter(k for w in net_works for k in w["_keys"])
print("publication set", len(kept2), "| distinct authors", len(disp_votes), "| network papers", len(net_works))
print("roster paper counts:", [(s, sum(1 for w in kept2 if s in w["_seeds"])) for s in SEED])
OMIT = {k for k in ndocs if any(x in k for x in OMIT_SUBSTR)}
for t in (5, 6, 7, 8):
    ns_ = {k for k, v in ndocs.items() if v >= t and k not in OMIT}; links = collections.Counter()
    for w in net_works:
        for a, b in itertools.combinations(sorted(k for k in w["_keys"] if k in ns_), 2): links[(a, b)] += 1
    print(f"  min papers {t}: researchers {len(ns_):4d} | links {len(links):5d} | co-authorships {sum(links.values()):6d}")

if MIN_DOCS:
    NODES = [k for k, v in ndocs.items() if v >= MIN_DOCS and k not in OMIT]; ns = set(NODES)
    ew = collections.Counter()
    for w in net_works:
        for a, b in itertools.combinations(sorted(k for k in w["_keys"] if k in ns), 2): ew[(a, b)] += 1
    G = nx.Graph()
    for k in NODES: G.add_node(k, docs=ndocs[k], name=name_of[k], seed=k.startswith("SEED:"))
    for (a, b), c in ew.items(): G.add_edge(a, b, weight=c)
    wd = dict(G.degree(weight="weight")); m2 = sum(wd.values())
    for a, b, d in G.edges(data=True): d["assoc"] = m2 * d["weight"] / (wd[a] * wd[b])
    print("nodes", len(G), "| links", G.number_of_edges(), "| co-authorships", sum(ew.values()), "| components",
          sorted((len(c) for c in nx.connected_components(G)), reverse=True), "| isolates", [name_of[n] for n in G if G.degree(n) == 0])
    cl = sorted(nx.community.louvain_communities(G, weight="weight", resolution=1.0, seed=7), key=len, reverse=True)
    cluster_of = {n: i for i, c in enumerate(cl) for n in c}
    for i, c in enumerate(cl): print(f"  cluster {i+1} (n={len(c)}):", ", ".join(f"{name_of[n]} ({ndocs[n]})" for n in sorted(c, key=lambda n: -ndocs[n])[:7]))
    idx = {n: i for i, n in enumerate(NODES)}; docs_arr = np.array([G.nodes[n]["docs"] for n in NODES], float)
    print("roster in network:", sum(G.nodes[n]["seed"] for n in NODES), "of", len(SEED))
    PAL = ["#4477AA", "#EE6677", "#228833", "#CCBB44", "#66CCEE", "#AA3377", "#BBBBBB"]
    COMPOUND = {"J. Margo Brooks Carthon": "M. Brooks Carthon", "Kathleen E. Fitzpatrick Rosenbaum": "K. Fitzpatrick Rosenbaum", "K. Jane Muir": "K.J. Muir",
                "Olga F. Jarrín Montaner": "O. Jarrín Montaner"}
    def short(name):
        if name in COMPOUND: return COMPOUND[name]
        t = name.split(); return f"{t[0][0]}. {t[-1]}"
    hub = np.array([G.nodes[n]["seed"] or G.nodes[n]["docs"] >= 25 for n in NODES])
    def make_layout3(seed=11, kmul=2.2, power=0.5, aspect=1.9, margin=1.5, seed_gap=0.11, rmin=0.016, rmax=0.07, q=0.80, squeeze=0.35):
        for a, b, d in G.edges(data=True): d["lw"] = d["assoc"] ** power
        p0 = nx.spring_layout(G, weight="lw", k=kmul / math.sqrt(len(G)), iterations=800, seed=seed)
        Qm = np.array([p0[n] for n in NODES]); Qm -= np.median(Qm, 0)
        _, _, vt = np.linalg.svd(Qm, full_matrices=False); Qm = Qm @ vt.T
        for ax_ in (0, 1):
            v = Qm[:, ax_]; lim = np.quantile(np.abs(v), q)
            Qm[:, ax_] = np.where(np.abs(v) > lim, np.sign(v) * (lim + (np.abs(v) - lim) * squeeze), v)
        Qm /= np.abs(Qm).max(0); Qm[:, 0] *= aspect
        rr = rmin + (rmax - rmin) * np.sqrt(docs_arr / docs_arr.max())
        extra = np.where(hub[:, None] & hub[None, :], seed_gap, np.where(hub[:, None] | hub[None, :], 0.04, 0.0))
        need = (rr[:, None] + rr[None, :]) * margin + extra
        for it in range(1500):
            moved = False
            for i in range(len(NODES)):
                d = Qm - Qm[i]; dist = np.hypot(d[:, 0], d[:, 1]); dist[i] = 1e9
                for j in np.where(dist < need[i])[0]:
                    dj = Qm[j] - Qm[i]; dd = np.hypot(*dj)
                    if dd >= need[i, j]: continue
                    dirv = dj / dd if dd > 1e-9 else np.array([1.0, 0.0])
                    dirv = dirv * np.array([1.6, 0.6]); dirv /= np.hypot(*dirv)
                    sh = (need[i, j] - dd) / 2 * dirv; Qm[i] -= sh; Qm[j] += sh; moved = True
            if not moved: break
        return Qm, rr
    def draw_static(path, Q, r, W=7.2, H=4.5, sizes=(9, 8, 7), dpi=300, rmin=0.016, free_min_docs=25, title=None):
        apply_figure_style(sizes=sizes)
        fig = plt.figure(figsize=(W, H)); ax = fig.add_axes([0.0, 0.0, 1.0, 1.0]); ax.axis("off")
        top_in, bot_in = 0.50, 0.34
        xs, ys = Q[:, 0], Q[:, 1]; pad = 0.09
        s = max((xs.max() - xs.min() + 2 * pad) / W, (ys.max() - ys.min() + 2 * pad) / (H - top_in - bot_in))
        xc, ycn = (xs.max() + xs.min()) / 2, (ys.max() + ys.min()) / 2
        ax.set_xlim(xc - s * W / 2, xc + s * W / 2)
        ylo = ycn - s * (H - top_in - bot_in) / 2 - s * bot_in; ax.set_ylim(ylo, ylo + s * H)
        wmax = max(d["weight"] for *_, d in G.edges(data=True)); segs, lw, al = [], [], []
        for a, b, d in sorted(G.edges(data=True), key=lambda e: e[2]["weight"]):
            segs.append([Q[idx[a]], Q[idx[b]]]); f = d["weight"] / wmax
            lw.append(0.25 + 2.6 * f); al.append(0.14 + 0.5 * f ** 0.6)
        ax.add_collection(LineCollection(segs, linewidths=lw, colors=[(0.45, 0.47, 0.52, a) for a in al], zorder=1, capstyle="round"))
        for n in NODES:
            i = idx[n]; sd = G.nodes[n]["seed"]
            ax.add_patch(Circle(Q[i], r[i], facecolor=PAL[cluster_of[n] % len(PAL)], edgecolor="#0c1b33" if sd else "white",
                                linewidth=1.1 if sd else 0.4, alpha=0.95, zorder=3))
        fig.canvas.draw(); rend = fig.canvas.get_renderer(); inv = ax.transData.inverted()
        xl, yl = ax.get_xlim(), ax.get_ylim()
        circ = [(Q[i][0] - r[i], Q[i][1] - r[i], Q[i][0] + r[i], Q[i][1] + r[i]) for i in range(len(NODES))]
        def hit(a, b, m=0.0): return not (a[2] + m < b[0] or b[2] + m < a[0] or a[3] + m < b[1] or b[3] + m < a[1])
        placed, done = [(xl[1] - s * 1.6, yl[0], xl[1], yl[0] + s * 0.62)], []
        halo = [pe.withStroke(linewidth=1.8, foreground="white", alpha=0.9)]
        for n in sorted(NODES, key=lambda n: (-G.nodes[n]["seed"], -G.nodes[n]["docs"])):
            i = idx[n]; sd = G.nodes[n]["seed"]; rr = r[i]; g = 0.006; big = sd or G.nodes[n]["docs"] >= free_min_docs
            side = [(Q[i][0] + rr + g, Q[i][1], "left", "center", False), (Q[i][0] - rr - g, Q[i][1], "right", "center", False),
                    (Q[i][0], Q[i][1] - rr - g, "center", "top", False), (Q[i][0], Q[i][1] + rr + g, "center", "bottom", False)]
            cands = side if not big else side + [(Q[i][0], Q[i][1], "center", "center", True)] + [c[:4] + (True,) for c in side]
            for (x, y, ha, va, free) in cands:
                t = ax.text(x, y, short(name_of[n]), ha=ha, va=va, fontsize=sizes[1] if sd else sizes[2],
                            fontweight="bold" if sd else "normal", color="#0c1b33", zorder=6 if sd else 5, path_effects=halo)
                bb = t.get_window_extent(rend); (bx0, by0), (bx1, by1) = inv.transform([[bb.x0, bb.y0], [bb.x1, bb.y1]])
                box = (bx0, by0, bx1, by1)
                inside = bx0 > xl[0] + 0.01 and bx1 < xl[1] - 0.01 and by0 > yl[0] + s * bot_in and by1 < yl[1] - s * top_in
                if inside and not any(hit(box, p, 0.004) for p in placed) and (free or not any(hit(box, c) for j, c in enumerate(circ) if j != i)):
                    placed.append(box); done.append(n); break
                t.remove()
        fig.text(0.02, 1 - 0.10 / H, title or TITLE, fontsize=sizes[0], color="#0c1b33", va="top")
        fig.text(0.02, 1 - 0.29 / H, "Colour: co-authorship cluster.  Dark outline: CHOPR faculty.", fontsize=sizes[2], color="#444", va="top")
        fig.text(0.02, 0.10 / H, f"{G.number_of_nodes()} researchers · {G.number_of_edges()} co-authorship links · "
                 f"{sum(ew.values()):,} co-authorships · {len(cl)} clusters · Source: OpenAlex, Nov 2026", fontsize=sizes[2], color="#444", va="bottom")
        ky = yl[0] + s * 0.36; x = xl[1] - s * 1.0
        ax.text(x - s * 0.08, ky, "papers", ha="right", va="center", fontsize=sizes[2], color="#444")
        for dval in (10, 50, 250):
            rr = rmin + (r.max() - rmin) * math.sqrt(dval / docs_arr.max()); x += rr
            ax.add_patch(Circle((x, ky), rr, facecolor="none", edgecolor="#444", linewidth=0.6, zorder=4))
            ax.text(x, ky - r.max() - s * 0.03, str(dval), ha="center", va="top", fontsize=sizes[2], color="#444"); x += rr + s * 0.10
        fig.savefig(path, dpi=dpi, bbox_inches=None)
        return fig, done
    best = None
    for sd_ in LAYOUT_SEEDS:
        Qt, rt = make_layout3(seed=sd_)
        figt, donet = draw_static(str(scratch / "tmp.png"), Qt, rt, dpi=80); plt.close(figt)
        key = (sum(1 for n in donet if G.nodes[n]["seed"]), len(donet))
        print("layout seed", sd_, "roster labelled", key[0], "| labelled", key[1], "of", len(NODES))
        if best is None or key > best[0]: best = (key, sd_, Qt, rt)
    Q, r = best[2], best[3]; print("chosen layout seed", best[1])

```

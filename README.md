# FGFR3-Simulation

> **Lernmodell, keine medizinische Aussage und keine Dosierungshilfe.**

Interaktive Simulation zur Frage, warum FGFR3-Inhibitoren bei Kindern Längenwachstum als
Nebenwirkung auslösen können und bei Erwachsenen nicht. Wirkstoff: Infigratinib (BGJ398).

**Vorzeichenkonvention:** FGFR3 wirkt als *Bremse* auf die Proliferation der Chondrozyten in der
Wachstumsfuge. Eine Blockade des Rezeptors löst diese Bremse und steigert das Längenwachstum.
Belegt durch Deng et al. 1996: Mäuse ohne funktionierendes Fgfr3 wachsen übermässig und zu lange.

## Was belegt ist und was nicht

Belegt und mit DOI hinterlegt: die Hemmstärke am Rezeptor, der bei Kindern getestete Dosisbereich
und der gemessene Zuwachs der Wachstumsgeschwindigkeit bei 0.25 mg/kg.

Annahme: alles, was diese Werte verbindet — Plasmaspiegel pro Dosis, Kurvenform unterhalb von
0.25 mg/kg, Referenz-Wachstumskurve, Alter bei Fugenschluss und die Übertragung von Achondroplasie
auf eine normale Wachstumsfuge. Diese Parameter sind in der Oberfläche als `Annahme` markiert und
per Regler veränderbar.

## Rechenkette

| Schritt | Formel | Status |
|---|---|---|
| Plasmakonzentration | `C = Dosis_mg/kg × k_C` | Annahme |
| Rezeptorbesetzung | `Besetzung = C^h / (C^h + IC50^h)` | IC50 belegt, h Annahme |
| Bremssignal | `Bremse = 1 − Besetzung` | Richtung belegt |
| Zuwachs | `Zuwachs(d) = Anker × Besetzung(d)/Besetzung(0.25) × Übertragbarkeit` | Anker belegt, Skalierung Annahme |
| Wachstumsrate | `v(Alter) = [v_ref(Alter) + Zuwachs(d)] × Fuge(Alter)` | Annahme |
| Körpergrösse | `Grösse(t) = Grösse₀ + Σ v(Alter_t)/12` | — |

Der Zuwachs wird nicht geraten, sondern an den gemessenen Studienwert bei 0.25 mg/kg angehängt und
über das Besetzungsverhältnis auf andere Dosen skaliert. `Fuge(Alter)` geht am eingestellten
Fugenschluss gegen 0 — dadurch hat die Dosis bei geschlossener Fuge keine Wirkung mehr.

## Parameter

| Parameter | Wert | Einheit | Quelle (DOI) | gemessen an | Status |
|---|---|---|---|---|---|
| FGFR3 bremst das Längenwachstum | qualitativ | — | 10.1016/S0092-8674(00)81069-7 | Maus, Fgfr3-Knockout | Quelle |
| IC₅₀ am FGFR3 (Wildtyp, zellfrei) | 1.0 | nM | 10.1021/jm2006222 | rekombinantes Protein | Quelle |
| Zelluläre Potenz an FGFR3 | 2.0 | nM | 10.1021/jm2006222 | Zellkultur (BaF3) | Quelle |
| Getesteter Dosisbereich bei Kindern | 0.016–0.25 | mg/kg/Tag | 10.1056/NEJMoa2411790 | Mensch, Kinder 3–11 J., Achondroplasie | Quelle |
| Zuwachs Wachstumsrate bei 0.25 mg/kg (18 Mon.) | +2.50 (KI 1.22–3.79) | cm/Jahr | 10.1056/NEJMoa2411790 | Mensch, Kinder 3–11 J., Achondroplasie | Quelle |
| Unterschied zu Placebo bei 0.25 mg/kg (52 Wo.) | +1.74 (KI 1.31–2.17) | cm/Jahr | 10.1056/NEJMoa2604565 | Mensch, Kinder 3–17 J., Achondroplasie | Quelle |
| Plasmaspiegel pro Dosis | 6.0 | nM je mg/kg | — offen — | — offen — | Annahme |
| Hill-Koeffizient | 1.0 | — | — offen — | — offen — | Annahme |
| Kurvenform unter 0.25 mg/kg | Hill-Form | — | — offen — | — offen — | Annahme |
| Übertragbarkeit auf normale Fuge | 100 | % | — offen — | — offen — | Annahme |
| Alter bei Fugenschluss | 16.5 | Jahre | — offen — | — offen — | Annahme |
| Steilheit des Fugenschlusses | 0.35 | Jahre | — offen — | — offen — | Annahme |
| Referenz-Wachstumskurve | Stützstellen in `CURVE` | cm/Jahr | — offen — | — offen — | Annahme |

## Plausibilitätstest (18 Monate, Start bei 110 cm, Anker +2.50 cm/Jahr)

| Alter | Dosis | Besetzung | Fuge offen | Zuwachs | Mehrwachstum |
|---|---|---|---|---|---|
| 8 J | 0 | 0 % | 100 % | 0.00 cm/J | 0.00 cm |
| 8 J | 0.016 mg/kg | 8.8 % | 100 % | 0.36 cm/J | 0.55 cm |
| 8 J | 0.064 mg/kg | 27.7 % | 100 % | 1.16 cm/J | 1.73 cm |
| 8 J | 0.25 mg/kg | 60.0 % | 100 % | 2.50 cm/J | 3.75 cm |
| 14 J | 0.25 mg/kg | 60.0 % | 100 % | 2.50 cm/J | 3.70 cm |
| 16.5 J | 0.25 mg/kg | 60.0 % | 50 % | 2.50 cm/J | 0.54 cm |
| 20 J | 0.25 mg/kg | 60.0 % | 0 % | 2.50 cm/J | 0.00 cm |

## Grenzen

- **Die Studiendaten stammen von Kindern mit Achondroplasie**, bei denen FGFR3 durch eine
  Gain-of-function-Mutation dauerhaft überaktiv ist. Ob eine Blockade an einer normalen
  Wachstumsfuge denselben Effekt hat, zeigen diese Studien nicht. Dafür gibt es keinen belegten
  Übertragungsfaktor; der Regler macht die Lücke sichtbar.
- **Die Dosen unterscheiden sich stark.** In der Krebsmedizin wird Infigratinib um ein Vielfaches
  höher dosiert als die 0.25 mg/kg der Achondroplasie-Studien. Der genaue Faktor steht im Volltext
  der Phase-2-Arbeit.
- Keine echte Pharmakokinetik: keine Halbwertszeit, kein Aufsättigen, keine Talspiegel.
- Referenz-Wachstumskurve frei gesetzt, nicht geschlechts- oder perzentilenspezifisch.
- Keine Nebenwirkungen, keine Dosisreduktion, keine Resistenzentwicklung.
- Keine Unterscheidung der Selektivität verschiedener Inhibitoren für FGFR1–4.

## Quellen

- Deng C et al. (1996), *Cell* 84:911–921. https://doi.org/10.1016/s0092-8674(00)81069-7
- Guagnano V et al. (2011), *J Med Chem* 54:7066–7083. https://doi.org/10.1021/jm2006222
- Savarirayan R et al. (2025), *N Engl J Med* 392:865–874. https://doi.org/10.1056/NEJMoa2411790
- Savarirayan R et al. (2026), *N Engl J Med* 395:859–869. https://doi.org/10.1056/NEJMoa2604565
- Savarirayan R et al. (2022), *Ther Adv Musculoskelet Dis* 14. https://doi.org/10.1177/1759720X221084848

Rezeptordaten über ChEMBL (Ziel CHEMBL2742, Wirkstoff CHEMBL1852688), Literatursuche über PubMed.
Von den beiden NEJM-Arbeiten lagen nur die Abstracts vor.

## Lokal ansehen

`index.html` im Browser öffnen. Keine Abhängigkeiten, kein Build.

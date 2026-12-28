# Methodenbeschreibung der FGFR3-Simulation

Jeder Satz ist so geschrieben, dass er sich verteidigen lässt:
Was belegt ist, steht mit Quelle da, alles andere ist als Annahme benannt.

## 1. Fragestellung

Warum verursachen FGFR3-Inhibitoren in der Krebsmedizin bei Kindern Längenwachstum als
Nebenwirkung, bei Erwachsenen aber nicht? Die Simulation zeigt, wie sich Dosis, Rezeptorblockade
und Alter zum Mehrwachstum verbinden, und macht sichtbar, an welchen Stellen das Wissen endet.

## 2. Biologische Grundlage

FGFR3 ist ein Rezeptor in den Knorpelzellen der Wachstumsfuge. Er wirkt dort als Bremse: Mäuse
ohne funktionierendes Fgfr3 wachsen übermässig und zu lange (Deng et al. 1996,
https://doi.org/10.1016/s0092-8674(00)81069-7). Bei der Achondroplasie ist FGFR3 durch eine
Mutation dauerhaft überaktiv, die Bremse ist zu stark, und die Betroffenen bleiben kleinwüchsig.
Ein Hemmstoff löst die Bremse. Die Wachstumsfuge existiert nur, solange sie offen ist; nach ihrem
Verschluss kann kein Längenwachstum mehr entstehen.

## 3. Modellaufbau in fünf Schritten

**Schritt 1: Dosis zu Konzentration.** `C = Dosis × k_C`. Die Konzentration im Blut wird als
proportional zur Dosis pro Kilogramm angenommen. *Annahme*; der Wert von k_C (6 nM je mg/kg) ist
nicht belegt.

**Schritt 2: Konzentration zu Rezeptorblockade.** `Besetzung = C^h / (C^h + IC50^h)`. Das ist die
Hill-Gleichung. Beispiel bei 0.25 mg/kg: C = 0.25 × 6 = 1.5 nM, IC50 = 1.0 nM, h = 1, also
Besetzung = 1.5 / (1.5 + 1.0) = 60 %. Die IC50 stammt aus der Erstbeschreibung des Wirkstoffs
(Guagnano et al. 2011, https://doi.org/10.1021/jm2006222); der Hill-Koeffizient ist *Annahme*.

**Schritt 3: Blockade zu Bremssignal.** `Bremse = 1 − Besetzung`. Die Richtung ist belegt (siehe 2).

**Schritt 4: Bremssignal zu Mehrwachstum.** `Zuwachs(d) = Anker × Besetzung(d) / Besetzung(0.25) × Übertragbarkeit`.
Hier stützt sich das Modell auf die einzige Stelle mit Messwerten: Bei Kindern mit Achondroplasie
stieg die jährliche Wachstumsgeschwindigkeit bei 0.25 mg/kg um 2.50 cm/Jahr gegenüber dem
Ausgangswert (Savarirayan et al. 2025, https://doi.org/10.1056/NEJMoa2411790) bzw. um
1.74 cm/Jahr gegenüber Placebo (Savarirayan et al. 2026, https://doi.org/10.1056/NEJMoa2604565).
Dieser Wert wird bei der Dosis 0.25 mg/kg fest eingesetzt. Für andere Dosen wird er im Verhältnis
der Rezeptorbesetzung skaliert, also *linear in der Besetzung*. Das ist eine *Annahme*: die
gemessenen Werte der Dosisstufen 0.016 bis 0.128 mg/kg lagen für dieses Modell nicht vor.

**Schritt 5: Wachstumsrate zu Körpergrösse.** `v(Alter) = [v_ref(Alter) + Zuwachs] × Fuge(Alter)`,
dann monatsweise aufsummiert. `Fuge(Alter)` ist eine S-Kurve, die beim eingestellten Alter des
Fugenschlusses (16.5 Jahre, *Annahme*) von 1 auf 0 fällt. Dadurch hat die Dosis bei geschlossener
Fuge keine Wirkung mehr. `v_ref` ist eine frei gesetzte Wachstumskurve (*Annahme*).

## 4. Die Zahlen im Überblick

Alle Parameter, ihre Quellen und ihr Status stehen in der Parametertabelle im README.
Sieben Werte sind belegt, sieben sind Annahmen.

## 5. Überprüfung des Modells

Das Modell wurde an drei Fragen geprüft:

- Bei Dosis 0 ist das Mehrwachstum 0. Erfüllt.
- Bei 0.25 mg/kg reproduziert das Modell den Ankerwert exakt (2.50 cm/Jahr). Das ist allerdings
  keine unabhängige Bestätigung, denn der Wert wurde eingesetzt.
- Bei geschlossener Fuge (20 Jahre) ist das Mehrwachstum 0, unabhängig von der Dosis. Erfüllt.

Eine Überprüfung gegen unabhängige Messwerte (zum Beispiel die Dosisstufen unterhalb von
0.25 mg/kg) steht aus.

## 6. Was das Modell nicht zeigen kann

1. **Der entscheidende Sprung.** Alle klinischen Zahlen stammen von Kindern mit Achondroplasie,
   deren FGFR3 überaktiv ist. Ob eine Blockade an einer gesunden Wachstumsfuge dieselbe Wirkung hat,
   belegen diese Studien nicht. Der Regler «Übertragbarkeit» macht dies sichtbar; einen belegten Wert
   dafür gibt es nicht.
2. **Dosen in der Krebsmedizin.** Sie liegen deutlich höher als die 0.25 mg/kg der
   Achondroplasie-Studien. Der genaue Faktor wurde hier nicht erhoben.
3. **Keine echte Pharmakokinetik.** Kein Aufsättigen, keine Halbwertszeit, keine Talspiegel.
4. **Kein Individuum.** Die Referenzkurve gilt nicht für ein bestimmtes Geschlecht oder eine
   bestimmte Perzentile.

## 7. Zu prüfen, bevor etwas zitiert wird

- Die IC50-Werte wurden über die Datenbank ChEMBL (Ziel CHEMBL2742, Wirkstoff CHEMBL1852688)
  gelesen, die den Wert aus Guagnano et al. 2011 übernimmt. Gelesen wurde die Datenbank, nicht der
  Originalartikel. Vor einem Zitat den Wert in der Tabelle des Artikels nachsehen.
- Von den beiden Studien aus dem *New England Journal of Medicine* lagen nur die Abstracts vor.
  Stichprobengrösse und Alter der Gruppe bei 0.25 mg/kg im Volltext prüfen.
- Phase 2 und Phase 3 messen nicht dasselbe: +2.50 cm/Jahr ist der Anstieg gegenüber dem eigenen
  Ausgangswert, +1.74 cm/Jahr der Unterschied zu einer Placebogruppe. Im Text nicht vermischen.

## 8. Quellen

- Deng C et al. (1996), *Cell* 84:911–921. https://doi.org/10.1016/s0092-8674(00)81069-7
- Guagnano V et al. (2011), *J Med Chem* 54:7066–7083. https://doi.org/10.1021/jm2006222
- Savarirayan R et al. (2025), *N Engl J Med* 392:865–874. https://doi.org/10.1056/NEJMoa2411790
- Savarirayan R et al. (2026), *N Engl J Med* 395:859–869. https://doi.org/10.1056/NEJMoa2604565
- Savarirayan R et al. (2022), *Ther Adv Musculoskelet Dis* 14. https://doi.org/10.1177/1759720X221084848

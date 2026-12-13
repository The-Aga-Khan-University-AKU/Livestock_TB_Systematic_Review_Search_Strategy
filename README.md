# Search Strategy — Livestock Exposure and Density as a One Health Determinant of Tuberculosis Risk

**Systematic review & meta-analysis — Supplementary File 1 (Search Strategies)**

This repository contains the database search strategies for the systematic review.
It is maintained separately so that reviewers can access the search strategies directly.

- **Databases:** PubMed/MEDLINE, Embase, Scopus
- **Coverage:** database inception to the final search date
- **Design:** each strategy combines two concept blocks with AND —
  (1) tuberculosis / MTBC / animal-adapted and zoonotic TB terms and
  (2) livestock exposure, herd size and density terms —
  followed by a human-focus limit.
- Strategies will be translated/adapted to each database interface before execution;
  search dates and yields will be reported in the review (protocol §3.4).
- The data extraction form and project timeline are archived on Zenodo
  (records 25155509 and 25098594).

---

## Full search strings

### PubMed/MEDLINE

```
(("Tuberculosis"[Mesh] OR "Mycobacterium tuberculosis"[Mesh] OR "Mycobacterium bovis"[Mesh] OR "Tuberculosis, Bovine"[Mesh] OR
"Latent Tuberculosis"[Mesh] OR tubercul*[tiab] OR "TB"[tiab] OR "M. bovis"[tiab] OR
"M bovis"[tiab] OR MTBC[tiab] OR LTBI[tiab] OR IGRA[tiab] OR
QuantiFERON[tiab] OR "Mycobacterium tuberculosis complex"[tiab] OR aMTBC[tiab] OR "animal-adapted tubercul*"[tiab] OR
"animal tubercul*"[tiab] OR "zoonotic tubercul*"[tiab] OR "zoonotic TB"[tiab] OR "M. caprae"[tiab] OR
"M caprae"[tiab] OR "Mycobacterium caprae"[tiab] OR "M. microti"[tiab] OR "Mycobacterium microti"[tiab] OR
"M. orygis"[tiab] OR "Mycobacterium orygis"[tiab] OR "M. pinnipedii"[tiab] OR "Mycobacterium pinnipedii"[tiab] OR
"M. mungi"[tiab] OR "M. suricattae"[tiab] OR "M. africanum"[tiab] OR "Mycobacterium africanum"[tiab] OR
"dassie bacill*"[tiab] OR "chimpanzee bacill*"[tiab])
AND
("Livestock"[Mesh] OR "Cattle"[Mesh] OR "Goats"[Mesh] OR "Sheep"[Mesh] OR
"Swine"[Mesh] OR "Camelus"[Mesh] OR "Buffaloes"[Mesh] OR "Animals, Domestic"[Mesh] OR
"Animal Husbandry"[Mesh] OR "Farmers"[Mesh] OR livestock[tiab] OR "farm animal*"[tiab] OR
"domestic animal*"[tiab] OR cattle[tiab] OR cow[tiab] OR cows[tiab] OR
bovine[tiab] OR goat*[tiab] OR sheep[tiab] OR pig[tiab] OR
pigs[tiab] OR swine[tiab] OR camel*[tiab] OR buffalo*[tiab] OR
"herd size"[tiab] OR "herd sizes"[tiab] OR "herd density"[tiab] OR "stocking density"[tiab] OR
"animal density"[tiab] OR "animal ownership"[tiab] OR "animal husbandry"[tiab] OR "animal contact"[tiab] OR
"animal exposure"[tiab] OR "contact with animals"[tiab] OR "contact with livestock"[tiab] OR "contact with cattle"[tiab] OR
"exposure to animals"[tiab] OR "exposure to livestock"[tiab] OR "exposure to cattle"[tiab] OR "keeping livestock"[tiab] OR
"owning livestock"[tiab] OR farmer*[tiab] OR "farm worker*"[tiab] OR herder*[tiab] OR
pastoralist*[tiab] OR agropastoral*[tiab] OR abattoir*[tiab] OR slaughterhouse*[tiab])) NOT ("Animals"[Mesh] NOT "Humans"[Mesh])
```

### Embase

```
(('tuberculosis'/exp OR 'Mycobacterium tuberculosis'/exp OR 'Mycobacterium bovis'/exp OR 'bovine tuberculosis'/exp OR
'latent tuberculosis'/exp OR (tubercul* OR 'TB' OR 'M. bovis' OR
'M bovis' OR MTBC OR LTBI OR IGRA OR
quantiferon OR amtbc OR 'animal-adapted tubercul*' OR 'animal tubercul*' OR
'zoonotic tubercul*' OR 'zoonotic tb' OR 'mycobacterium tuberculosis complex' OR 'm. caprae' OR
'm. microti' OR 'm. orygis' OR 'm. pinnipedii' OR 'm. mungi' OR
'm. suricattae' OR 'm. africanum' OR 'dassie bacill*' OR 'chimpanzee bacill*'):ti,ab,kw)
AND
('livestock'/exp OR 'cattle'/exp OR 'goat'/exp OR 'sheep'/exp OR
'pig'/exp OR 'camel'/exp OR 'water buffalo'/exp OR 'domestic animal'/exp OR
'animal husbandry'/exp OR 'farmer'/exp OR (livestock OR 'farm animal*' OR
'domestic animal*' OR cattle OR cow OR cows OR
bovine OR goat* OR sheep OR pig OR
pigs OR swine OR camel* OR buffalo* OR
'herd size' OR 'herd sizes' OR 'herd density' OR 'stocking density' OR
'animal density' OR 'animal ownership' OR 'animal husbandry' OR 'animal contact' OR
'animal exposure' OR 'keeping livestock' OR 'owning livestock' OR farmer* OR
'farm worker*' OR herder* OR pastoralist* OR agropastoral* OR
abattoir* OR slaughterhouse*):ti,ab,kw OR (contact NEAR/3 (animal* OR livestock OR
cattle OR cow OR cows OR goat* OR
sheep OR pig OR pigs OR camel*)):ti,ab,kw OR
(exposure NEAR/3 (animal* OR livestock OR cattle OR goat* OR
sheep OR pig OR pigs OR camel*)):ti,ab,kw)) NOT ([animals]/lim NOT [humans]/lim)
```

### Scopus

```
TITLE-ABS-KEY ((tubercul* OR "TB" OR "M. bovis" OR "M bovis" OR
mtbc OR ltbi OR igra OR quantiferon OR
amtbc OR "animal-adapted tubercul*" OR "animal tubercul*" OR "zoonotic tubercul*" OR
"zoonotic tb" OR "mycobacterium tuberculosis complex" OR "m. caprae" OR "m. microti" OR
"m. orygis" OR "m. pinnipedii" OR "m. mungi" OR "m. suricattae" OR
"m. africanum" OR "dassie bacill*" OR "chimpanzee bacill*")
AND
(livestock OR "farm animal*" OR "domestic animal*" OR cattle OR
cow OR cows OR bovine OR goat* OR
sheep OR pig OR pigs OR swine OR
camel* OR buffalo* OR "herd size" OR "herd sizes" OR
"herd density" OR "stocking density" OR "animal density" OR "animal ownership" OR
"animal husbandry" OR "animal contact" OR "animal exposure" OR "keeping livestock" OR
"owning livestock" OR (contact W/3 (animal* OR livestock OR cattle OR
cow OR cows OR goat* OR sheep OR
pig OR pigs OR camel*)) OR (exposure W/3 (animal* OR
livestock OR cattle OR goat* OR sheep OR
pig OR pigs OR camel*)) OR farmer* OR
"farm worker*" OR herder* OR pastoralist* OR agropastoral* OR
abattoir* OR slaughterhouse*))
```

---

## Contact

Corresponding author details are provided in the study protocol (Section 7).

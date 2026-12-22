Ai trei niveluri de vizualizare, de la macro la micro:

## 1. Graph View (builtin, gratuit)

**Global** — vezi tot vault-ul ca o rețea:

- `Ctrl+P` → `Open graph view` ⁠
    
- Fiecare cerc = o notă, fiecare linie = un `[[link]]` ⁠
    
- Cercul e mai mare cu cât e mai linkuit (MOC-urile tale vor fi nodurile mari)
    

**Local** — deschide un MOC (ex. ⁠ `kubernetes.md`) → `Ctrl+P` → `Open local graph`:

- Vezi doar notițele conectate la acel MOC + adâncime configurabilă ⁠
    
- Mult mai util decât global pe un vault mare ⁠
    

**Sfaturi pentru Graph:**

- **Filters → Orphans:** activezi și vezi notițele izolate (cele pe care nu le-ai linkuit nicăieri) ⁠
    
- **Groups:** adaugi un grup cu `path:01-concepte` → roșu, `path:02-labs` → verde, `path:05-interviuri` → albastru. Acum vezi vizual cum se distribuie conținutul pe categorii.
    

## 2. Mind Map (pentru structura unei singure notițe)

Pentru a vedea un MOC sau un fișier de interviuri ca **arbore vizual** (headings + bullets → ramuri):

**Plugin: [Better Mind Map](https://community.obsidian.md/plugins/better-mindmap)** (sau _Mappy_, _Markdown Mindmap_) ⁠

- Instalezi din **Settings → Community plugins → Browse**
    
- Deschizi `00-moc/kubernetes.md` → `Ctrl+P` → `Open as mind map`
    
- Headings (`##`, `###`) devin ramuri, bullets devin sub-ramuri
    
- E interactiv: poți muta, adăuga, șterge noduri — se scrie înapoi în Markdown ⁠
    

Asta e cel mai bun mod să vezi **schema internă** a unui fișier. ⁠

## 3. File Explorer (structura de foldere)

Panoul din stânga, mereu vizibil. Dacă vrei o vedere mai clară:

- Activează **Settings → Files & Links → Show folder**
    
- Sau folosește `Ctrl+P` → `Show file tree` pentru un panou dedicat
    

---

## Ce să folosești când

|   |   |
|---|---|
|Vrei să vezi...|Folosești|
|Cum se conectează notițele între ele|**Graph View** (global sau local)|
|Ce notițe sunt izolate / nu le-am linkuit|**Graph → Orphans**|
|Structura internă a unui MOC / fișier|**Mind Map plugin**|
|Cum se distribuie pe foldere|**File Explorer** + **Graph Groups** colorate pe `path:`|

Combină Graph (conexiuni) + Mind Map (structură internă) și ai o imagine completă.

---

## Plugins recomandate pentru vault-ul tău

Ai deja Git, Spaced Repetition, Better Mind Map. Adaugă:

|   |   |
|---|---|
|Plugin|De ce ți trebuie|
|**Dataview**|Transformă MOC-urile din liste manuale în tabele automate. Ex: afișezi toate notițele cu `status: learning` dintr-un folder, sau toate lab-urile din ultimele 7 zile. Se actualizează singur când adaugi/modify.|
|**Templater**|Template-uri dinamice cu variabile — `{{date}}`, `{{time}}`, folder automat pe dată. Pentru daily notes și lab-uri: un click → fișier nou cu data, titlul, structura completă.|
|**Calendar**|Vezi vizual pe calendar ce notițe ai scris, ce daily notes ai ratat. Bun pentru a-ți da seama dacă ești constant.|
|**Advanced Tables**|Formatezi tabelele (alea cu tradeoff-uri, checklist-uri) cu shortcut-uri. `Ctrl+I` = coloană nouă, `Ctrl+L` = rând nou.|
|**Tag Wrangler**|Renumezi/sortezi tag-uri în masă. Când realizezi că ai `#k8s` și `#kubernetes` și `#k8` — le unifici cu un click.|
|**Execute Code**|Rulezi snippet-uri de cod direct în notă (Python, JS, Bash). Perfect pentru a valida un one-liner de Terraform/awk fără să deschizi terminalul.|

### Exemplu Dataview în MOC

În loc să listezi manual notițele în `00-moc/kubernetes.md`:

````
## Labs finalizate
```dataview
TABLE status, file.mtime AS "Ultima modificare"
FROM "02-labs"
WHERE contains(tags, "kubernetes") AND status = "done"
SORT file.mtime DESC
```

## În lucru
```dataview
LIST
FROM "01-concepte"
WHERE contains(tags, "kubernetes") AND status = "learning"
```
````

Se actualizează automat la fiecare commit. Zero întreținere manuală.

### Exemplu Templater pentru lab

```
<%*
const date = tp.date.now("YYYY-MM-DD");
const slug = prompt("Nume lab (ex: terraform-aws)");
-%>
---
tags: [lab]
status: learning
date: <% date %>
---

# <% slug %>

## Obiectiv

## Ce am făcut

## Greșeli / blocaje

## Ce am învățat
```

Un click → fișier nou în `02-labs/` cu data și structura completă.

### Ordine de instalare

1. **Dataview** — cel mai mare impact imediat
    
2. **Templater** — accelerează fluxul zilnic
    
3. **Advanced Tables** + **Tag Wrangler** — QoL
    
4. **Execute Code** — când ai nevoie de el ⁠
    
5. **Calendar** — opțional, dacă vrei tracking vizual
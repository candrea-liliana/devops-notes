---
tags:
  - linux-files
status: learning
---

## Basic commands:

### 1. Creaza un .txt file:

Creaza un empty file. Sigur daca file-ul deja exista (updateaza doar timestampul):
```bash
touch filename.txt
```
Creaza un file cu text intr-un singur pas:
```bash 
echo "Hello world!" > filename.txt
``` 
Redirect operator. Creaza instant un empty file:
```bash 
> filename.txt
```

Use `>>` instead of `>` to append without overwriting existing content

### 2. Creaza un directory (folder) nou:
```bash
mkdir nume_direc
```
Creaza mai multe directoare o data:
```bash
mkdir dir1 dir2 dir3
```
Creaza nume cu spatii:
```bash
mkdir "My Documents"
```
Structura imbricata (creaza si parintii lipsa):
```bash
mkdir -p proiect/src/main
```
### 3. Mutarea unui fisier:
```bash
mv fisier.txt directorul/   
```
Muta cu un nivel mai sus:
```bash
mv fisier.txt ../
```
Intreaba inainte de mutare. `mv` muta si suprascrie daca destinatia exista deja ca fisier, iar cu `-i` cere confirmare:
```bash
mv -i fisier.txt destinatie/
```
Nu suprascrie niciodata:
```bash
mv -n fisier.txt destinatie/
```
Muta mai multe fisiere intr-un director:
```bash
mv -t destinatie/ fis1 fis2 fis2
```
Afiseaza ce s-a mutat:
```bash
mv -v fisier.txt destinatie/
```

### 4. Open a file 
Afiseaza intreg continutul unui file in terminal (fisiere scurte). Doar ptr fisiere text!
```bash
cat fisier.txt
```
Deschide orice tip de fisier cu o aplicatie explicita (pdf, image, video etc):
```bash
xdg-open fisier.pdf
```

### 5. Stergerea unui fisier
(fisierele dispar definitiv, nu le muta in cosul de gunoi!)
```bash
rm fisier.txt
```
Intreaba inainte de a sterge:
```bash
rm -i fisier.txt
```
Sterge un director cu tot ce contine:
```bash
rm -r director/
```
Sterge toate documentele de un anume tip din directorul curent (ex: .tmp)
```bash
rm *.tmp
```
### Pentru a avea ceva reversibil, instalezi: `trash-cli`
Instalare:
```bash
sudo apt install trash-cli
```
Apoi cu `trash-put fisier.txt` muti in cosul de gunoi de pe desktop, inregistrand calea originala si data stergerii.
Fisierele trimise in cos se gasesc in `~/.local/share/Trash/`
```bash
trash-put
trash-list
trash-restore
trash-empty
trash-rm
```



# Italiana pentru români — A1 → B1

Pagină didactică statică (doar HTML/CSS) pentru învățarea gramaticii italiene de către vorbitorii de română, de la nivelul A1 la B1.

## Conținut

- `index.html` — indexul: 12 lecții împărțite pe trei niveluri, cu introducere audio.
- `lezioni/` — o pagină pentru fiecare lecție: explicația profesoarei (mp3), regulile în română, exemple italiene traduse, 5 exerciții cu soluții care se deschid.
- `grammatica/` — 34 de pagini de gramatică: 12 teme la A1, 9 la A2, 9 la B1 și trei pagini de vocabular (cu vocea profesoarei și tabla scrisă: `grammatica/audio/lessico-a1.mp3`, `lessico-a2.mp3`, `lessico-b1.mp3`). Fiecare temă: explicație cu voce în română și exemple în italiană, regulile în română, tabel de conjugare, cinci exemple traduse și șase exerciții rezolvate. În paginile de vocabular cuvintele se citesc în italiană și se explică în română, temă cu temă, iar titlul fiecărei teme este scris pe tablă. Vocile sunt în `grammatica/audio/`. Indexul lor: `grammatica/index.html`.
- `assets/` — stilul (`style.css`) și fotografiile profesoarei (femeie tânără fără văl). În pagina lecției ea se mișcă: deschide gura când vorbește vocea, iar mâna trece între pozițiile tablei împreună cu rândul scris (`gruaja-1-*.jpg` gura închisă, `gruaja-2-*.jpg` gura deschisă, cinci poziții ale mâinii în fiecare grup).
- `audio/` — înregistrările explicației (română + exemple în italiană).

## Publicarea pe GitHub Pages

```bash
git init
git add .
git commit -m "Curs de italiană pentru români (A1-B1)"
git branch -M main
git remote add origin https://github.com/<USER>/<REPO>.git
git push -u origin main
```

Apoi în depozit: **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: main / (root) → Save**.
Pagina va fi la `https://<USER>.github.io/<REPO>/`.

## Rularea locală

Deschide `index.html` direct în browser, sau:

```bash
python3 -m http.server 8000
# apoi http://127.0.0.1:8000
```

## Note

- Vocea este generată automat din textul lecției; fișierele din `audio/` pot fi înlocuite cu înregistrări umane cu aceleași nume.
- Fotografiile din `assets/` sunt imagini didactice generate (femeie tânără fără văl).
- Mișcarea profesoarei funcționează în browser când rulează vocea: două fotografii identice (gura închisă/gura deschisă) se schimbă, iar cinci fotografii ale mâinii alege scriptul în funcție de rândul de pe tablă. Toate fișierele sunt JPEG gata făcute, fără niciun serviciu extern.

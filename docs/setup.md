# Setup i uruchomienie

Instrukcja pierwszego uruchomienia projektu lokalnie.

## 1. Fork

Baza do sforkowania: **https://github.com/bmxmale/recruitment-task-frontend**

Kliknij przycisk **Fork** na GitHubie, a następnie sklonuj swój fork:

```bash
git clone https://github.com/<twoj-login>/recruitment-task-frontend.git
cd recruitment-task-frontend
```

## 2. Instalacja zależności

Projekt używa [pnpm](https://pnpm.io/). Jeżeli nie masz go zainstalowanego:

```bash
npm install -g pnpm
```

Następnie:

```bash
pnpm install
```

## 3. Uruchomienie

```bash
pnpm dev
```

Aplikacja będzie dostępna pod `http://localhost:3000`.

Sprawdź, czy oba zdjęcia się ładują:

- `http://localhost:3000/photo/1` — powinno wyświetlić zdjęcie z 11 komentarzami w bazie
- `http://localhost:3000/photo/2` — powinno wyświetlić zdjęcie z 3 komentarzami w bazie

## 4. Build produkcyjny

Przed wysłaniem PR-a upewnij się, że produkcyjny build się buduje bez błędów:

```bash
pnpm build
```

## 5. Testy

Jeżeli dodałeś testy — uruchom je przed wysłaniem PR-a:

```bash
pnpm test
```

Gotowe — przejdź do [`workflow.md`](./workflow.md), żeby dowiedzieć się jak oddać zadanie.

# Zadanie rekrutacyjne — Senior Frontend Developer

## Cel

Baza do zadania rekrutacyjnego na stanowisko **Senior Frontend Developer**. Aplikacja prezentuje zdjęcia z możliwością powiększenia oraz wyświetla informacje o autorze zdjęcia pobrane z serwisu picsum.photos.

## Wymagania techniczne

- Vue 3
- Nuxt 4
- pnpm

## Uruchomienie

```bash
pnpm install
pnpm dev
```

Aplikacja będzie dostępna pod adresem `http://localhost:3000`.

## Struktura aplikacji

- `/` — strona główna
- `/photo/1` — zdjęcie nr 1
- `/photo/2` — zdjęcie nr 2

## API

### Zdjęcia i metadane

Aplikacja korzysta z publicznego API serwisu [picsum.photos](https://picsum.photos):

- Zdjęcie: `https://picsum.photos/id/{id}/{width}/{height}`
- Metadane: `https://picsum.photos/id/{id}/info`

### Komentarze

Komentarze dostępne są w pliku statycznym pod ścieżką `/api/comments.json`.

Struktura pojedynczego komentarza:

```json
{
  "id": "4866",
  "photoId": "1",
  "author": "Marta Lewandowska",
  "avatar": "https://i.pravatar.cc/100?img=5",
  "content": "Wow, klimat tego miejsca jest niepowtarzalny.",
  "createdAt": "2026-08-16T14:45:30Z"
}
```

## Treść zadania dla kandydata

Twoim zadaniem jest:

1. **Pobranie komentarzy** dla bieżącego zdjęcia z endpointu `/api/comments.json`.
2. **Wyświetlenie ich** na stronie `/photo/[id]` w przemyślany sposób (lista, karty, grupowanie — wybór należy do Ciebie).
3. **Zadbanie o UX**: stany ładowania, obsługa błędów, puste stany.


Prośba o niekorzystanie z AI do wygenerowania rozwiązań. Chcemy zobaczyć Twoje umiejętności i podejście do problemu.
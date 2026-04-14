# NC-26

Aplikacja webowa ASP.NET Core MVC do zarządzania studentami, grupami i kierunkami studiów.

## Technologie

- ASP.NET Core 8.0 MVC
- Entity Framework Core 8.0
- SQL Server (LocalDB)

## Modele danych

### Kierunek (`Field`)
| Pole | Typ | Opis |
|------|-----|------|
| Id | int | Klucz główny |
| Name | string (50) | Nazwa kierunku |
| Description | string | Opis kierunku |
| Groups | ICollection\<Group\> | Powiązane grupy |

### Grupa (`Group`)
| Pole | Typ | Opis |
|------|-----|------|
| Id | int | Klucz główny |
| Name | string (50) | Nazwa grupy |
| FieldId | int? | Klucz obcy do kierunku |
| Field | Field | Kierunek |
| Students | ICollection\<Student\> | Powiązani studenci |

### Student (`Student`)
| Pole | Typ | Opis |
|------|-----|------|
| Id | int | Klucz główny |
| Surname | string (50) | Nazwisko |
| Name | string (30) | Imię |
| Index | string (5) | Nr albumu |
| DataS | DateTime? | Data rozpoczęcia studiów |
| GroupId | int? | Klucz obcy do grupy |
| Group | Group | Grupa |

## Konfiguracja bazy danych

Parametry połączenia są definiowane w pliku `appsettings.json`:

```json
"ConnectionStrings": {
  "NC_26Context": "Server=(localdb)\\mssqllocaldb;Database=NC_26Context;Trusted_Connection=True;MultipleActiveResultSets=true"
}
```

### Migracje (Package Manager Console)

Tworzenie nowej migracji:
```
Add-Migration "Nazwa migracji"
```

Zastosowanie migracji do bazy danych:
```
Update-Database
```

## Uruchomienie aplikacji

1. Sklonuj repozytorium.
2. Otwórz projekt w Visual Studio.
3. Zastosuj migracje do bazy danych (`Update-Database`).
4. Uruchom aplikację (`F5` lub `dotnet run`).

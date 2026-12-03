# ekoplan-auth

Hjälpsidor för EkoPlans koppling mot Enable Banking, publicerade med GitHub Pages.

| Sida | Adress | Används som |
|---|---|---|
| `callback/` | `https://<konto>.github.io/ekoplan-auth/callback/` | Redirect URL i Enable Banking och återkopplingsadress i EkoPlan |
| `privacy/` | `https://<konto>.github.io/ekoplan-auth/privacy/` | Privacy policy URL i Enable Banking |

`callback/` skickar vidare `code`/`state` från banken till
`https://localhost:7022/bankkoppling/callback` på den egna datorn. Ändra
`EKOPLAN_CALLBACK` i `callback/index.html` om EkoPlan körs på en annan adress.

## Publicera

1. Skapa ett publikt repo `ekoplan-auth` på GitHub och lägg upp filerna i den här mappen.
2. Settings → Pages → Deploy from a branch → `main` / `(root)` → Save.
3. Vänta någon minut och öppna `https://<konto>.github.io/ekoplan-auth/`.

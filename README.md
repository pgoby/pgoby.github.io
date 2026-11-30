# pgoby.github.io (evrensel bağlantı kökü, D-61 / E4)

Bu klasörün içeriği GitHub'da **`pgoby/pgoby.github.io`** adlı herkese açık depoya olduğu gibi yüklenir
(Settings → Pages → Deploy from branch → `main` / root). `pgoby.github.io/brainpeach-legal` gibi proje siteleri
etkilenmez.

- `.well-known/apple-app-site-association`: iOS'un `applinks:pgoby.github.io` için okuduğu dosya (uzantısız JSON).
  Yalnız `/league/join` ve `/friend/add` yolları uygulamayı açar.
- `.nojekyll`: GitHub Pages'in `.well-known` klasörünü atlamaması için şart.
- `league/join/index.html`, `friend/add/index.html`, `index.html`: uygulama yüklü değilse ya da bağlantı tarayıcıda
  açıldıysa görünen sayfa (kodu gösterir, "Uygulamada aç" + App Store).

Doğrulama (yükledikten sonra):
`curl -sI https://pgoby.github.io/.well-known/apple-app-site-association` → 200, ve
`https://app-site-association.cdn-apple.com/a/v1/pgoby.github.io` Apple CDN'inde aynı JSON (CDN birkaç saat gecikebilir).

Uygulama tarafı: `app.config.ts` `associatedDomains: ['applinks:pgoby.github.io']` (1.1 build'i) ve EAS production
ortamında `EXPO_PUBLIC_INVITE_BASE_URL=https://pgoby.github.io` (davet bağlantıları https olur).

# MC Telecom Turmalina — gerar APK

## Opção A (sem instalar nada): GitHub Actions
1. Coloque o seu arquivo HTML em `www/index.html`.
2. Crie um repositório no GitHub e envie esta pasta inteira (inclusive `.github`).
3. Abra a aba **Actions** > **Gerar APK** > **Run workflow**.
4. Ao terminar (~5 min), baixe `mc-telecom-turmalina-apk` em **Artifacts**.
5. Descompacte, envie `app-debug.apk` ao celular e instale
   (permita "instalar apps de fontes desconhecidas").

## Opção B: no seu computador (Node 18+, JDK 17, Android Studio)
    npm install
    npx cap add android
    npx cap sync android
    npx cap open android      # Build > Build APK(s)

## Opção C: PWABuilder
Publique o HTML em HTTPS (GitHub Pages/Netlify) e use https://www.pwabuilder.com.

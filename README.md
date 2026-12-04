# Acordes em Cebolão Ré

Dicionário de acordes para viola caipira na afinação **Cebolão em Ré**
(5º par Lá · 4º Ré · 3º Fá# · 2º Lá · 1º Ré).

- 12 tons e 21 tipos de acorde (tríades, sétimas, suspensos, sextas e nonas)
- Busca por nome do acorde (`F#m7`, `Bb7M`, `G7(9)`…)
- Diagramas com dedilhado, pestana, tônica destacada e inversões
- Som de cada posição (síntese de corda dedilhada, com pares oitavados)
- **Qual é esse acorde?**: monte uma posição no braço e a página diz o nome do
  acorde, as inversões e as outras leituras possíveis
- Modo canhoto e link direto para cada acorde (ex.: `#Fs-m7`)

As posições são calculadas pelo próprio código a partir da afinação, então não há
banco de acordes para manter. É tudo um único arquivo, `index.html`, sem build.

## Publicar no GitHub Pages

1. Crie um repositório no GitHub (por exemplo `acordes-viola-cebolao`).
2. Envie este projeto:

   ```powershell
   git init -b main
   git add .
   git commit -m "Dicionário de acordes em Cebolão Ré"
   git remote add origin https://github.com/SEU-USUARIO/acordes-viola-cebolao.git
   git push -u origin main
   ```

3. No repositório, abra **Settings → Pages**, em *Source* escolha **Deploy from a branch**,
   branch `main`, pasta `/ (root)`, e salve.
4. Em um ou dois minutos o site fica em
   `https://SEU-USUARIO.github.io/acordes-viola-cebolao/`.

## Rodar localmente

Basta abrir `index.html` no navegador.
